# Research: sources/bpf-next/drivers/clk/imx/clk-imx8mq.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8mq.c`
- Purpose: monolithic Common Clock Framework (CCF) driver for i.MX8MQ CCM/anatop, building the full clock tree in `imx8mq_clocks_probe()`.
- Important symbols: dozens of parent selector tables (`imx8mq_*_sels`), shared gate refcounts (`share_count_sai*`, `share_count_dcss`, `share_count_nand`), global `clk_hw_data`/`hws`, and the final CPU clock `IMX8MQ_CLK_ARM`.
- Dependencies: dt-bindings from `imx8mq-clock.h`, Linux CCF, DT clock lookups (`imx_get_clk_hw_by_name`), anatop mapping via `of_find_compatible_node("fsl,imx8mq-anatop")`, many local helpers from `clk.h` such as `imx8m_clk_hw_composite*`, `imx_clk_hw_frac_pll`, `imx_clk_hw_sscg_pll`.
- Integration role: registers PLLs, fixed factors, mux/divider/gate/composite roots, then exposes them with `of_clk_add_hw_provider()` and registers UART clocks for downstream drivers.
- Risks/study notes: very table-driven and offset-heavy, so wrong selector ordering or register offsets silently miswire clocks; DRAM clocks are explicitly firmware-managed and special-cased; driver intentionally suppresses rebind because teardown is unsafe; `module_param(mcore_booted, ...)` appears only declared here.
