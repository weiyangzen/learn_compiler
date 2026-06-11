# Research: sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-clk.h

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-clk.h`
- Purpose: MT8195 clock ID enum and public prototypes.
- Important symbols/configuration: `enum adsp_clk_id` defines the six clock handles used by `mt8195-clk.c`.
- Dependencies/integration: shared by the MT8195 platform driver and clock helper.
- Risks: array order in C must match enum values.
- Study notes: header is small but establishes the clock-tree contract.
