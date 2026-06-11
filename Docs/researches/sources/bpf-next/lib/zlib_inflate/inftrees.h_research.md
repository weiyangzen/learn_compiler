# Research: sources/bpf-next/lib/zlib_inflate/inftrees.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inftrees.h`
- Private header for inflate decode tables.
- Defines the compact `code` entry format, the `codetype` enum, the `ENOUGH`/`MAXD` sizing constants, and the `zlib_inflate_table()` prototype.
- Study note: understanding `op/bits/val` semantics here makes both `inflate.c` and `inffast.c` much easier to read.
