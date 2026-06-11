# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_dl.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_dl.h`
This header exposes the DL manager/body/list API and the frame-end flags used by both core and DRM code, plus the externally visible `struct vsp1_dl_ext_cmd`. It is the contract to read alongside `vsp1_dl.c` when tracing how entities contribute register writes to a frame submission.
