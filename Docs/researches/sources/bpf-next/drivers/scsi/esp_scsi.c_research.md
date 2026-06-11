# Research: sources/bpf-next/drivers/scsi/esp_scsi.c

Source group: `group-003200-4b097870b141`
Grouped report: `Docs/researches/groups/group-003200-4b097870b141_research.md`

## `sources/bpf-next/drivers/scsi/esp_scsi.c`
- Purpose: generic NCR/Emulex ESP-family SCSI core driver implementing selection/reselection, DMA/PIO data movement, message negotiation, autosense, reset/error recovery, interrupt state machine, and SCSI host registration.
- Important symbols/configuration: debug bitmap `esp_debug`; bus reset settle parameter `esp_bus_reset_settle`; command/event logging helpers; DMA helpers `esp_map_dma`, `esp_cur_dma_addr`, `esp_advance_dma`; negotiation helpers `esp_need_to_nego_*`, `esp_setsync`; queueing/state-machine core `esp_maybe_execute_command`, `esp_process_event`, `__esp_interrupt`; reset/EH paths; exported APIs `scsi_esp_cmd`, `scsi_esp_intr`, `scsi_esp_register`, `scsi_esp_unregister`, `scsi_esp_template`.
- Dependencies: `esp_scsi.h` register/ABI definitions, SCSI SPI transport helpers, frontend-supplied `esp_driver_ops`, host lock discipline, DMA APIs, and optional `CONFIG_SCSI_ESP_PIO`.
- Integration role: frontend bus-specific ESP drivers are expected to allocate/populate `struct esp`, implement low-level register/DMA ops, then call `scsi_esp_register()`. This file owns almost all protocol and transport state.
- Risks: complex interrupt-driven state machine with many chip-revision branches; reconnect/tag/autosense paths are subtle and can fail into reset; several comments explicitly call out incomplete or “XXX” behavior around DMA errors, reset escalation, and disconnected-command aborts.
- Study notes: understand it as layered state: queue management, per-target negotiation state, per-command DMA pointers, then IRQ/event processing. The comments around reset, reselect, and negotiation are unusually informative and worth following closely.
