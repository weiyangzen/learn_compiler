# Research: sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d-regs.h

Source group: `group-002216-76e4cbfd1847`
Grouped report: `Docs/researches/groups/group-002216-76e4cbfd1847_research.md`

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d-regs.h`
- Purpose: DMA2D register map, bit masks, and a few hardware limits/defaults.
- Important symbols/configuration: control/status register offsets (`DMA2D_CR_REG`, `DMA2D_ISR_REG`, etc.), interrupt flags, pixel-format-control masks, `MAX_WIDTH/MAX_HEIGHT`, default frame size constants, and a small subset of color mode values.
- Dependencies: used by both `dma2d-hw.c` and `dma2d.c`.
- Integration role: forms the hardware-facing ABI for the DMA2D driver’s MMIO operations.
- Risks: numeric constants must match the IP exactly; mistakes here corrupt all higher-level logic. Only a subset of cmode values is declared, so supported formats are intentionally narrow.
- Study notes: `NLR`, `FG/BG/OUT PFCCR`, and interrupt bits are the key register groups to understand.
