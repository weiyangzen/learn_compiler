# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_task_queue.h

Source group: `group-002922-5c0d868df841`
Grouped report: `Docs/researches/groups/group-002922-5c0d868df841_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_task_queue.h`
- Purpose: defines the task queue data structures and the public queue/tasklet API.
- Important symbols/configuration: `IPC_THREAD_QUEUE_SIZE` is fixed at 256; `struct ipc_task_queue_args` carries callback, opaque message, size, integer arg, synchronous completion pointer, and returned `response`; `struct ipc_task` wraps `tasklet_struct` plus the ring buffer.
- Dependencies/integration: used by IMEM-side code to schedule serialized tasklet work with `ipc_task_queue_send_task()`.
- Risks/study notes: the bitfield `u8 is_copy:1` encodes ownership; queue indices are plain `unsigned int` positions into a fixed circular array.
