# Research: sources/bpf-next/arch/arm64/kernel/vdso32/note.c

Source group: `group-000734-2c13c506509f`
Grouped report: `Docs/researches/groups/group-000734-2c13c506509f_research.md`

## `sources/bpf-next/arch/arm64/kernel/vdso32/note.c`
Purpose: emits the compat vDSO note section and build salt. It uses `ELFNOTE32("Linux", 0, LINUX_VERSION_CODE)` and `BUILD_SALT`. Dependencies are ELF note helpers and the build-salt machinery. Risk is low and mostly metadata-related.
