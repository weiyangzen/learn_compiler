# Research: sources/bpf-next/arch/mips/include/asm/pm.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pm.h`
- Purpose: suspend-to-RAM save/restore helpers, mostly as assembler macros, plus the minimal C-visible static suspend state structure.
- Key symbols: assembler macros `SUSPEND_SAVE_*`, `RESUME_RESTORE_*`, `SUSPEND_CACHE_FLUSH`, and C `struct mips_static_suspend_state`.
- Dependencies/integration/risk: depends on pt-reg offsets, CP0 register names, EVA segment registers, and cache flush routine `__flush_cache_all`. Risk is resume ordering: EVA segment state must be restored before dereferencing memory-backed state, and these macros encode that constraint explicitly.
