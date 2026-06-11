# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-v3s.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun8i-v3s.c`
Purpose: main CCU description/driver for Allwinner V3/V3s, defining PLLs, bus gates, module clocks, reset maps, variant-specific `clk_hw_onecell_data`, and the probe path. Important symbols/config: macro-built PLLs (`pll_cpu_clk`, `pll_audio_base_clk`, `pll_periph0_clk`), bus/module gates, fixed-factor audio outputs, `sun8i_v3s_ccu_desc` vs `sun8i_v3_ccu_desc`, and `sun8i_v3s_ccu_probe()` forcing PLL-audio divider and aligning DE/TCON parents to video PLL. Dependencies/integration: built on `ccu_*` helpers plus DT match data and `devm_sunxi_ccu_probe`; exports clocks/resets to consumers via the common CCU core. Risks/study notes: visible variant split is nontrivial (`V3` exposes `i2s0`/`bus-i2s0`, `V3s` does not), audio rates depend on hardcoded SDM table entries, and `mbus_parents` references `"pll-ddr"` even though only `pll-ddr0`/`pll-ddr1` are visibly defined here.
