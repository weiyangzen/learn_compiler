# Research: sources/bpf-next/arch/x86/include/asm/asm-prototypes.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/asm-prototypes.h`
- Purpose: collects extern prototypes and prerequisite headers for assembly-visible or low-level helper functions.
- Important symbols: `cmpxchg8b_emu()` declaration under `!CONFIG_X86_CX8`, `__ref_stack_chk_guard` under `CONFIG_STACKPROTECTOR`.
- Dependencies/integration: aggregates many arch headers (`ftrace`, `checksum`, `mce`, `special_insns`, `fred`, `nospec-branch`) plus generic asm prototypes.
- Risks/study notes: mostly a consolidation header; inclusion order matters because it feeds assembly-adjacent code with prototypes and macros.
