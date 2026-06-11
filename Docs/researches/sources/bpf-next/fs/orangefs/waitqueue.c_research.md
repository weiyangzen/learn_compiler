# Research: sources/bpf-next/fs/orangefs/waitqueue.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/orangefs/waitqueue.c`
- Purpose: submits OrangeFS ops to the daemon-facing request queue, waits for matching downcalls, handles retries, purges, cancellation, and interrupted cleanup.
- Important symbols: `service_operation()`, `purge_waiting_ops()`, `orangefs_cancel_op_in_progress()`, `wait_for_matching_downcall()`, `orangefs_clean_up_interrupted_operation()`.
- Dependencies/integration: depends on global request queue/list locks, request mutex, in-progress hash table, op state bits, completion objects, daemon liveness checks, and `orangefs_normalize_to_errno()`.
- Risks/study notes: this is the core OrangeFS sync point and state machine; behavior differs for `ORANGEFS_OP_NO_MUTEX`, `PRIORITY`, `INTERRUPTIBLE`, and `WRITEBACK`; failures are converted into queue/list cleanup based on exact op state; retry-on-`-EAGAIN` is limited indirectly by purge-count handling, so purge semantics matter.
