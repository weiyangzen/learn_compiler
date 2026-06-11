# Research: sources/bpf-next/arch/x86/entry/vdso/vdso32/vclock_gettime.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/vclock_gettime.c`
- Purpose and key symbols: 32-bit wrapper that includes `common/vclock_gettime.c`.
- Dependencies, integration, risks, study notes: actual logic lives in the shared file; ABI behavior here is determined by `BUILD_VDSO32`/`BUILD_VDSO32_64` compile-time selection.
