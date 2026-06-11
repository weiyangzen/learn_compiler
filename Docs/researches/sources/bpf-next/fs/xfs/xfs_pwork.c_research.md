# Research: sources/bpf-next/fs/xfs/xfs_pwork.c

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_pwork.c`
Purpose: lightweight abstraction for running obviously parallelizable XFS work on a dedicated workqueue.

Important symbols/configuration:
- `xfs_pwork_init` allocates an unbound/freezable/sysfs-visible workqueue and records the callback.
- `xfs_pwork_queue` wraps work item setup and atomic work counting.
- `xfs_pwork_work` invokes the caller callback, latches the first error into `pctl->error`, and wakes pollers when all work finishes.
- `xfs_pwork_poll` waits in 1-second intervals while touching the softlockup watchdog.
- `xfs_pwork_destroy` destroys the workqueue and returns the latched error.

Dependencies/integration:
- Uses standard kernel workqueues, atomics, waitqueues, and tracing.
- Parallelism can be overridden in debug builds via `xfs_globals.pwork_threads`.

Risks:
- Error propagation is “first error wins” and does not cancel queued work automatically; workers must poll `want_abort`.
- `destroy_workqueue` is the synchronization barrier; callers must queue all work before destruction.

Study notes:
- This is coordination scaffolding, not a full task scheduler.
- The polling helper exists specifically for contexts such as mount that may hold locks too long for a single blocking wait.
