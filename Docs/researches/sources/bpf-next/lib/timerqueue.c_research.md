# Research: sources/bpf-next/lib/timerqueue.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/timerqueue.c`
Purpose: ordered timer-queue primitives built on cached rbtrees. It provides add/delete/iteration for expiration-ordered timer nodes plus a linked-node variant.

Important symbols/config: `timerqueue_add()`, `timerqueue_del()`, `timerqueue_iterate_next()`, and `timerqueue_linked_add()`. Ordering is defined only by `expires` via `__timerqueue_less()` and `__tq_linked_less()`.

Dependencies/integration: depends on `timerqueue.h`, `rbtree.h`, and external serialization; the header comment explicitly states no locking is performed here. `rb_add_cached()`/`rb_erase_cached()` make earliest-timer access efficient for higher-level timer subsystems.

Risks/study notes: duplicate expiration ordering is whatever the rb helpers provide; this file does not define stability beyond strict less-than. Callers must respect node state (`RB_EMPTY_NODE`) or they will hit `WARN_ON_ONCE()`.
