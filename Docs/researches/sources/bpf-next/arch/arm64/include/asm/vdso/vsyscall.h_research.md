# Research: sources/bpf-next/arch/arm64/include/asm/vdso/vsyscall.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vdso/vsyscall.h`
Purpose: arm64 vDSO clock update hook and inclusion point for generic vDSO syscall helpers.

Important symbols/configuration: `VDSO_PRECISION_MASK`, `__arch_update_vdso_clock()` sets `vdso_clock.mask`.

Dependencies/integration: must be included before `asm-generic/vdso/vsyscall.h` so generic code sees arm64 overrides.

Risks/study notes: the precision mask is arch-specific ABI/data-layout policy for time interpolation.
