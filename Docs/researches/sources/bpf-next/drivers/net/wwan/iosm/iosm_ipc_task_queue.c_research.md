# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_task_queue.c

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_task_queue.c`
- Purpose: implements a tasklet-backed serialized task queue used to defer work from interrupt or callback context into tasklet context, with optional synchronous completion.
- Important symbols: `ipc_task_queue_handler()` drains the ring and invokes queued callbacks; `ipc_task_queue_add_task()` enqueues work under `q_lock`, uses `smp_wmb()`, and optionally waits on a stack `completion`; `ipc_task_queue_send_task()` optionally duplicates the message payload for async safety.
- Dependencies/integration: depends on `struct iosm_imem`, `struct ipc_task`, Linux tasklets, completions, and spinlocks. `ipc_task_init()` allocates/initializes the tasklet and lock; `ipc_task_deinit()` kills the tasklet and force-completes/frees queued items.
- Risks/study notes: queue overflow is handled by logging and failure; synchronous callers read the callback return value from the queue slot after completion; message ownership is subtle because `size > 0` causes `kmemdup()` and deferred free only when `is_copy` is set.
