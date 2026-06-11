# Research: sources/bpf-next/fs/notify/fsnotify.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/fsnotify.c`
Implements core event fanout and object cleanup for fsnotify: inode/mount/namespace/sb teardown hooks, parent-name event routing, group iteration across inode/sb/mount/mntns marks, and permission/open fast paths. Important symbols are `__fsnotify_parent()`, `fsnotify()`, `send_to_group()`, iterator helpers (`fsnotify_iter_select_report_types()`, `fsnotify_iter_next()`), `fsnotify_pre_content()`, `fsnotify_open_perm_and_set_mode()`, and `fsnotify_mnt()`. It depends on mark lists built by `mark.c`, connector/object masks, VFS dentry naming, SRCU-protected traversal, and backend callbacks in group ops; fanotify and inotify both consume this dispatch layer. Integration role is central: it merges multiple object scopes into per-group reporting order while respecting ignore masks, watcher priority, and parent/child reporting semantics. The risky areas are subtle mask transformations (`FS_EVENT_ON_CHILD`, dirent vs non-dir events), concurrent mark detachment during SRCU iteration, and the special-case permission/pre-content optimization via file mode bits; this file is the best place to study end-to-end event routing.
