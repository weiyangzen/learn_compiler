# Research: sources/bpf-next/arch/um/kernel/initrd.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/initrd.c`
- Purpose: initrd image loader for UML.
- Important symbols: `initrd` setup variable, `read_initrd()`, `uml_initrd_setup()`.
- Dependencies/integration: uses `uml_load_file()` and fills global `initrd_start`/`initrd_end`.
- Risks/study notes: if loading fails it silently returns `0`; caller must treat absence of an initrd as non-fatal.
