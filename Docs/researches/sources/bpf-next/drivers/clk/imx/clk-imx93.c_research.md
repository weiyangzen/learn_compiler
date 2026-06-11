# Research: sources/bpf-next/drivers/clk/imx/clk-imx93.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx93.c`
- Purpose: i.MX93/i.MX91 CCM driver built from declarative root-clock and CCGR tables plus a few special PLL/CPU clocks.
- Important symbols: `root_array[]`, `ccgr_array[]`, platform flags `PLAT_IMX93`/`PLAT_IMX91`, shared gate counters for multi-output CCGRs, and `imx93_clocks_probe()`.
- Dependencies: `imx93-clock.h`, local `clk.h` helpers such as `imx93_clk_composite_flags()`, `imx93_clk_gate()`, `imx_clk_fracn_gppll[_integer]()`, DT anatop node `"fsl,imx93-anatop"`.
- Integration role: maps anatop and CCM, instantiates PLLs/fixed PFD outputs, then iterates tables to register SoC-specific roots and gates before exporting a onecell provider.
- Risks/study notes: same offsets reused for IMX91/IMX93 with platform masks, so table correctness matters; several shared gates (`sai*`, `pdm`, `spdif`, `mu*_b`) rely on shared refcounts; `mcore_booted` parameter is declared but unused in this file.
