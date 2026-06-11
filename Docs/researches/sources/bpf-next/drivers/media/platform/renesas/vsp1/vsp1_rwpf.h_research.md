# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rwpf.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_rwpf.h`
Shared RWPF data model: `struct vsp1_rwpf` carries entity identity, V4L2 controls, negotiated pixel format, selected `vsp1_format_info`, alpha/flip/output-format state, current DMA addresses, writeback flag, and the WPF display-list manager pointer. This header is the glue between video nodes, pipeline logic, and formatter implementations; study `pipe_index`, `flip.pending/active`, and `mem.addr[3]`, since those fields drive readiness, per-frame rotation/flip, and partitioned DMA programming.
