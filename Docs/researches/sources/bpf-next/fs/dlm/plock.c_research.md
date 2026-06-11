# Research: sources/bpf-next/fs/dlm/plock.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/plock.c`
- Purpose: kernel/userspace bridge for POSIX file locks managed through DLM, using a misc device and paired request/reply lists.
- Important symbols: `struct plock_op`, `struct plock_async_data`, queues `send_list`/`recv_list`, device ops `dev_read()`/`dev_write()`/`dev_poll()`, exported functions `dlm_posix_lock/unlock/cancel/get()`.
- Dependencies: VFS lock helpers, `linux/dlm_plock.h` ABI structs, lockspace lookup APIs, tracepoints.
- Integration role: kernel lock requests are serialized into `struct dlm_plock_info` for a userspace daemon; replies complete waits or invoke async callbacks for NFS-style deferred grants.
- Risks: matching waiters is field-heavy and order-sensitive; interrupted blocking locks trigger a best-effort cancel protocol; async callback path warns about dangling locks if post-grant notification fails.
- Study notes: close-triggered unlocks (`DLM_PLOCK_FL_CLOSE`) are fire-and-forget and do not wait for userspace replies.
