# Research: sources/bpf-next/arch/sh/kernel/idle.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/idle.c`
- Purpose: generic SH idle path; `default_idle()` sets BL, enables IRQs, executes `cpu_sleep()`, then disables IRQs again; `select_idle_routine()` installs it unless a platform override already populated `sh_idle`.
- Integration: `arch_cpu_idle()` simply calls the selected function, while hotplug/dead-CPU paths reuse `cpu_sleep()` loops. Risk/study: comment already notes the enable/sleep sequencing may be racy.
