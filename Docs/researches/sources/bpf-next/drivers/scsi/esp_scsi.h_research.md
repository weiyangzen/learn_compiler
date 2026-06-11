# Research: sources/bpf-next/drivers/scsi/esp_scsi.h

Source group: `group-003200-4b097870b141`
Grouped report: `Docs/researches/groups/group-003200-4b097870b141_research.md`

## `sources/bpf-next/drivers/scsi/esp_scsi.h`
- Purpose: shared hardware/protocol definition header for the ESP core, describing register map, bitfields, driver-private state, revision taxonomy, and frontend driver contract.
- Important symbols: register offsets (`ESP_*`), command/status/interrupt bit definitions, timing macros (`ESP_NEG_DEFP`, `ESP_HZ_TO_CYCLE`, `ESP_TICK`), revision enum `esp_rev`, core structs `esp_cmd_priv`, `esp_cmd_entry`, `esp_lun_data`, `esp_target_data`, `esp_event_ent`, `esp_driver_ops`, and `struct esp`.
- Configuration/ABI role: encodes many hardware differences in flags and enums, including wide/differential support, FIFO behavior, DMA mapping strategy, negotiation state, event types, and frontend callbacks.
- Dependencies: Linux SCSI core types, SPI transport data, scatterlists, completions, DMA types.
- Integration role: frontend drivers include this header to implement `esp_driver_ops` and populate `struct esp`; `esp_scsi.c` depends on it for all state and register semantics.
- Risks: many fields are tightly coupled to the core state machine, so frontends must satisfy the documented probe/setup contract exactly; several flags have chip-specific semantics and are easy to misuse.
- Study notes: the large comment near the end is effectively the frontend integration checklist. It is the quickest way to understand what the core expects from hardware-specific wrappers.
