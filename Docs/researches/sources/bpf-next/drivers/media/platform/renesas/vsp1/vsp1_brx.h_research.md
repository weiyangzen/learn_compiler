# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_brx.h

Source group: `group-002204-3a9a737aab07`
Grouped report: `Docs/researches/groups/group-002204-3a9a737aab07_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_brx.h`
This header defines `struct vsp1_brx`, its per-input RPF attachments, base register offset, control handler, and `to_brx()` helper. It is lightweight but important because other files, especially DRM pipeline setup, mutate `inputs[]` to describe live composition topology.
