# Research: sources/bpf-next/arch/sh/lib/libgcc.h

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/lib/libgcc.h`
- Purpose: local type definitions supporting bundled libgcc-style arithmetic helpers.
- Important symbols: `word_type`, endian-specific `struct DWstruct`, and `DWunion` for split 64-bit access.
- Dependencies/integration: included by arithmetic helper sources that mimic libgcc internals.
- Risks/study notes: endian branch is mandatory; wrong packing breaks multiword arithmetic routines.
