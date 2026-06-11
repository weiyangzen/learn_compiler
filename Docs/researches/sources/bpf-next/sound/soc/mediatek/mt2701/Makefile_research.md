# Research: sources/bpf-next/sound/soc/mediatek/mt2701/Makefile

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt2701/Makefile`
Kbuild manifest for MT2701 audio support. `snd-soc-mt2701-afe.o` is a composite platform driver built from `mt2701-afe-pcm.o` and `mt2701-afe-clock-ctrl.o`, while machine drivers `mt2701-cs42448.o` and `mt2701-wm8960.o` are gated by separate codec-specific Kconfig symbols. Integration role is straightforward: this is the build-level split between reusable AFE core and board/codec bindings. Study note: any new MT2701 source file must be added either to the composite `*-y` list or as another `obj-$(CONFIG_...)` machine target.
