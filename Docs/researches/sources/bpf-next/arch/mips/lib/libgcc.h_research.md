# Research: sources/bpf-next/arch/mips/lib/libgcc.h

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/libgcc.h`
Purpose: local type/layout definitions for libgcc-style multiword helpers.

Important symbols/configuration: `word_type`, endian-dependent `DWstruct`/`TWstruct`, unions `DWunion` and `TWunion`, and `ti_type` for 128-bit arithmetic on 64-bit MIPSr6.

Dependencies/integration: consumed by helpers like `multi3.c`.

Risks: structure layout is endian-sensitive by design.

Study notes: this header exists to model split high/low halves in compiler helper implementations.
