# Research: sources/bpf-next/arch/arm/mm/fsr-3level.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/fsr-3level.c`
Purpose: LPAE/3-level fault-status decode table. Important symbols/config: single `fsr_info[]` array used for both data and instruction aborts via `#define ifsr_info fsr_info`, with entries for level 1/2/3 translation/access/permission faults and many implementation-defined or external-abort syndromes. Integration/risk/study notes: also textually included by `fault.c`; compared with `fsr-2level.c`, this shows the larger LPAE syndrome space and the simplification that prefetch aborts reuse the same decode table.
