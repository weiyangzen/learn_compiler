# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-clk.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-clk.c`
Clock initialization and top-level enable/disable path for MT6797. `aud_clks[]` names the required clocks, `mt6797_init_clock()` allocates/stores them in `afe_priv->clk`, and `mt6797_afe_enable_clock()` enables infra/audio mux clocks and re-parents `top_mux_audio` to `top_clk26m_clk`. Dependencies are `struct mt6797_afe_private`, Linux clock API, and probe/runtime PM paths in the PCM driver. Risk: the error path returns `0` after unwind instead of the failing `ret`, which can mask clock bring-up failures from callers.
