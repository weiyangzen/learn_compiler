# Research: sources/binutils-gdb/gprof/sparc.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/sparc.c`
Purpose: SPARC static direct-call scanner.

Important symbols: `CALL` opcode mask and `sparc_find_call`, which scans 4-byte instructions, decodes relative call destinations, and adds arcs when a destination matches a symbol exactly.

Dependencies/integration: same shared scanner infrastructure through `core_text_space`, `core_bfd`, `hist_check_address`, `sym_lookup`, `arc_add`.

Risks/study notes: opcode check is coarse (`insn & CALL`), so validity relies on subsequent symbol/histogram filtering.
