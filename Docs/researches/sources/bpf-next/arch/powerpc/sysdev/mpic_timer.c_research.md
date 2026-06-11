# Research: sources/bpf-next/arch/powerpc/sysdev/mpic_timer.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/mpic_timer.c`
- Purpose: MPIC global-timer allocator and runtime API for requesting, starting, stopping, querying, and freeing hardware timers, including cascaded timer pairs for long delays.
- Key symbols/config: `struct timer_group_priv`, `struct cascade_priv`, timer request/free APIs, `convert_time_to_ticks()`, `get_cascade_timer()`, DT probe via `"fsl,mpic-global-timer"`, and syscore resume reprogramming.
- Dependencies/integration/risks: depends on OF MMIO/IRQ parsing, `fsl_soc.h` clock helpers, request_irq, and list-managed global timer groups; only global timers support long cascaded intervals, frequency discovery is narrow, and there is no device removal/teardown logic in the visible code.
