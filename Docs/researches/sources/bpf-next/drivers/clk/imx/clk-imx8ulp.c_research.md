# Research: sources/bpf-next/drivers/clk/imx/clk-imx8ulp.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8ulp.c`
- Purpose: large i.MX8ULP clock driver covering CGC1/CGC2 PLL domains and PCC3/4/5 peripheral clock/reset domains.
- Important symbols: parent selector tables (`pll_pre_sels`, `pcc*_periph_*_sels`, `hifi_sels`, etc.), reset helper `pcc_reset_dev`, reset arrays `pcc3_resets/pcc4_resets/pcc5_resets`, and per-compatible init functions.
- Dependencies: `clk.h`, `imx_ccm_lock`, many helper constructors (`imx_clk_hw_pllv4`, `imx_clk_hw_pfdv2`, `imx8ulp_clk_hw_composite`, gate/divider helpers), reset-controller framework, DT compatibles selecting init function pointers.
- Integration role: each block registers its own onecell provider; PCC blocks also register reset controllers sharing the clock MMIO lock.
- Risks/study notes: extremely offset-dense; reset semantics are active-low in register bit `PCC_SW_RST`; `imx_register_uart_clocks()` is only called from PCC3; several clocks are marked critical or NOCACHE, indicating boot/runtime sensitivity.
