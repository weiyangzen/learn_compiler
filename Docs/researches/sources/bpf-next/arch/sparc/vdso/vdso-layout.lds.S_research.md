# Research: sources/bpf-next/arch/sparc/vdso/vdso-layout.lds.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/vdso/vdso-layout.lds.S`
Purpose: common linker script fragment defining SPARC vDSO section layout and program headers. Important configuration: puts VVAR before the DSO, keeps a single RX `PT_LOAD`, explicitly preserves `.dynamic`, `.note`, and `.eh_frame*`, and discards debug/bug-table sections. Dependencies/integration: included by both 32-bit and 64-bit version scripts; uses `VDSO_VVAR_SYMS` and SPARC `VDSO` address definitions. Risks/study notes: layout is chosen to satisfy runtime mapping and userland tooling quirks; comments explain why a section table is still useful.
