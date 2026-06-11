# Research: sources/bpf-next/fs/notify/inotify/inotify_user.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/inotify/inotify_user.c`
Implements inotify syscalls, fd operations, idr-backed watch descriptor management, sysctls, and subsystem initialization. Important symbols include `inotify_arg_to_mask()`, `inotify_arg_to_flags()`, `inotify_read()`, `copy_event_to_user()`, `inotify_add_to_idr()`, `inotify_remove_from_idr()`, `inotify_update_watch()`, `inotify_init*`, `inotify_add_watch`, and `inotify_rm_watch`. Dependencies include fsnotify groups/marks/events, VFS path lookup and permission hooks, `idr` for watch descriptor allocation, memcg charging for events, and per-user ucount enforcement. Integration role is the public API layer that maps inotify masks and flags to internal fsnotify marks and exposes queued events in the classic `struct inotify_event` ABI. High-risk areas are idr/refcount correctness, watch replacement vs `IN_MASK_ADD`/`IN_MASK_CREATE` semantics, and cleanup paths that must emit `IN_IGNORED` and drop watch counts exactly once.
