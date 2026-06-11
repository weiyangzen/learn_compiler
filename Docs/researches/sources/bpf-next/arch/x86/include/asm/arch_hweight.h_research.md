# Research: sources/bpf-next/arch/x86/include/asm/arch_hweight.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/arch_hweight.h`
- Purpose: architecture-optimized popcount helpers used by generic bit weight APIs.
- Important symbols: `__arch_hweight32/16/8/64`, `ALTERNATIVE(..., popcnt..., X86_FEATURE_POPCNT)`, `REG_IN`/`REG_OUT`.
- Dependencies/integration: depends on CPUID feature bits and alternative patching to choose software fallbacks `__sw_hweight32/64` vs `POPCNT`.
- Risks/study notes: 32-bit `__arch_hweight64()` composes two 32-bit calls; 64-bit uses `popcntq`; this is a classic example of runtime-patched hot code.
