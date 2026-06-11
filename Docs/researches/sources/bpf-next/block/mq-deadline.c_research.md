# Research: sources/bpf-next/block/mq-deadline.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/mq-deadline.c`
- Purpose: implements the blk-mq deadline scheduler, adapting classic deadline ideas to multiqueue requests with priority classes.
- Important symbols: `struct deadline_data`, `struct dd_per_prio`, `dd_dispatch_request()`, `dd_insert_requests()`, merge callbacks, `dd_limit_depth()`, sysfs tunables such as `read_expire`, `write_expire`, `writes_starved`, `fifo_batch`, `prio_aging_expire`.
- Scheduling model: maintains per-priority/per-direction RB trees and FIFO lists; dispatch prefers latency-bounded reads but ages lower-priority work to avoid starvation.
- Dependencies: blk-mq scheduler API, request merge helpers, ioprio class mapping (`ioprio_class_to_prio`), debugfs request walkers, queue-wide single-queue scheduling flag.
- Integration role: elevator `"mq-deadline"` / alias `"deadline"` for blk-mq devices, with queue-wide ordering state shared across hardware queues.
- Risks/study notes: `dispatch` list bypasses normal sort/fifo path; bookkeeping counters distinguish queued vs owned-by-driver; correctness depends on lock coverage around list/RB/hash updates; priority aging can dispatch lower-class work ahead of still-pending RT/BE flows.
