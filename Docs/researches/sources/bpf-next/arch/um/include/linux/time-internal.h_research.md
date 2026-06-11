# Research: sources/bpf-next/arch/um/include/linux/time-internal.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/linux/time-internal.h`
- Purpose: UML internal timer/time-travel interface.
- Important symbols: `struct time_travel_event`, `time_travel_*()` helpers, `tt_extra_sched_jiffies`, `time_travel_ndelay()`, `um_setup_timer()`.
- Dependencies/integration: consumed heavily by IRQ, delay, and virtio/vhost-user code.
- Risks/study notes: with `CONFIG_UML_TIME_TRAVEL_SUPPORT` off, many APIs intentionally become linker traps or inert stubs.
