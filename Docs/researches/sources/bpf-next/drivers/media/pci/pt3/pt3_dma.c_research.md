# Research: sources/bpf-next/drivers/media/pci/pt3/pt3_dma.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/pt3/pt3_dma.c`
- Purpose: PT3 DMA buffer allocation, descriptor-ring construction, start/stop control, and transport packet extraction from the DMA ring.
- Important symbols/config: `PT3_ACCESS_UNIT`, canary byte `PT3_BUF_CANARY`, `get_dma_base()` FE-to-register mapping, `pt3_start_dma()`, `pt3_stop_dma()`, `pt3_alloc_dmabuf()`, `pt3_init_dmabuf()`, and `pt3_proc_dma()`.
- Dependencies/integration: used by `pt3.c` streaming threads; descriptor/data buffers are allocated coherently against the PCI device and then fed into `dvb_dmx_swfilter_packets()`.
- Risks/study notes: DMA completion is polled indirectly by watching canary bytes in memory rather than explicit interrupts; `pt3_proc_dma()` has a wraparound path when an access unit spans buffer end; FE indices 1 and 2 are swapped in `get_dma_base()`, which is easy to miss.
