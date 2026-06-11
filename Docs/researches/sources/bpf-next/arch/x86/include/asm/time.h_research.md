# Research: sources/bpf-next/arch/x86/include/asm/time.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/time.h`
- Small x86 time-init declaration header exposing `hpet_time_init()`, `pit_timer_init()`, and `global_clock_event`.
- Integration is timer source initialization during boot. Study note: actual policy/selection lives elsewhere.
