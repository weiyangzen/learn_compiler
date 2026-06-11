# Research: sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-clk.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt6797/mt6797-afe-clk.h`
Minimal export header for MT6797 clock lifecycle APIs. It exists solely to let the PCM driver call `mt6797_init_clock()`, `mt6797_afe_enable_clock()`, and `mt6797_afe_disable_clock()` without including the implementation. Study note: no per-interface clock APIs are exposed here; MT6797 uses a simpler always-on-at-runtime model than MT2701.
