# Research: sources/bpf-next/sound/soc/samsung/idma.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/idma.c`
Purpose: platform PCM component for Samsung I2S internal DMA playback path. Key symbols: global `idma` state, `struct idma_ctrl`, `idma_reg_addr_init()`, `idma_hw_params()/prepare()/trigger()/pointer()`, IRQ handler `iis_irq()`, and PCM buffer preallocation via `ioremap()`. Dependencies/integration: coupled to I2S register block and secondary-playback path; registered as `"samsung-idma"` and initialized by `i2s.c` when quirks enable IDMA. Risks/study notes: implementation is global/singleton-like (`idma`, `idma_irq`), so multiple independent instances would be fragile; playback-only; uses raw `request_irq()`/`free_irq()` per open/close and manual IO-mapped buffer management.
