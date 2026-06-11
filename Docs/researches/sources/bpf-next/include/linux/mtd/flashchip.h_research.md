# Research: sources/bpf-next/include/linux/mtd/flashchip.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/flashchip.h`
- Purpose: common flash-chip state model used by map/NOR/OneNAND style drivers.
- Key symbols: `flstate_t` unified chip state enum, `struct flchip` timing/state/waitqueue/mutex fields, `struct flchip_shared` for coordinating erase/write contention across partitions or interleaved chips.
- Dependencies/integration: depends on scheduler/waitqueue/mutex types; used as the per-chip concurrency and timing container beneath MTD map drivers. Risk/study notes: comments explicitly allow one `flchip` to represent multiple interleaved chips or partitions, so callers must not assume one-to-one physical mapping.
