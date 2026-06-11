# Research: sources/bpf-next/include/uapi/xen/gntalloc.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/xen/gntalloc.h`
Purpose: ioctl ABI for grant allocation/deallocation and unmap notifications on `/dev/xen/gntalloc`. Key points are variable-length grant-ref arrays, offset-based `mmap()` handoff, and notification flags; risk is userspace needing to size buffers correctly around flexible-array patterns.
