# Research: sources/elfutils/tests/elfcopy.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/elfcopy.c`
Purpose: comprehensive ELF copier that can use read or mmap mode and optionally rewrite section offsets in reversed order while preserving layout where required. Important symbols/config: `setshstrndx`, `copy_elf`, `--mmap`, `--reverse-offs`, extended-index handling for `e_shstrndx`, PHDR copy, SHDR/data copy, and optional explicit `ELF_F_LAYOUT`. Dependencies/integration: `libelf`/`gelf` read-write APIs. Risk: offset-reversal logic intentionally perturbs layout and relies on detailed section invariants; this is stronger as a libelf stress test than as a generic copier.
