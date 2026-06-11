# Research: sources/bpf-next/drivers/clk/qcom/videocc-sdm845.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sdm845.c`
Purpose: VideoCC driver for SDM845 with one Fabia PLL, one shared Venus source, multiple video/debug branches, and three GDSCs.

- Important symbols: `video_pll0_config` is minimal (`l`, `alpha` only); `video_cc_venus_clk_src` drives core clocks; `venus_gdsc`, `vcodec0_gdsc`, `vcodec1_gdsc` include `cxcs` arrays tying clock branches to power-collapse sequencing.
- Dependencies: QCOM common clock helpers, Fabia PLL ops, branch/RCG helpers, GDSC support, DT clock IDs.
- Integration role: exposes APB/QDSS/VENUS/VCodec clocks to consumers; `probe()` configures the PLL then hands the descriptor to the common probe path.
- Risks: commented-out even/odd PLL outputs show partially modeled hardware options; many branches have no explicit parent, so they are simple gates only; no runtime PM or always-on handling here.
- Study notes: older QCOM style compared with newer drivers: single source, richer debug clocks, explicit `BRANCH_VOTED` on core clocks.
