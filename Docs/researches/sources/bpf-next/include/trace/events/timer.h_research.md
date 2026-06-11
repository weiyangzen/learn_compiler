# Research: sources/bpf-next/include/trace/events/timer.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/events/timer.h`
- Purpose: defines the main kernel timer and hrtimer observability surface, plus itimer and tick-stop diagnostics.
- Important symbols/config: `timer_class`/`hrtimer_class` reduce duplication; helper printers `decode_timer_flags`, `decode_clockid`, `decode_hrtimer_mode`, and `show_tick_dep_name` make enum/flag ABI visible; `CONFIG_NO_HZ_COMMON` enables tick dependency events.
- Dependencies/integration: depends on `struct timer_list`, `struct hrtimer`, `itimerspec64`, PID helpers, and NO_HZ internals; these events are central for latency analysis and timer lifecycle tracing.
- Risks/study notes: comments explicitly warn not to dereference timer pointers in `timer_expire_exit`; several prints expose raw function pointers `%ps`, so symbolized traces depend on kallsyms/debug info.
