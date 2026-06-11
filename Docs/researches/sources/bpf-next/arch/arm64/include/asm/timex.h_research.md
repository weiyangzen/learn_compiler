# Research: sources/bpf-next/arch/arm64/include/asm/timex.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/timex.h`
Purpose: arch cycle-counter selection. `get_cycles()` is bound to `arch_timer_read_counter()`, then generic timex support is included. Integration: scheduler/timekeeping delay code depends on this counter choice.
