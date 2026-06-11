# Research: sources/bpf-next/tools/counter/counter_watch_events.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/counter/counter_watch_events.c`
- Purpose: richer counter-event test utility with CLI parsing for arbitrary watch definitions.
- Important symbols: `counter_event_type_name[]`, `counter_component_type_name[]`, `counter_scope_name[]`, `counter_watch_subopts[]`, `print_watch()`, and two-pass getopt/getsubopt parsing in `main()`.
- Dependencies/integration: uses the same counter UAPI as the example but exposes more of it, including loop count, device selection, and dynamic watch arrays.
- Risks/study notes: parser maps suboption enum values onto kernel enum values by subtraction, so layout assumptions matter. `errno` checks after `strtoul/strtol` are not reset before calls, which is a small robustness issue to keep in mind when reviewing.
