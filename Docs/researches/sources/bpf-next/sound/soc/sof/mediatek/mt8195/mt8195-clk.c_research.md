# Research: sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-clk.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-clk.c`
- Purpose: MT8195 DSP clock-tree setup and runtime gating.
- Important symbols/configuration: `adsp_clks[]` defines six clock handles; `mt8195_adsp_init_clock()` resolves them; `adsp_default_clk_init()` sets parent clocks and then enables/disables the functional clocks; public entrypoints are `adsp_clock_on()` and `adsp_clock_off()`.
- Dependencies/integration: uses `str_on_off()` for debug logs, `struct adsp_priv` clock storage, and MT8195 clock IDs from the header.
- Risks: clock parent programming is part of correctness, not just optimization; enable rollback is carefully staged but still assumes clock-provider names and topology are stable.
- Study notes: unlike MT8186, this platform explicitly re-parents clock muxes before enabling the DSP domain.
