# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-udma.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-udma.c`
- Purpose: user-buffer DMA mapping and scatter-gather preparation for decoder/OSD/YUV host-to-device transfers.
- Important symbols: `ivtv_udma_get_page_info`, `ivtv_udma_fill_sg_list`, `ivtv_udma_fill_sg_array`, `ivtv_udma_setup`, `ivtv_udma_unmap`, `ivtv_udma_alloc`, `ivtv_udma_prepare`, `ivtv_udma_start`.
- Dependencies: page pinning, bounce pages for highmem, DMA SG mapping, shared `itv->udma` state, and IRQ completion/wait handling elsewhere.
- Integration role: bridges userspace memory into hardware DMA descriptors; used by YUV frame ioctls and framebuffer DMA writes.
- Risks: pinned-page lifetime must match DMA completion precisely; highmem bounce copying adds complexity; single shared UDMA state implies serialization requirements.
- Study notes: setup builds SG descriptors with a split point for Y/UV planes, but generic `ivtv_udma_setup` also serves simpler linear destinations such as OSD writes.
