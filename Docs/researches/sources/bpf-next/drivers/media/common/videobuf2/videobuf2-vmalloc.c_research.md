# Research: sources/bpf-next/drivers/media/common/videobuf2/videobuf2-vmalloc.c

Source group: `group-002104-24c866696b73`
Grouped report: `Docs/researches/groups/group-002104-24c866696b73_research.md`

## `sources/bpf-next/drivers/media/common/videobuf2/videobuf2-vmalloc.c`
Purpose: `vb2_mem_ops` backend using `vmalloc`/kernel virtual memory, mainly for CPU-accessed buffers and optional DMA-BUF sharing.

Important symbols/configuration:
- `struct vb2_vmalloc_buf` stores vaddr, frame vector, refcount/VMA handler, DMA direction, and optional imported/exported DMA-BUF.
- `vb2_vmalloc_alloc` uses `vmalloc_user`; USERPTR is handled by `vb2_vmalloc_get_userptr` via frame vectors and either `vm_map_ram` or `ioremap`.
- MMAP is implemented with `remap_vmalloc_range`.
- Under `CONFIG_HAS_DMA`, this backend can export DMA-BUFs through SG tables synthesized from vmalloc pages.

Dependencies/integration:
- Depends on vmalloc, frame vectors, page translation helpers, optional DMA-BUF APIs, and shared `vb2_common_vm_ops`.
- `CONFIG_DVB_MMAP` explicitly selects `VIDEOBUF2_VMALLOC`, which matches DVB’s mmap-oriented use in this subset.

Risks:
- There are no explicit `prepare`/`finish` cache-sync memops here, so this backend is a poor fit for non-coherent device DMA paths.
- USERPTR fallback to `ioremap` only works for physically contiguous PFN ranges.
- Imported DMABUF support only maps via `dma_buf_vmap`; it does not create DMA mappings for a device.

Study notes:
- This backend is best read as “CPU-addressable backing store” rather than “generic DMA backend”.
- It is the simplest allocator structurally, which makes it useful for understanding the memops contract.
