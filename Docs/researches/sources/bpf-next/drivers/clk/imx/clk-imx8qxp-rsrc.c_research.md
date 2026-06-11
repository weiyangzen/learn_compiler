# Research: sources/bpf-next/drivers/clk/imx/clk-imx8qxp-rsrc.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8qxp-rsrc.c`
- Purpose: static SCU resource whitelist for i.MX8QXP.
- Important symbols: sorted `imx8qxp_clk_scu_rsrc_table[]` and exported `imx_clk_scu_rsrc_imx8qxp`.
- Dependencies: `rsrc.h` and `clk-scu.h`.
- Integration role: used by SCU clock init to decide which resource-backed clocks are valid on this SoC variant.
- Risks/study notes: same sorting requirement as the i.MX8QM table because `clk-scu.c` uses binary search.
