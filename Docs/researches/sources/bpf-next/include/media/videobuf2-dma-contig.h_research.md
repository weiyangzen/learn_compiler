# Research: sources/bpf-next/include/media/videobuf2-dma-contig.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/media/videobuf2-dma-contig.h`
- Purpose: thin declaration header for the vb2 physically-contiguous DMA allocator.
- Important symbols: `vb2_dma_contig_plane_dma_addr()` converts a plane cookie into `dma_addr_t`, `vb2_dma_contig_set_max_seg_size()`, `vb2_dma_contig_clear_max_seg_size()`, and exported allocator ops `vb2_dma_contig_memops`.
- Dependencies: builds on `videobuf2-v4l2.h` and DMA mapping APIs; callers are expected to have queues configured with this allocator’s `vb2_mem_ops`.
- Integration role: lets drivers recover DMA bus addresses from vb2 plane cookies without knowing allocator-private structs.
- Risks: `vb2_dma_contig_plane_dma_addr()` blindly dereferences the cookie as `dma_addr_t *`; misuse with the wrong allocator or unset plane cookie will fail badly.
- Study notes: this header is intentionally minimal; the real contract is the cookie shape imposed by `vb2_dma_contig_memops`.
