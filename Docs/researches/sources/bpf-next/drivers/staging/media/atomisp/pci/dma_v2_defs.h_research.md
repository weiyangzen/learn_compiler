# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/dma_v2_defs.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/dma_v2_defs.h`
Pure DMA v2 protocol description: command-word layout, fast-block layout, parameter IDs, command IDs, slave address selectors, FSM debug group indices, and device-interface info selectors. It is the low-level source for the higher DMA wrappers; study it with `dma_global.h`/`dma_local.h`, and note the register-selection contract is fragile enough that any missing or mismatched selector macro becomes a functional bug.
