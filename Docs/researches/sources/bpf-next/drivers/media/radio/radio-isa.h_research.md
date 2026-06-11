# Research: sources/bpf-next/drivers/media/radio/radio-isa.h

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-isa.h`
- Purpose: interface contract for ISA radio framework users.
- Important symbols: `struct radio_isa_card`, `struct radio_isa_ops`, `struct radio_isa_driver`, plus exported probe/match/remove helpers and optional PnP hooks.
- Integration/risk/study notes: board drivers plug in by filling ops and metadata, so this header defines the extension points and lifetime expectations. Study this before any ISA radio driver because nearly all board files are thin adapters around it.
