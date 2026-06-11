# Research: sources/bpf-next/include/vdso/jiffies.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/jiffies.h`
Purpose: derives `TICK_NSEC` from `HZ` for low-resolution vDSO time math. Very small integration surface; correctness depends on consistent `HZ`/time64 constants.
