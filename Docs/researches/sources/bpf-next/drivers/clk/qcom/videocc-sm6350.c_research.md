# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm6350.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm6350.c`
Purpose: SM6350 VideoCC driver with a Fabia PLL, explicit even post-divider clock, iris/sleep sources, branches, and two GDSCs.

- Important symbols: `video_pll0_out_even` is a separate exported postdiv clock; `DT_*` parent indices use DT-provided clock slots instead of `fw_name`; `qcom_branch_set_clk_en(regmap, 0x7018)` keeps `VIDEO_CC_XO_CLK` on.
- Dependencies: Fabia PLL/postdiv ops, QCOM branch/RCG/GDSC helpers, DT binding `qcom,sm6350-videocc.h`.
- Integration role: publishes clocks and power domains for MVS0/MVSC blocks; the probe performs PLL programming and forces one clock permanently enabled before registration.
- Risks: driver mutates live hardware state directly with a magic CBCR offset; no reset support; `F(240000000, ..., 1.5, ...)` relies on macro semantics supporting fractional HID divisors.
- Study notes: very close structurally to SC7280, but with explicit postdiv export and indexed parent data instead of firmware names.
