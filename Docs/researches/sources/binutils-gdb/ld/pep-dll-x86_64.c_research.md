# Research: sources/binutils-gdb/ld/pep-dll-x86_64.c

Source group: `group-000497-34f62d73d7ac`
Grouped report: `Docs/researches/groups/group-000497-34f62d73d7ac_research.md`

## `sources/binutils-gdb/ld/pep-dll-x86_64.c`
Same pattern as the AArch64 wrapper, but for x86-64 PE+ via `COFF_WITH_pex64` and inclusion of `pep-dll.c`.

Important configuration:
- `COFF_WITH_pex64` chooses the PE+ x86-64 COFF machinery.

Integration role: target-specific build wrapper for the shared PE+ DLL implementation.

Risks: same macro-include maintenance risks as the AArch64 wrapper.

Study notes: behavior differences live in `pe-dll.c` under `#ifdef pe_use_plus` and in target tables, not in this wrapper.
