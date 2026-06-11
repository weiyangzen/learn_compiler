# Research: sources/bpf-next/include/media/videobuf2-dma-sg.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/videobuf2-dma-sg.h`
- Purpose: thin declaration header for the vb2 scatter/gather DMA allocator.
- Important symbols: `vb2_dma_sg_plane_desc()` casts a plane cookie to `struct sg_table *`, and `vb2_dma_sg_memops` exports the allocator implementation.
- Dependencies: layered over `videobuf2-v4l2.h`; drivers must pair it with queues actually backed by SG allocator cookies.
- Integration role: gives drivers a canonical way to obtain SG metadata for DMA programming from a vb2 buffer plane.
- Risks: same cookie-typing hazard as the contiguous variant; consumers must not mix allocators or assume a DMA address exists when only SG tables are available.
- Study notes: this file’s value is type convention, not logic; allocator choice determines what the cookie means.
