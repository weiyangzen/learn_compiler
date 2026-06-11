# Research: sources/bpf-next/include/media/videobuf2-memops.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/videobuf2-memops.h`
- Purpose: shared helpers for vb2 memory backends, especially mmap/VMA lifetime tracking and frame-vector creation for user memory.
- Important symbols: `struct vb2_vmarea_handler`, exported `vb2_common_vm_ops`, `vb2_create_framevec()`, and `vb2_destroy_framevec()`.
- Dependencies: `videobuf2-v4l2.h`, `linux/mm.h`, `linux/refcount.h`; allocators use this to standardize VMA open/close refcount handling.
- Integration role: avoids duplicating generic VMA/refcount logic across vmalloc, dma-contig, dma-sg, and USERPTR implementations.
- Risks: `vb2_vmarea_handler` depends on correct `refcount` and `put` callback wiring; mistakes will surface as use-after-free or pinned-page leaks during mmap teardown.
- Study notes: this header is support infrastructure for allocator implementations, not driver-facing queue control.
