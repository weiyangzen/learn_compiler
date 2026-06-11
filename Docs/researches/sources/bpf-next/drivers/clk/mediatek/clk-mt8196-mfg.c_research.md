# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mfg.c

Source group: `group-001111-059e8e29b45a`
Grouped report: `Docs/researches/groups/group-001111-059e8e29b45a_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8196-mfg.c`
- Purpose: MT8196 GPU PLL provider for main MFG and two shader-core PLL domains.
- Key symbols/config: one generic PLL macro with `parent_name = "mfg_eb"` and `PLL_PARENT_EN`, plus three one-entry PLL arrays selected by compatible.
- Integration/deps/risks: custom single-PLL probe mirroring the MCU driver. This depends on the top clock driver exposing `mfg_eb`; probe order and parent-name consistency are the main integration concerns.
