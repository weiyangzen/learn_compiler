# Research: sources/bpf-next/arch/um/include/asm/vmlinux.lds.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/vmlinux.lds.h`
- Purpose: linker-script wrapper pulling in UML thread-info definitions before generic linker helpers.
- Important symbols: includes `asm/thread_info.h` and `asm-generic/vmlinux.lds.h`.
- Dependencies/integration: used by UML linker scripts.
- Risks/study notes: tiny but important for section/layout macros that depend on thread-stack sizing.
