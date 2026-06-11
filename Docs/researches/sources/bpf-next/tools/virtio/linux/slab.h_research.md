# Research: sources/bpf-next/tools/virtio/linux/slab.h

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/linux/slab.h`
Only defines GFP flag constants such as `GFP_KERNEL` and `__GFP_ZERO`. Like `device.h`, the header guard is malformed because `LINUX_SLAB_H` is never defined.
