# Research: sources/bpf-next/drivers/mmc/host/pxamci.h

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/pxamci.h`
- Purpose: register map and bit definitions for the PXA MMC controller used by `pxamci.c`.
- Important symbols/configuration: register offsets (`MMC_STRPCL`, `MMC_STAT`, `MMC_CMDAT`, FIFO/data regs), status/error bits, command format bits (`CMDAT_*`), interrupt masks (`MMC_I_MASK_ALL`, `END_CMD_RES`, `DATA_TRAN_DONE`, `SDIO_INT`), and FIFO control constants.
- Dependencies/integration: consumed directly by `pxamci.c`; CPU-config-dependent `MMC_I_MASK_ALL` changes interrupt mask width for PXA27x/PXA3xx.
- Risks: header documents the controller ABI but not behavior; misuse of status vs interrupt definitions would be easy because some names overlap semantically.
- Study notes: read this alongside `pxamci_start_cmd()`, `pxamci_cmd_done()`, and `pxamci_irq()` to map software state transitions onto raw register bits.
