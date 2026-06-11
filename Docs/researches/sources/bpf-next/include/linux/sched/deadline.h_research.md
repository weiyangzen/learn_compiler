# Research: sources/bpf-next/include/linux/sched/deadline.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/deadline.h`
Purpose: small API for SCHED_DEADLINE classification and root-domain bookkeeping. It wraps deadline-priority tests and a few deadline-entity helpers.
Key symbols: `dl_prio()`, `dl_task()`, `dl_time_before()`, `dl_add_task_root_domain()`, `dl_clear_root_domain*()`, `dl_bw_visited()`, `dl_server()`, `dl_task_of()`, `dl_is_implicit()`.
Integration / risks / study notes: `dl_task()` matches PI-boosted tasks too, so policy-vs-effective-priority distinction matters. `dl_task_of()` explicitly rejects server entities with `BUG_ON`, so callers must separate task-backed vs server deadline entities.
