# Research: sources/bpf-next/drivers/media/pci/tw68/tw68-reg.h

Source group: `group-002176-c2606fb14a47`
Grouped report: `Docs/researches/groups/group-002176-c2606fb14a47_research.md`

## `sources/bpf-next/drivers/media/pci/tw68/tw68-reg.h`
- Purpose: TW68xx register offsets, interrupt bits, DMA/RISC opcodes, video standard constants, and pixel-format constants.
- Important symbols/config: PCI/MMIO register offsets (`TW68_*`), interrupt bits (`TW68_DMAPI`, `TW68_FFOF`, etc.), RISC opcodes (`RISC_JUMP`, `RISC_LINESTART`, `RISC_INLINE`), standard IDs (`VideoFormat*`), and output format bits (`ColorFormat*`).
- Dependencies: included by all TW68 sources through `tw68.h`.
- Integration role: hardware contract for init, scaling, DMA engine setup, and buffer-RISC programming.
- Risks: comments are sparse compared with TW5864, so understanding register semantics depends more on driver code.
- Study notes: the RISC instruction encodings here are central to `tw68-risc.c`; format bits are consumed when arming DMA in `tw68_video_start_dma`.
