# Research: sources/bpf-next/sound/soc/samsung/idma.h

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/idma.h`
Purpose: tiny shared header for Samsung IDMA. Key symbols: `idma_reg_addr_init()`, `LPAM_DMA_{STOP,START}`, `MAX_IDMA_PERIOD`, `MAX_IDMA_BUFFER`. Dependencies/integration: consumed by `i2s.c` and `idma.c`. Risks/study notes: buffer limits are fixed in header, so machine/runtime tuning is not exposed.
