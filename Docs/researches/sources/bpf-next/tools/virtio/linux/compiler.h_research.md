# Research: sources/bpf-next/tools/virtio/linux/compiler.h

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/linux/compiler.h`
Core compiler/annotation shim for the userspace virtio subtree. Important symbols are `READ_ONCE`, `WRITE_ONCE`, `data_race()`, `__aligned`, and `__must_check`, plus the `__user` redefine dance around kernel headers. Risk: this is only a partial semantic emulation of kernel compiler barriers and annotations.
