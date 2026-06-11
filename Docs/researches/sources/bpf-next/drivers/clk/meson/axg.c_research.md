# Research: sources/bpf-next/drivers/clk/meson/axg.c

Source group: `group-001112-00fdba09dfee`
Grouped report: `Docs/researches/groups/group-001112-00fdba09dfee_research.md`

## `sources/bpf-next/drivers/clk/meson/axg.c`
- Purpose: main Meson AXG clock controller defining PLLs, MPLLs, fixed-factor fclks, PCIe clocks, `clk81`, storage clocks, VPU/VAPB/video clocks, general-purpose clock, and broad EE/AO peripheral gates.
- Important symbols: large register map under `HHI_*`; PLL blocks `axg_sys_pll`, `axg_fixed_pll`, `axg_gp0_pll`, `axg_hifi_pll`, `axg_pcie_pll`; MPLL chains `axg_mpll{0..3}`; major consumer clocks `axg_clk81`, `axg_sd_emmc_*`, `axg_vpu*`, `axg_vapb*`, `axg_vclk*`, `axg_cts_encl`, `axg_gen_clk`; provider table `axg_hw_clks`.
- Dependencies: Meson helper implementations for regmap PLLs/MPLLs plus `meson_clkc_syscon_probe`, and DT IDs from `axg-clkc.h`.
- Integration role: central AXG clock provider for the EE domain; many downstream drivers depend on its named outputs, and other Meson blocks here reuse its clocks as parents.
- Risks: numerous `CLK_IS_CRITICAL` and `CLK_IGNORE_UNUSED` flags encode bootloader/firmware coupling. Parent tables intentionally omit some hardware options “too precious” or reserved for debug, so exposed topology is a policy-filtered subset of hardware capability. Large static arrays make ID drift a maintenance risk.
- Study notes: the file combines several recurring Meson patterns: DCO + divider/gate PLLs, mux/div/gate trees, and final clock-ID export array. `axg_hw_clks[]` is the external ABI surface; the earlier definitions explain how each ID is built.
