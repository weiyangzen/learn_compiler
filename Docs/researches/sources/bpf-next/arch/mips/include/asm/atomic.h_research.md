# Research: sources/bpf-next/arch/mips/include/asm/atomic.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/atomic.h`
Purpose: MIPS atomic integer operations built on LL/SC with IRQ-disabled fallbacks. Key symbols: `arch_atomic_*`, `arch_atomic64_*`, `ATOMIC_OP*` macro families, `arch_atomic_sub_if_positive()`. Dependencies/integration: relies on `kernel_uses_llsc`, `__SYNC(...)`, `SC_BEQZ`, and barrier helpers from `barrier.h`. Risks/study: ordering semantics vary between relaxed/mb wrappers; fallback path is correctness-first but much slower and IRQ-local.
