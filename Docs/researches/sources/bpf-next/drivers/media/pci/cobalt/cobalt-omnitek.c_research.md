# Research: sources/bpf-next/drivers/media/pci/cobalt/cobalt-omnitek.c

Source group: `group-002157-1635e6eb0bde`
Grouped report: `Docs/researches/groups/group-002157-1635e6eb0bde_research.md`

## `sources/bpf-next/drivers/media/pci/cobalt/cobalt-omnitek.c`
- Purpose: Omnitek scatter-gather DMA controller support and descriptor construction.
- Important symbols: DMA capability/status bit definitions; `omni_sg_dma_start()`, `omni_sg_dma_abort_channel()`, `is_dma_done()`, `omni_sg_dma_init()`; descriptor helpers `descriptor_list_create`, `chain`, `loopback`, `end_of_chain`, `interrupt_enable/disable`, `allocate/free`.
- Dependencies: BAR0 DMA engine registers, Linux scatterlists, coherent DMA allocations.
- Integration role: lower-level DMA backend used by VB2 streaming for video/audio capture and output.
- Risks: descriptor generation depends on exact stride/width semantics and hardcoded local markers `0x11111111`/`0x22222222`; several alignment assumptions only `WARN_ON`; descriptor chaining bugs would directly corrupt DMA flow.
- Study notes: `descriptor_list_create()` is the main translation from Linux SG buffers to Omnitek hardware descriptors.
