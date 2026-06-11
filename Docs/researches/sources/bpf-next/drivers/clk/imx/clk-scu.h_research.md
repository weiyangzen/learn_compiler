# Research: sources/bpf-next/drivers/clk/imx/clk-scu.h

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-scu.h`
- Purpose: public interface for SCU clock helpers and resource tables.
- Important symbols: `struct imx_clk_scu_rsrc_table`, flag bits `IMX_SCU_GPR_CLK_GATE/DIV/MUX`, externs for resource tables and PM ops, inline wrappers `imx_clk_scu()`, `imx_clk_scu2()`, `imx_clk_lpcg_scu[_dev]()`, `imx_clk_gate/divider/mux_gpr_scu()`.
- Dependencies: firmware SCI headers and OF.
- Integration role: small facade layer that hides the lower-level constructor names from SoC drivers.
- Risks/study notes: API is thin and mostly naming/argument packaging; the `num` field in `imx_clk_scu_rsrc_table` is `u8`, which is fine for current visible tables but intentionally small.
