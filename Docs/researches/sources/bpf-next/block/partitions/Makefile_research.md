# Research: sources/bpf-next/block/partitions/Makefile

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/partitions/Makefile`
- Purpose: build map for partition parser objects.
- Important symbols: always builds `core.o` when `CONFIG_BLOCK=y`; each parser object is gated by its corresponding config symbol.
- Dependencies: directly mirrors the Kconfig options for partition formats.
- Integration role: compiled object set determines which parser entry points can be referenced from `check_part[]` in `core.c`.
- Risks/study notes: build order does not define probe order; that ordering is hard-coded in `core.c`.
