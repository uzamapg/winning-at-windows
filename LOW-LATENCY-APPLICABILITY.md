# Low-latency guide applicability — this rig

Snapshot taken 2026-12-01 with WMI / `powercfg` / registry reads only. **No settings were changed.**

## Hardware & OS

| Check | Value |
|---|---|
| CPU | AMD Ryzen 7 7800X3D — 8 cores / 16 threads, single CCD (no cross-CCD penalty) |
| RAM | 32 GB |
| GPU | Radeon RX 6800 XT (RDNA 2, Navi 21, 16 GB), driver 32.0.21045.29003 (2026-11-17) |
| iGPU | AMD Radeon(TM) Graphics present (unused — display is on the 6800 XT) |
| Display | 3440 × 1440 @ 240 Hz |
| OS | Windows 11 Pro, build 22631 (23H2) |
| Storage | PNY CS2230 1 TB SSD + Hitachi 2 TB HDD. C: 23 GB free, D: 31 GB free, E: 65 GB free, G: 353 GB free |
| Power | Custom "Khorvie's PowerPlan"; S3 available; hibernation off, no `hiberfil.sys`, fast startup off |
| Security | TPM running; Secure Boot registry value 0; VBS/HVCI not configured (off); TRIM enabled |

Legend: ✅ do it · ⚠️ benchmark / game-dependent · ❌ skip · 🔒 security trade-off

## Calypto's Latency Guide

- ✅ **Measure first.** Baseline with LatencyMon (average interrupt-to-DPC), MouseTester (polling smoothness) and PresentMon (frame times). Expect a higher latency floor than Intel — Calypto explicitly notes sub-0.3 µs averages are unrealistic on Ryzen.
- ⚠️ **SMT off:** 8 physical cores is enough for most games, but the 3D V-Cache chip likes predictable scheduling. Test on/off per game; leave on if results are mixed.
- ❌ **Disable processor idle states:** advice targets locked/all-core-overclocked CPUs. On Zen 4 with boost clocks this can hurt more than help.
- ✅ **Device Manager cleanup:** unused iGPU, empty PCIe root ports, unused controllers/hubs and empty SATA channels. Keep a recovery path; disable, don't uninstall.
- ✅ **Services / startup trim:** back up the service configuration first. ⚠️ Skip the "disable antivirus" advice — not worth the security hit.
- ✅ **Fast startup**: already off. ✅ **VBS/HVCI**: already off — no action. 🔒 Do not re-enable unless an anti-cheat requires it.
- ⚠️ **MSI mode + IRQ affinity** for GPU, NIC, audio and xHCI. Verify with MouseTester / xperf; redo after every driver update. Single-core affinity for non-MSI-X devices, one SMT sibling only.
- ❌ **Reserved CPU sets:** needs 12+ cores; on 8 cores it will likely degrade scheduling.
- ✅ **Radeon settings:** RSR, AFMF, Boost, Chill, Image Sharpening, Enhanced Sync, VSync → off; FreeSync ⚠️ (less tearing, more latency).
- ⚠️ **Anti-Lag 2:** RDNA 2 is supported and the RX 6800 XT qualifies; it needs per-game SDK integration (CS2, Dota 2, Apex, Marvel Rivals, etc.). Calypto says Anti-Lag off, AMD says Anti-Lag 2 reduces latency — settle it with PresentMon in your own games.
- ✅ **RDNA 2 power tuning:** MorePowerTool (SoC/FCLK minimums ~1100/1800 MHz as a starting point), MoreClockTool fan curve to 100% at ≤80 °C hotspot, Zero RPM off. Reapply after driver updates.
- ⚠️ **DX11 NAVI off** only if DX11 games microstutter; average FPS drops, so benchmark.
- ❌ **Ultimate Performance plan:** a custom plan is already active — don't replace it blindly.
- ✅ **Close background apps** (browser, Discord, RGB utilities) before benchmarking or competitive play.

## PC-Tuning (valleyofdoom/PC-Tuning)

- ✅ **Verify GPT/UEFI**, then enable **ReBAR / Smart Access Memory** (GPU-Z to confirm) — RDNA 2 supports it; CSM must be off.
- ✅ **BIOS housekeeping:** latest stable BIOS, PCIe link speed at Gen 4 max, ASPM/power-saving off, Legacy USB off, spread spectrum off, fan curves set, export a BIOS profile/NVRAM backup first.
- ⚠️ **SVM / VT-d off** only if you don't use VMs, WSL2 or Docker.
- 🔒 **TPM / Secure Boot:** the guide suggests disabling them for latency; on Win11 that's a bad trade. Secure Boot currently reads 0 — enabling it (also needed by some anti-cheats) is safer than disabling more.
- ✅ **XHCI interrupt moderation off** — check mouse polling before and after.
- ✅ **FPS cap on the 240 Hz display:** test a near-cap (e.g. 237) and integer divisors; compare with VRR using `MsBetweenDisplayChange`, not just average FPS.
- ✅ **Free space on C:** 23 GB / 247 GB is the single most concrete issue here. Move large games/cache to the SSD's free partition; keep the HDD for bulk storage only.
- ⚠️ **23H2 → newer Windows build** may include scheduler/latency fixes, but verify with the same benchmark suite before committing.
- ❌ Win10-specific start-menu / SearchApp hacks.

## GamingPCSetup (djdallmann/GamingPCSetup)

Written for **Windows 10 2004** — mostly stale for 23H2. Keep only the transferable ideas:

- ✅ Keep a declarative record of the settings you apply so they can be re-verified after updates (the repo's DSC idea).
- ✅ Per-game config, Steam web helper removal, exclusive-mode audio, peripheral settings.
- ❌ Its Win10 service/scheduled-task lists, ExplorerPatcher-era steps, and NVIDIA Reflex/NVCP sections (AMD card here — use Anti-Lag 2 / FreeSync instead).

## PC-Optimization-Hub (BoringBoredom)

Use as a tool index, not a checklist:

- ✅ PresentMon + Frame-Time-Analysis, Latency Grapher, MouseTester / MousePlotter, HWiNFO, USB Device Tree Viewer, MSI Utility / GoInterruptPolicy, XHCI IMOD guide, FPS Cap Calculator.
- ✅ Lighter-weight utilities already listed in the main README: Process Explorer, Autoruns, O&O ShutUp10++, WizTree.
- ❌ NVIDIA-only tools (FrameView PC latency, Profile Inspector, NVCleanstall, Reflex Analyzer) and RDNA 3-only FSR Frame Generation.
- ❌ Multi-boot / NTLite custom ISO / BIOS modding — high effort, no evidence of need here.

## Order of operations (lowest effort, highest signal)

1. Free space on C:.
2. Baseline: PresentMon + LatencyMon + MouseTester.
3. BIOS: ReBAR/SAM on, CSM off, verify with GPU-Z.
4. Disable XHCI IMOD; recheck mouse polling.
5. Radeon settings + MPT/MCT fan curve.
6. Device cleanup, MSI/IRQ affinity, SMT test — one change at a time, re-benchmark each.
