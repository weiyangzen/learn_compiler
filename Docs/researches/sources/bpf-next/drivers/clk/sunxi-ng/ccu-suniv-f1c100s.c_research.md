# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-suniv-f1c100s.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-suniv-f1c100s.c`
Purpose: CCU driver for the newer F1C100s/SUNIV SoC, including PLLs, buses, module clocks, reset maps, and notifier-based CPU clock handling. Important symbols/config: `pll_cpu_clk` is a raw `ccu_nkmp`, audio/video/VE/DDR/periph clocks are macro-built, module clocks include MMC/I2S/SPDIF/IR/display/video engine, and probe forces audio PLL 1x divider to `/4` before registering `ccu_pll_notifier` and `ccu_mux_notifier` for safe CPU PLL changes. Dependencies/integration: uses the generic CCU core plus notifier helpers from `ccu_common.c` and `ccu_mux.c`. Risks/study notes: visible comments admit uncertainty around `ve_clk` parent choice and a guessed CPU PLL `P` max, so some modeling is empirically derived rather than fully documented.
