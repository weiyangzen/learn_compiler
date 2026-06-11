# Research: sources/bpf-next/drivers/scsi/elx/include/efc_common.h

Source group: `group-003197-a8150823cfb8`
Grouped report: `Docs/researches/groups/group-003197-a8150823cfb8_research.md`

## `sources/bpf-next/drivers/scsi/elx/include/efc_common.h`
Purpose: minimal common definitions shared across the Broadcom EFC code, mainly DMA buffer description and logging helpers.

Important symbols/configuration: `struct efc_dma` wraps virtual pointer, original allocation pointer, DMA address, size/len, and owning `pci_dev`. Logging macros (`efc_log_crit/err/warn/info/debug`) route through `dev_*` on `efc->pci->dev`.

Dependencies/integration: only includes `<linux/pci.h>`. This is a foundational header included by `efclib.h` and `efc.h`.

Risks/study notes: the logging macros assume `efc->pci` is always valid. `struct efc_dma` is reused for coherent DMA and pool-backed buffers, so callers must understand which free path matches which allocator.
