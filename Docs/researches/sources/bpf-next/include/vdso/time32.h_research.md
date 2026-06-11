# Research: sources/bpf-next/include/vdso/time32.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/time32.h`
Purpose: legacy 32-bit time structs used by compat/vDSO entry points. Integration is with non-64-bit or dual-built vDSO code; risk is year-2038 style truncation inherent to `s32` seconds.
