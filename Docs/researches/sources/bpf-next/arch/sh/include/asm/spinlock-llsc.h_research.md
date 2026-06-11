# Research: sources/bpf-next/arch/sh/include/asm/spinlock-llsc.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/spinlock-llsc.h`
- Purpose/key symbols: SH4A LL/SC-based SMP spinlock/rwlock implementation using `movli.l`/`movco.l`, `synco`, and `mmiowb()` on unlock.
- Dependencies/integration/risks: Selected for SH4A; integrates with MMIO write-barrier rules. Risk is retry-loop correctness and lock-value protocol (`1` unlocked, `0` locked, bias for rwlocks).
