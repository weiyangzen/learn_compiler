# Research: sources/binutils-gdb/include/som/clock.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/som/clock.h`
- Purpose: external SOM timestamp record layout.
- Important symbols: `struct som_external_clock` with 4-byte seconds and nanoseconds fields.
- Integration role: reused by multiple SOM external headers to preserve exact file layout.
- Risks/study notes: raw byte arrays mean consumers must perform endian conversion themselves.
