# Research: sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-clk.h

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-clk.h`
- Purpose: MT8186 clock IDs and public prototypes.
- Important symbols/configuration: `enum adsp_clk_id` defines `CLK_TOP_AUDIODSP`, `CLK_TOP_ADSP_BUS`, and `ADSP_CLK_MAX`.
- Dependencies/integration: shared by the MT8186 core driver and clock implementation.
- Risks: enum order must match `adsp_clks[]` in the C file.
- Study notes: simple ABI between platform code and clock helper.
