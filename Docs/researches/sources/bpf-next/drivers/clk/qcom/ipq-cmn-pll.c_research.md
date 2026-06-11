# Research: sources/bpf-next/drivers/clk/qcom/ipq-cmn-pll.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/ipq-cmn-pll.c`
- Purpose: common PLL driver for multiple IPQ networking SoCs, modeling a single configurable CMN PLL plus multiple fixed-rate output clocks used by Ethernet, PPE/NSS, GCC, and PCS.
- Important symbols: `ipq*_output_clks[]` arrays encode SoC-specific fixed outputs; `clk_cmn_pll_set_rate()` programs hardware reference-clock selection, optional divider handling for 96 MHz, lock detect, reset, and poll-for-lock; `CMN_PLL_CLK` is additionally exposed in the onecell provider.
- Dependencies: requires runtime PM and PM clocks (`ahb`, `sys`) to access registers; uses regmap MMIO, generic `clk_hw_register_fixed_rate_parent_hw()`, and DT match data for the output clock list.
- Integration role: probe powers the block, registers the programmable parent PLL clock, registers fixed-rate child clocks by binding ID, and exports them as a onecell provider. DT is expected to assign the CMN PLL itself to 12 GHz via `assigned-clock-rates-u64`.
- Risks: rate programming validates only parent input frequencies, not requested CMN PLL output rates, because outputs are fixed by hardware; the 96 MHz special case writes two registers and is easy to regress; cleanup of fixed clocks is manual in failure/remove paths.
- Study notes: this file mixes generic clock-framework concepts with hardware bring-up sequencing more explicitly than the QCOM CC descriptor-based drivers, making it a strong reference for nonstandard fixed-output PLL blocks.
