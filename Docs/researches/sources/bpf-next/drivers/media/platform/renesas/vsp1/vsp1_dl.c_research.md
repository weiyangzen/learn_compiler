# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_dl.c

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_dl.c`
This is the display-list engine for VSP1: it allocates DMA-backed bodies and headers, supports optional extended commands, manages free/active/queued/pending lists, and commits updates differently for continuous DRM-style pipelines versus single-shot mem2mem/VSPX use. Important symbols are the pool types, `vsp1_dl_list_commit()`, `vsp1_dlm_irq_frame_end()`, and `vsp1_dlm_create()`; it is central integration glue for most entities, and the main risk/study area is queue-state correctness under races, especially the “drop older pending DL unless internally awaited” behavior in continuous mode.
