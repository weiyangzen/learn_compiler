# Research: sources/bpf-next/arch/arm/mach-omap1/devices.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/devices.c`
Purpose: shared platform-device registration for OMAP1 RTC, MMC, uWire, RNG, and watchdog, plus generic late device init. Important symbols: `omap1_mmc_mux()`, `omap_mmc_add()`, `omap1_init_mmc()`, `omap_init_uwire()`, `omap1_init_rng()`, `omap1_init_devices()` (`arch_initcall`), and `omap_init_wdt()` (`subsys_initcall`). Dependencies: OMAP mux, clock/SRAM late init, platform-device APIs, board-supplied `omap_mmc_platform_data`. Integration role: runs after board init to turn shared OMAP1 IP blocks into platform devices with per-board wiring. Risks/study notes: MMC muxing logic is board/SoC specific and partly conditional on `nomux`; the init path also triggers `omap1_clk_late_init()`, so clock finalization is tied to device registration.
