# Research: sources/bpf-next/include/linux/timerqueue.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timerqueue.h`
- Purpose: timerqueue API built on rbtrees, including cached and linked-node variants.
- Important symbols: add/del/iterate declarations; inlines `timerqueue_getnext()`, `timerqueue_init()`, `timerqueue_node_queued()`, head initializers; linked variants `timerqueue_linked_*`.
- Dependencies: rbtree core and `timerqueue_types.h`.
- Integration role: used by subsystems needing sorted timer/deadline queues without the full timer wheel.
- Risks/study notes: queue membership is encoded via RB node emptiness, so callers must initialize nodes correctly; linked-node helpers depend on specialized linked-rbtree behavior.
