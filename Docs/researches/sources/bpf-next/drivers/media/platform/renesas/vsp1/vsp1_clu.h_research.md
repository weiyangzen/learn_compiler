# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_clu.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_clu.h`
This header carries CLU state: inherited `vsp1_entity`, control handler, `yuv_mode`, spinlock-protected pending `struct vsp1_dl_body *clu`, and the body pool. The main study point is that CLU table changes are not written directly to registers; they are queued as DL bodies and consumed later by the pipeline.
