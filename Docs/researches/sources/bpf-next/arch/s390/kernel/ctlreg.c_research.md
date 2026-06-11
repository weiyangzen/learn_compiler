# Research: sources/bpf-next/arch/s390/kernel/ctlreg.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/ctlreg.c`
- Provides synchronized system-wide control-register updates and initialization of the saved control-register area in absolute lowcore.
- Important functions are `system_ctlreg_init_save_area()`, `system_ctlreg_modify()`, and the per-CPU `ctlreg_callback()` run via `on_each_cpu()`; dependencies are lowcore accessors and ctlreg primitives. Integration role is keeping global software copies and live CR state aligned, especially across CPUs and early boot.
