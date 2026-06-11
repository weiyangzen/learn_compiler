# Research: sources/bpf-next/include/linux/fsnotify_backend.h

Source group: `group-003759-1234ac02f2b3`
Grouped report: `Docs/researches/groups/group-003759-1234ac02f2b3_research.md`

## `sources/bpf-next/include/linux/fsnotify_backend.h`
Purpose: core in-kernel fsnotify backend contract for inotify/dnotify/fanotify, defining event bitmasks, mark/group/event/container types, and the API boundary used by VFS-side producers and backend listeners. Key symbols/configuration: `FS_*` event/flag masks, `struct fsnotify_ops`, `fsnotify_group`, `fsnotify_mark`, `fsnotify_mark_connector`, `fsnotify_iter_info`, many `CONFIG_FSNOTIFY`/`CONFIG_INOTIFY_USER`/`CONFIG_FANOTIFY` splits, plus accessors like `fsnotify_data_inode()` and ignore-mask helpers. Dependencies/integration: tied to `inode`, `dentry`, `path`, `super_block`, mount namespace, memcg, SRCU/locking, and VFS hooks such as `fsnotify()`/`__fsnotify_parent()`. Risks/study notes: dense flag semantics (`FS_ERROR` overloaded as `FS_IN_IGNORED` internally), parent-vs-child reporting and ignore-mask behavior are easy to misread; study the lock/refcount rules around `mark_mutex`, connector lifetime, and the `CONFIG_FSNOTIFY` stub behavior.
