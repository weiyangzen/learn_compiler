# Research: sources/bpf-next/arch/powerpc/include/asm/preempt.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/preempt.h`
Purpose: PowerPC arch wrapper around generic preemption helpers, specializing IRQ-exit preemption decision.

Important symbols/configuration: `need_irq_preemption()` uses a `static_key` under `CONFIG_PREEMPT_DYNAMIC`, otherwise folds to `IS_ENABLED(CONFIG_PREEMPTION)`.

Dependencies: `asm-generic/preempt.h`, jump labels when dynamic preemption is enabled.

Integration role: lets IRQ exit paths query a cheap, architecture-local predicate that can be patched dynamically.

Risks: semantic difference between compile-time and runtime preemption modes means callers should treat this as the sole source of truth instead of duplicating config checks.

Study notes: this header is intentionally minimal but performance-sensitive because it sits in hot entry/exit paths.
