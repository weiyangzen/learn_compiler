# Research: sources/bpf-next/drivers/misc/ntsync.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ntsync.c`
- Purpose: misc driver implementing NT-style semaphores, mutexes, and events as kernel-managed objects with wait-any and wait-all semantics, each object surfaced as an anonymous file descriptor.
- Important symbols: `struct ntsync_obj`, `struct ntsync_q`, `struct ntsync_device`; object ops for sem/mutex/event create/read/update; wait engines `ntsync_wait_any()` and `ntsync_wait_all()`; custom locking helpers `obj_lock()`, `ntsync_lock_obj()`, `dev_lock_obj()`.
- Dependencies: anon inodes, miscdevice, uapi `linux/ntsync.h`, hrtimer scheduling, spinlocks/mutexes, file descriptor helpers.
- Integration role: `/dev/ntsync` is a namespace device; ioctls create per-object fds or execute waits across object fds belonging to the same namespace device.
- Concurrency model: single-object ops use `obj->lock` unless the object is implicated in wait-all, in which case `dev->wait_all_lock` serializes multi-object state transitions; `all_hint` is an optimization to avoid taking the global lock on every wake.
- Risks: the wait logic is subtle and correctness depends on ordering between `all_waiters`, `any_waiters`, `dev_locked`, and atomic `q->signaled`; object type-specific wake paths modify state as part of waking; error returns like `-EOWNERDEAD` are overloaded as success-with-condition.
- Study notes: `setup_wait()` optionally appends an alert object after the normal wait set; wait-any preserves required “normal objects before alert object” ordering by queueing/checking alert last.
