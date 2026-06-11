# Research: sources/bpf-next/arch/x86/entry/vdso/vdso64/vclock_gettime.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vclock_gettime.c`
- Purpose and key symbols: 64-bit wrapper that includes `common/vclock_gettime.c`.
- Dependencies, integration, risks, study notes: exports the shared clock/time wrappers in the 64-bit image; ABI differences are selected by compile-time macros in the shared source.
