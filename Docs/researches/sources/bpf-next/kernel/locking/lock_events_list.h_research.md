# Research: sources/bpf-next/kernel/locking/lock_events_list.h

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/locking/lock_events_list.h`
- Purpose/integration: central event list used to generate both enum values and readable names for lock event counters.
- Key symbols/deps: `LOCK_EVENT(name)` macro expansion pattern; event groups for PV qspinlock, qspinlock, rqspinlock, rwsem, rtlock, rtmutex, and lockdep.
- Risks/study notes: this is effectively a shared schema file. Any reorder/addition changes both enum numbering and exported debugfs naming, so it is ABI-like for tooling that scrapes these counters.
