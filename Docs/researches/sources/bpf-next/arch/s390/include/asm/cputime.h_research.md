# Research: sources/bpf-next/arch/s390/include/asm/cputime.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cputime.h`
Purpose/role: minimal cputime conversion hook for s390. `cputime_to_nsecs()` is defined as `tod_to_ns()`, and `account_idle_time_irq()` is declared.

Integration/study note: the TOD-clock representation is the architecture-specific cputime basis here.
