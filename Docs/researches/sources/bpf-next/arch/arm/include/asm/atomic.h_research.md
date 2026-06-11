# Research: sources/bpf-next/arch/arm/include/asm/atomic.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/atomic.h`
Purpose: ARM backend for `atomic_t`/`atomic64_t` operations. Key symbols are macro-generated `arch_atomic_*`/`arch_atomic64_*`, `arch_atomic_cmpxchg*_relaxed`, and special helpers like `arch_atomic_fetch_add_unless` and `arch_atomic64_dec_if_positive`; ARMv6+ uses `ldrex/strex` loops, pre-v6 falls back to IRQ-masked critical sections and rejects SMP, while `CONFIG_ARM_LPAE` and `CONFIG_GENERIC_ATOMIC64` change 64-bit handling. Depends on barriers, cmpxchg, irqflags, and prefetch; this is the low-level implementation consumed by generic Linux atomic APIs. Risks/study: many entry points are explicitly `_relaxed`, with ordering added only around selected helpers via `smp_mb()`, so callers rely on higher-layer memory-order wrappers.
