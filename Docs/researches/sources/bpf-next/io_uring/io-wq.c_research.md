# Research: sources/bpf-next/io_uring/io-wq.c

Source group: `group-003893-b369c7810bfa`
Grouped report: `Docs/researches/groups/group-003893-b369c7810bfa_research.md`

## `sources/bpf-next/io_uring/io-wq.c`
- Purpose: io_uring’s internal worker-pool implementation for async offload, including bounded/unbounded worker accounting, hashed serialization, cancellation, CPU hotplug, and lifecycle management.
- Important symbols: `struct io_wq`, `struct io_worker`, per-account state `io_wq_acct`, worker main loop `io_wq_worker()`, enqueue/cancel APIs (`io_wq_enqueue`, `io_wq_cancel_cb`), worker creation/retry paths, hash-based work exclusion (`io_wq_hash_work`, `hash_tail`, waitqueue), and init hook `io_wq_init()`.
- Dependencies/integration: integrates with task_work, cpusets, CPU hotplug, per-task `io_uring_task`, linked work chains, cancellation from ring teardown, and worker-sleep/worker-running scheduler hooks.
- Risks/study notes: concurrency is intricate: several locks plus RCU protect worker lists and current work; hashed work items are serialized by bucket and may stall accounts until prior hash holders drain.
