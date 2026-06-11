# Research: sources/bpf-next/drivers/clk/imx/clk-imx7ulp.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx7ulp.c`
- Purpose: split i.MX7ULP clock registration across multiple hardware blocks, with separate `CLK_OF_DECLARE` initializers for `SCG1`, `PCC2`, `PCC3`, and `SMC1`.
- Important symbols/config: `ulp_div_table` is reused by several divider/gate clocks; `pll_pre_sels`, `scs_sels`, `periph_bus_sels`, and `periph_plat_sels` define the SCG and PCC mux choices; `imx7ulp_clk_hw_composite()` is the main helper for PCC peripheral clocks; `IMX7ULP_CLK_ARM` in `SMC1` is just a mux between `"core"` and `"hsrun_core"`.
- Dependencies: uses `dt-bindings/clock/imx7ulp-clock.h`, the `clk.h` helper layer, and per-block DT compatibles (`"fsl,imx7ulp-scg1"`, `"fsl,imx7ulp-pcc2"`, `"fsl,imx7ulp-pcc3"`, `"fsl,imx7ulp-smc1"`).
- Integration role: `SCG1` supplies the primary oscillators/PLLs/PFDs/core-DDR-NIC clocks; `PCC2` and `PCC3` hang peripheral gates/composites off those sources; `SMC1` chooses the active ARM clock path; each block exports its own onecell provider, and PCC2/PCC3 also call `imx_register_uart_clocks()`.
- Risks and study notes: the design is distributed, so consumers depend on multiple providers being present and named consistently; error handling is minimal and mostly warns; several clocks are critical or read-only by construction; `MMDC` is registered with raw `clk_hw_register_gate()`, unlike most other clocks, which is worth noting when comparing lifetime/registration style.
