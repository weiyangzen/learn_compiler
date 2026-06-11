# Research: sources/bpf-next/arch/loongarch/include/asm/bug.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/bug.h`
Architecture BUG/WARN encoding for trap-based faulting and optional bug tables. Key macros are `ASM_BUG_FLAGS`, `BUG`, `__WARN_FLAGS`, verbose location emission under `CONFIG_DEBUG_BUGVERBOSE`, and `__bug_table` population under `CONFIG_GENERIC_BUG`. This ties break instructions to objtool/instrumentation and generic bug handling; main risk is section layout sensitivity and inline-asm correctness.
