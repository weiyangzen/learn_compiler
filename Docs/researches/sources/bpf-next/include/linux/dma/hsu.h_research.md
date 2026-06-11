# Research: sources/bpf-next/include/linux/dma/hsu.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/hsu.h`
Purpose: integration API for Intel High Speed UART DMA.

Important symbols: `struct hsu_dma_chip`, internal-user helpers `hsu_dma_get_status()` and `hsu_dma_do_irq()`, plus platform probe/remove functions with `CONFIG_HSU_DMA` stubs. Dependencies include platform data, I/O-mapped registers, and the generic device model.

Integration role: a platform driver describes the register window and IRQ, then hands control to the HSU DMA core; other internal code can query per-channel status or dispatch IRQ handling. Risks: several stubs return success-like values even when the feature is disabled, so callers must be careful about build assumptions.

Study notes: the comment says `pdata` but the struct as shown does not contain a `pdata` field, which is a small documentation/API drift worth noticing.
