# Research: sources/bpf-next/arch/mips/kernel/cevt-ds1287.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/cevt-ds1287.c`
- Purpose: DS1287 RTC-backed periodic clockevent driver.
- Important symbols: `ds1287_timer_state`, `ds1287_set_base_clock`, shutdown/periodic methods, `ds1287_interrupt`, `ds1287_clockevent_init`.
- Dependencies/integration: built around CMOS RTC register access and generic clockevent registration.
- Risks/study notes: oneshot is effectively unsupported (`set_next_event` returns `-EINVAL`); driver is periodic-only despite exposing generic clockevent structure.
