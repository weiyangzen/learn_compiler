# Research: sources/bpf-next/arch/arm64/include/asm/vdso/compat_barrier.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vdso/compat_barrier.h`
Purpose: compat-vDSO-only barrier definitions for 32-bit code.

Important symbols/configuration: compile-time rejection under `__arch64__`, custom `dmb()` macro, and remapped `smp_mb/rmb/wmb` to AArch32 barrier instructions.

Dependencies/integration: used only by compat vDSO sources to avoid pulling normal kernel barrier definitions.

Risks/study notes: header intentionally undefines existing barrier macros; inclusion outside compat vDSO would be incorrect.
