# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgo.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgo.h`
This header extends the generic histogram wrapper with HGO-specific controls and cached runtime settings (`max_rgb`, `num_bins`). It mainly matters when tracing how control values sampled at stream configuration influence frame-end buffer layout.
