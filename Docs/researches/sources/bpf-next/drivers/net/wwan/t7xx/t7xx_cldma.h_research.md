# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_cldma.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_cldma.h`
- Purpose: declares CLDMA register map, bit definitions, queue counts, hardware mode enum, and the low-level CLDMA API.
- Important symbols/configuration: queue counts `CLDMA_TXQ_NUM`/`CLDMA_RXQ_NUM`, interrupt bit masks, physical base addresses, register offsets, reset bits, `struct t7xx_cldma_hw`, and function prototypes for start/stop/status/IRQ helpers.
- Dependencies/integration: consumed by both the register helper layer and the higher-level CLDMA HIF implementation.
- Risks/study notes: this is the authoritative visible hardware map for CLDMA in this subset; changing constants would directly affect MMIO behavior.
