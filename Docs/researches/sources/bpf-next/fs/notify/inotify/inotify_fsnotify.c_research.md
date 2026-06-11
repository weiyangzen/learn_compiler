# Research: sources/bpf-next/fs/notify/inotify/inotify_fsnotify.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/inotify/inotify_fsnotify.c`
Implements the fsnotify backend side for inotify: translating inode events into queued inotify events, merging adjacent duplicates, and freeing group/mark/event private objects. Key functions are `event_compare()`, `inotify_merge()`, `inotify_handle_inode_event()`, `inotify_free_group_priv()`, `inotify_free_event()`, `inotify_free_mark()`, and the exported `inotify_fsnotify_ops`. Dependencies include fsnotify queue insertion, memcg charging, the idr-backed watch descriptor stored in `struct inotify_inode_mark`, and one-shot mark destruction. Integration role is to adapt generic fsnotify callbacks to inotify’s simpler ABI (wd/mask/cookie/name). Main risks are duplicate-merge correctness, races with watch removal causing invalid `wd`, and ENOMEM handling that degrades into queue overflow notification.
