# Research: sources/bpf-next/drivers/scsi/zorro_esp.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/scsi/zorro_esp.c`
- Purpose: Amiga Zorro front-end for NCR53C9x/ESP controllers with several board-specific DMA engines (Blizzard, CyberStorm, Fastlane).
- Key symbols/config: per-board DMA register structs; per-board `esp_driver_ops` tables; `zorro_esp_probe()` selects board data, maps ESP and DMA registers, allocates `command_block`, and registers with `scsi_esp_register()`.
- Dependencies/integration: plugs into the shared ESP SCSI core (`esp_scsi.h`), Zorro bus, DMA API, and Amiga shared IRQ line; `zorro_esp_priv` carries board-specific shadow state like Fastlane DMA control.
- Risks: many DMA paths encode board quirks directly (address shifting, write-bit conventions, Zorro II vs III assumptions); one Zorro ID is overloaded and corrected heuristically at probe time; comments explicitly note unsupported/partial cases like Oktagon PDMA.
- Study notes: read by board family: generic ESP MMIO helpers first, then board-specific `send_*_dma_cmd()` implementations, then `zorro_esp_probe()` dispatch logic.
