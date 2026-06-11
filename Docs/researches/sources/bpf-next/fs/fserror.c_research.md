# Research: sources/bpf-next/fs/fserror.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fserror.c`
- **Purpose:** Deferred filesystem error reporting infrastructure for superblocks, with fsnotify fanout and optional filesystem-specific callbacks.
- **Important symbols:** `fserror_mount` / `fserror_unmount` manage `s_pending_errors`; `fserror_report` packages an error event and schedules worker processing; `fserror_worker` calls `sb->s_op->report_error` and emits `FS_ERROR` fsnotify events; `fserror_alloc_event` uses a mempool-backed event allocator.
- **Dependencies/config:** Uses `mempool`, workqueues, `refcount_t`, `fsnotify`, inode refs (`igrab`/`iput`), and `fs_initcall` initialization of `fserror_events_pool`.
- **Integration role:** Lets filesystems report errors from atomic or locked contexts while guaranteeing userspace notification and callback execution later in process context. Unmount waits for queued events to drain.
- **Risks:** Lost-event path logs ratelimited errors when allocation or inode ref acquisition fails; correctness depends on `s_pending_errors` ordering with superblock shutdown and `SB_ACTIVE`.
- **Study notes:** The pending-error counter is intentionally biased by 1 from mount until unmount. That design is central to safe shutdown synchronization.
