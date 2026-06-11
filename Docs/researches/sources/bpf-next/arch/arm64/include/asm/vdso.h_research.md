# Research: sources/bpf-next/arch/arm64/include/asm/vdso.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/vdso.h`
Purpose: vDSO image layout metadata for arm64 and compat vDSO blobs.

Important symbols/configuration: `__VDSO_PAGES`, `VDSO_SYMBOL(base, name)`, externs for `vdso_start/end` and `vdso32_start/end`.

Dependencies/integration: requires generated `vdso-offsets.h`; used by kernel code that maps or patches the vDSO.

Risks/study notes: `VDSO_SYMBOL` relies on generated symbol offsets; mismatch between built image and offsets would be fatal.
