# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun4i-a10.c

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun4i-a10.c`
Large dual-SoC CCU driver covering both Allwinner A10 (`sun4i`) and A20 (`sun7i`) from one source. It defines shared and variant-specific PLLs, bus clocks, module gates, media clocks, DRAM gates, fixed-factor derivatives, two separate `clk_hw_onecell_data` tables, a shared reset map, and two `sunxi_ccu_desc` descriptors selected by OF match data.

Important symbols include the shared clock descriptors (`pll_core_clk`, `pll_audio_base_clk`, `pll_periph_base_clk`, `cpu_clk`, `ahb_*`, `apb*`, media clocks), variant-specific alternatives (`pll_ve_sun4i_clk` vs `pll_ve_sun7i_clk`, `ahb_sun4i_clk` vs `ahb_sun7i_clk`, `ir*_sun4i` vs `ir*_sun7i`), and the probe routine that forces audio PLL bias/divider settings and switches AHB parentage away from CPU/AXI. Dependencies are the full sunxi CCU clock-type stack including phase and sigma-delta helpers, plus OF match data selection. Risks are high because one file serves two close-but-different register models: many clocks are commented as “not present”, “undocumented”, or variant-only, so table mismatches or wrong descriptor selection would silently expose invalid clocks. Study note: understanding this file is easiest if split into three layers: PLL/root topology, peripheral/module clocks, then A10 vs A20 export differences.
