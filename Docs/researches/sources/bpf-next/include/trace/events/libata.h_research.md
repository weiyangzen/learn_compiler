# Research: sources/bpf-next/include/trace/events/libata.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/libata.h`
- Purpose: very rich libata trace surface for ATA command issue/completion, taskfile loading, DMA, error handling, resets, PIO state machine, and data transfer.
- Important symbols: large symbolic tables for opcodes/errors/protocol/device class/HSM state; many helper parsers like `libata_trace_parse_status()`; reusable templates for queued commands, resets, EH actions, and transfers.
- Dependencies/integration: depends deeply on libata structs (`ata_queued_cmd`, `ata_taskfile`, `ata_link`, `ata_port`, `ata_device`) and external parser helpers to turn bitfields into readable trace text.
- Risk/study note: this header mirrors ATA taskfile layout closely, making it strong for protocol debugging but highly coupled to libata internals and trace formatting helpers.
