# Research: sources/bpf-next/arch/nios2/lib/delay.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/lib/delay.c`
Purpose: busy-wait delay implementation using `get_cycles()`. Important functions are `__delay()`, `__const_udelay()`, `__udelay()`, and `__ndelay()`, all exported; it depends on `loops_per_jiffy`, HZ, and `cpu_relax()`. Integration role: generic delay backend; risk: accuracy depends on `get_cycles()` availability and timer calibration.
