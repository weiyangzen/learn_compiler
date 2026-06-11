# Research: sources/bpf-next/drivers/clk/imx/clk-imx8qxp.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp.c`
- Purpose: top-level SCU-backed clock registration for i.MX8QXP/i.MX8QM/i.MX8DXL families.
- Important symbols: many small parent arrays (`dc0_sels`, `hdmi_sels`, `mipi*_sels`, etc.), `clk_on_imx8dxl()`, and `imx8qxp_clk_probe()` which bulk-registers SCU clocks, muxes, dividers, and GPR gates.
- Dependencies: `clk-scu.h`, SCU resource IDs, `imx_clk_scu_init()`, `imx_clk_scu()`, `imx_clk_scu2()`, `imx_clk_divider_gpr_scu()`, `imx_clk_mux_gpr_scu()`, `imx_clk_gate_gpr_scu()`.
- Integration role: converts SCU firmware resources into named Linux clocks and publishes them via `of_clk_add_hw_provider(imx_scu_of_clk_src_get, imx_scu_clks)`.
- Risks/study notes: behavior is partly SoC-variant-gated by DT compatible and resource tables; many clocks are firmware-controlled rather than MMIO-controlled, so failures surface as SCU RPC/control issues instead of local register bugs.
