# Research: sources/bpf-next/include/vdso/datapage.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/datapage.h`
Purpose: defines the vDSO VVAR data-page layout for time and RNG fast paths, plus assembler-side symbol plumbing. Important types are `vdso_timestamp`, `vdso_clock`, `vdso_time_data`, and exported hidden symbols; risk is very high layout sensitivity because user/kernel/arch code share this memory contract.
