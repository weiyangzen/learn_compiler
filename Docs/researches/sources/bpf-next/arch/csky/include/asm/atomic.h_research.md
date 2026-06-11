# Research: sources/bpf-next/arch/csky/include/asm/atomic.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/atomic.h`
- Purpose: SMP atomic primitives for csky, with LL/SC-based 32-bit ops and generic atomic64 fallback.
- Key symbols: `arch_atomic_*`, `arch_atomic_fetch_*_relaxed`, `arch_atomic_fetch_add_unless`, `arch_atomic_inc_unless_negative`, `arch_atomic_dec_if_positive`.
- Dependencies/integration: relies on `ldex.w/stex.w` and barrier macros from `asm/barrier.h`; falls back to asm-generic on !SMP.
- Risks: inline asm loops and fence placement must match LKMM expectations; the `ATOMIC_OP(and/or/xor)` macro formatting is quirky but deliberate.
- Study notes: good place to inspect the architecture’s memory-ordering vocabulary in practice.
