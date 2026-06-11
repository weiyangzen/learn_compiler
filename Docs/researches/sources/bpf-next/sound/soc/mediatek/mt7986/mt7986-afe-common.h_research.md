# Research: sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-afe-common.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt7986/mt7986-afe-common.h`
Common type header for MT7986. It defines two memifs, one ETDM DAI, three IRQs, the private state holding bulk clocks, a PM-runtime bypass flag for regcache initialization, and a `dai_priv[]` scratch array for DAI-specific runtime state. Dependencies are the base AFE framework and Linux clock/list/regmap types. Risk/study note: `dai_priv` is untyped `void *`, so the ETDM implementation must manage allocation and casting carefully.
