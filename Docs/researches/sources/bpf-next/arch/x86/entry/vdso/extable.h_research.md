# Research: sources/bpf-next/arch/x86/entry/vdso/extable.h

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/extable.h`
- Purpose and key symbols: macro interface for emitting vDSO-specific exception-table entries; `_ASM_VDSO_EXTABLE_HANDLE`/`ASM_VDSO_EXTABLE_HANDLE` store offsets relative to `__ex_table`.
- Dependencies, integration, risks, study notes: consumed by vDSO assembly such as `vsgx.S`; unlike normal kernel extables, the offsets are relative to the whole table, so using ordinary extable macros here would be wrong.
