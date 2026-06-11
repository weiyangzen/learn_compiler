# Research: sources/bpf-next/drivers/scsi/sun3x_esp.c

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sun3x_esp.c`
Purpose: ESP SCSI frontend for Sun3x systems, adapting the generic `esp_scsi` core to Sun3x DMA and MMIO register layout.

Important symbols/configuration: `sun3x_esp_ops` provides hardware callbacks required by the ESP core (`esp_write8`, `irq_pending`, `reset_dma`, `dma_drain`, `send_dma_cmd`, etc.). The file works around m68k endian/MMIO assumptions with custom `dma_read32`/`dma_write32` macros using raw volatile access.

Dependencies/integration: depends on Sun3x DMA register definitions from `<asm/dma.h>`, DVMA/coherent DMA allocation, platform resources, and `esp_scsi.h` generic infrastructure. `esp_sun3x_probe()` allocates `struct esp`, maps ESP and DMA registers, allocates a coherent command block, requests IRQ, sets chip parameters, then calls `scsi_esp_register()`.

DMA/IRQ notes: DMA setup is relatively simple compared to SBUS ESP. `sun3x_esp_send_dma_cmd()` programs transfer counts, enables DMA direction in CSR, writes DMA address, then dispatches the ESP command. Interrupt pending/error status is derived from DMA CSR bits.

Risks: the raw 32-bit register access workaround is architecture-sensitive and explicitly marked as a temporary hack. Remove path disables DMA interrupts but does not iounmap registers in the visible code, implying cleanup may be delegated inside `scsi_esp_unregister()` or may merit audit.

Study notes: compare this file against `sun_esp.c` to see the minimal board-specific contract expected by `esp_scsi`.
