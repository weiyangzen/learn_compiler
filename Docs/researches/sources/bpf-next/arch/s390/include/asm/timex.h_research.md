# Research: sources/bpf-next/arch/s390/include/asm/timex.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/timex.h`
Comprehensive TOD/PTFF timekeeping header with TOD unions, clock/timer instructions, PTFF query blocks, monotonic conversion helpers, and tick enable/disable helpers. Dependencies on lowcore/machine/preemption show it sits at the core of timekeeping, and the monotonic helpers explicitly rely on preemption exclusion because `tod_clock_base` can change under `stop_machine`.
