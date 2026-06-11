# Research: sources/bpf-next/drivers/clk/imx/clk-imx8qxp-lpcg.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp-lpcg.c`
- Purpose: LPCG gate-clock driver for i.MX8QXP subsystems, supporting both legacy hardcoded subsystem layouts and newer DT-described bindings.
- Important symbols: descriptor structs `imx8qxp_lpcg_data` and `imx8qxp_ss_lpcg`; per-subsystem tables for ADMA/CONN/LSIO; `imx_lpcg_parse_clks_from_dt()` and `imx8qxp_lpcg_clk_probe()`.
- Dependencies: `clk-scu.h`, local offset header `clk-imx8qxp-lpcg.h`, runtime PM, `imx_clk_lpcg_scu[_dev]()` from `clk-lpcg-scu.c`, and `dt-bindings/clock/imx8-clock.h`.
- Integration role: maps LPCG MMIO, creates up to 8 outputs per DT LPCG block or a larger onecell array for subsystem variants, then registers a clock provider.
- Risks/study notes: explicit warning says `devm_platform_ioremap_resource()` breaks overlapping subsystem mappings; DT path indexes clocks by `bit_offset/4`; visible likely-anomaly in `imx8qxp_lpcg_conn[]` where `IMX_CONN_LPCG_ENET1_IPG_CLK` uses parent `"enet0_ipg_s_clk"`.
