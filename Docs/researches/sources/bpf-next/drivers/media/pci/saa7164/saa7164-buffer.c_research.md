# Research: sources/bpf-next/drivers/media/pci/saa7164/saa7164-buffer.c

Source group: `group-002173-69150f13d0d2`
Grouped report: `Docs/researches/groups/group-002173-69150f13d0d2_research.md`

## `sources/bpf-next/drivers/media/pci/saa7164/saa7164-buffer.c`
Manages DMA buffer objects for SAA7164 streaming ports, including coherent allocation of payload memory and page-table memory, hardware activation, per-port buffer register programming, and separate userspace-side staging buffers. Important symbols are `saa7164_buffer_alloc()/dealloc()`, `saa7164_buffer_activate()`, `saa7164_buffer_cfg_port()`, and the cached hardware-streaming fields `pitch`, `numberoflines`, `buffercount`; it depends on DMA-coherent PCI allocation, MMIO register writes, and port descriptors populated by the API layer. Risks/study notes: the `len` argument is effectively ignored in favor of a fixed page-table-backed size, there are TODOs around 32/64-bit pointer programming and page-table math, and `BUG_ON` asserts are used in queue setup.
