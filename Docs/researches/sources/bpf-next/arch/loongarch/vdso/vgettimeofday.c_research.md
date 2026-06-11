# Research: sources/bpf-next/arch/loongarch/vdso/vgettimeofday.c

Source group: `group-000752-940ba435c1c4`
Grouped report: `Docs/researches/groups/group-000752-940ba435c1c4_research.md`

## `sources/bpf-next/arch/loongarch/vdso/vgettimeofday.c`
- Purpose: LoongArch vDSO wrappers for time-related syscalls.
- Important symbols/config: exports `__vdso_clock_gettime`, `__vdso_gettimeofday`, and `__vdso_clock_getres`, each forwarding directly to the corresponding `__cvdso_*` helper.
- Dependencies: `linux/types.h` and `vdso/gettime.h`, which supplies shared vDSO time interfaces and types.
- Integration role: architecture-facing ABI veneer so LoongArch gets standard vDSO time symbols without duplicating core logic.
- Risks/study notes: wrappers are intentionally trivial; ABI naming and the shared helper contracts are the only meaningful moving parts in this file.
