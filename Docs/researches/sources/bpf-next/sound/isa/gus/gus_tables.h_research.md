# Research: sources/bpf-next/sound/isa/gus/gus_tables.h

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_tables.h`
- Header for static GF1 lookup tables; only `snd_gf1_atten_table` is actually instantiated here under `__GUS_TABLES_ALLOC__`.
- External declaration mode lets one C file own storage (`gus_volume.c`) while others reference it.
- Integration role is purely numeric support for volume/frequency math; the commented-out scale table shows historical unused data.
- Study note: because storage depends on a macro include pattern, include discipline matters to avoid duplicate definitions.
