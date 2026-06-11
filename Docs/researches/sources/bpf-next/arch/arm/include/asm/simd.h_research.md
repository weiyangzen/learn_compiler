# Research: sources/bpf-next/arch/arm/include/asm/simd.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/simd.h`
Purpose: lightweight safe-use wrapper for kernel-mode NEON/SIMD. Key symbols/config: `may_use_simd()`, `DEFINE_LOCK_GUARD_0(ksimd, ...)`, `scoped_ksimd()`. Dependencies/integration: builds on `neon.h`, IRQ/preempt context checks, and cleanup-based scoped guards. Risks/study notes: only says when SIMD may be entered; callers still need the right compilation-unit separation from `neon.h`.
