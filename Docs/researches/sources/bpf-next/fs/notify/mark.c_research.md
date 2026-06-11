# Research: sources/bpf-next/fs/notify/mark.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/mark.c`
Core fsnotify mark/connector implementation: attachment to objects, sorted per-object mark lists, refcounting, detach/free sequencing, SRCU-safe traversal support, connector cache init, and superblock watched-object accounting. Important symbols include `fsnotify_get_mark()`, `fsnotify_put_mark()`, `fsnotify_recalc_mask()`, `fsnotify_add_mark_locked()`, `fsnotify_find_mark()`, `fsnotify_clear_marks_by_group()`, `fsnotify_destroy_marks()`, `fsnotify_prepare_user_wait()`, `fsnotify_finish_user_wait()`, and `fsnotify_compare_groups()`. Dependencies are extensive: object-specific connector storage on inode/mount/sb/mntns, delayed work reapers, SRCU, superblock watcher counters, and group/mark lock ordering. Integration role is foundational for both fanotify and inotify because every event dispatch and teardown path relies on these connector lists and mask calculations. Risks are correspondingly high: this file is full of lifetime and locking invariants, especially around mark detachment, deferred connector freeing after SRCU grace periods, and inode reference pinning via `FSNOTIFY_CONN_FLAG_HAS_IREF`.
