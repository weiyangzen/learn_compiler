# Research: sources/bpf-next/arch/x86/entry/vdso/vdso64/vdsox32.lds.S

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vdsox32.lds.S`
- Purpose and key symbols: x32 vDSO linker/version script; includes the shared layout and exports only `__vdso_*` symbols without legacy or public alias names.
- Dependencies, integration, risks, study notes: its smaller export set matches x32 ABI expectations; symbol-version stability matters because x32 has separate consumers from native x86_64.
