# Research: sources/bpf-next/arch/riscv/kernel/time.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/time.c`
Initializes the arch timebase and timer framework. It reads `timebase-frequency` from DT or `RHCT` from ACPI, sets `riscv_timebase`, derives `lpj_fine`, probes timers, enables hrtimer broadcast, and initializes paravirtual time.

Dependencies are firmware tables, clocksource/clockchip core, SBI timers indirectly, and `pv_time_init()`. Integration role is foundational timing setup for the arch. Risk is boot-fatal if firmware omits the required DT/ACPI timebase data.
