# Research: sources/bpf-next/drivers/media/common/videobuf2/videobuf2-memops.c

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/videobuf2-memops.c`
Purpose: shared utility code for `vb2` memory backends: frame-vector pinning helpers and common VMA refcount tracking.

Important symbols/configuration:
- `vb2_create_framevec()` pins a user virtual range into a `frame_vector`, requiring a complete PFN set.
- `vb2_destroy_framevec()` releases pinned frames/pages.
- `vb2_common_vm_ops` increments/decrements allocator refcounts through `vb2_vmarea_handler`.

Dependencies/integration:
- Depends on `get_vaddr_frames`, `put_vaddr_frames`, `frame_vector_*`, and `refcount_t`.
- Used by vmalloc, dma-contig, and dma-sg backends for USERPTR handling and mmap lifetime management.

Risks:
- Partial frame acquisition is treated as failure, so callers must handle `ERR_PTR(-EFAULT)`.
- `vma->vm_private_data` must point at a valid `vb2_vmarea_handler`, or refcounting breaks.

Study notes:
- This file is the common ownership/lifetime glue that keeps allocator implementations smaller.
- The VMA open/close hooks are the reason exported/mmapped buffers remain pinned while userspace mappings exist.
