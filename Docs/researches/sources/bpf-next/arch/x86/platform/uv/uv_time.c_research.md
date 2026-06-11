# Research: sources/bpf-next/arch/x86/platform/uv/uv_time.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/uv/uv_time.c`
UV RTC clocksource plus optional clockevent implementation using hub RTC comparators and per-blade timer queues. Important symbols are `clocksource_uv`, `clock_event_device_uv`, `blade_info`, `uv_rtc_set_timer()/unset_timer()`, and the boot param `uvrtcevt`; dependencies are UV global/local MMR access and x86 platform IPI callback plumbing. Risk is concurrency-heavy timer reprogramming across blades and reliance on exact comparator/IPI semantics.
