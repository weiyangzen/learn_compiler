# Research: sources/bpf-next/include/dt-bindings/media/video-interfaces.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/media/video-interfaces.h`
Purpose: shared media-endpoint bus/interface constants. Important symbols are `MEDIA_BUS_TYPE_*`, CSI-2 C-PHY line-order permutations, and pixel-clock sample edge modes. No includes. Risks/study notes: line-order enums only make sense for C-PHY, while clock-edge enums are shared across multiple bus types.
