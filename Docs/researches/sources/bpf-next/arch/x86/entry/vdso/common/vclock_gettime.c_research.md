# Research: sources/bpf-next/arch/x86/entry/vdso/common/vclock_gettime.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/common/vclock_gettime.c`
- Purpose and key symbols: thin exported vDSO wrappers around generic `lib/vdso/gettimeofday.c`; defines `__vdso_gettimeofday`, `__vdso_time`, and architecture/ABI-dependent `__vdso_clock_gettime*`/`__vdso_clock_getres*` plus weak public aliases.
- Dependencies, integration, risks, study notes: behavior is mostly inherited from the included generic vDSO implementation; the visible x86-specific role is selecting 64-bit vs old-32-bit time structures, which is the main ABI risk.
