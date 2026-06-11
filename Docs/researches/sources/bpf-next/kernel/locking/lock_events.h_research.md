# Research: sources/bpf-next/kernel/locking/lock_events.h

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/locking/lock_events.h`
- Purpose/integration: enum and inline API for lock event accounting.
- Key symbols/deps: `enum lock_events` built from `lock_events_list.h`; config-gated per-CPU declaration and low-overhead `raw_cpu_*` increment/add helpers; no-op macros when `CONFIG_LOCK_EVENT_COUNTS=n`.
- Risks/study notes: counters are intentionally lossy under races; callers should treat them as statistics, not exact accounting.
