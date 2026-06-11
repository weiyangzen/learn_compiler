# Research: sources/bpf-next/drivers/scsi/mac_esp.c

Source group: `group-003230-c0143aa3a20e`
Grouped report: `Docs/researches/groups/group-003230-c0143aa3a20e_research.md`

## `sources/bpf-next/drivers/scsi/mac_esp.c`
- Purpose: Macintosh Quadra front-end for the generic ESP SCSI core, providing register access and pseudo-DMA/PIO transport.
- Important symbols/config: `struct mac_esp_priv` stores PDMA register pointers; `mac_esp_write8/read8()` handle Nubus-spaced registers; `MAC_ESP_PDMA_LOOP` is the 68k inline-asm transfer engine; `mac_esp_send_pdma_cmd()` drives PDMA transfers; `mac_scsi_esp_intr()` services up to two shared ESP instances on one edge-triggered IRQ; `esp_mac_probe()` selects hardware variant behavior based on `macintosh_config->scsi_type`.
- Dependencies: generic ESP layer (`esp_scsi.h`, `scsi_esp_register()`, `scsi_esp_intr()`), Macintosh VIA/Nubus/platform APIs, and 68k inline assembly support.
- Integration role: adapts platform-specific register spacing and PDMA signaling to the reusable ESP SCSI core.
- Risks: `mac_esp_ops` is a global struct, but probe mutates its `send_dma_cmd` function when a PIO-only controller is found, which can affect all instances rather than just one device; the shared-IRQ registration intentionally expects the second `request_irq()` to fail and falls back to a global dispatch table, which is fragile; the PDMA path relies on fault-table-backed asm and hardware polling loops.
- Study notes: focus on the three Quadra variants first: Quadra uses PDMA without `pdma_regs`, Quadra2 adds PDMA status regs, Quadra3 falls back to PIO and disables sync.
