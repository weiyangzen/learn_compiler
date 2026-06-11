# Research: sources/bpf-next/kernel/locking/lock_events.c

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/locking/lock_events.c`
- Purpose/integration: debugfs frontend for per-CPU lock event counters.
- Key symbols/deps: `lockevent_names[]` generated from `lock_events_list.h`; per-CPU storage `lockevents[lockevent_num]`; weak `lockevent_read()` for override; `.reset_counts` write handler; `init_lockevent_counts()` creates debugfs files under `lock_event_counts/`.
- Risks/study notes: reads sum counters lazily across CPUs, trading precision/perf for low hot-path overhead. Reset is intentionally slow. Paravirt-specific events are suppressed on bare metal by `skip_lockevent()`.
