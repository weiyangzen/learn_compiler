# Research: sources/bpf-next/include/dt-bindings/sound/audio-graph.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/sound/audio-graph.h`
Audio-graph trigger-order constants for DPCM/graph binding properties (`SND_SOC_TRIGGER_LINK`, `COMPONENT`, `DAI`, `SIZE`). This file documents default ordering in comments and provides stable small enums for DT properties such as `link-trigger-order`. Risk: `SND_SOC_TRIGGER_SIZE` is explicitly “should be last,” so reordering breaks parser assumptions.
