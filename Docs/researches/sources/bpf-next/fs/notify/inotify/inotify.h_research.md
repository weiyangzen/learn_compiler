# Research: sources/bpf-next/fs/notify/inotify/inotify.h

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/inotify/inotify.h`
Defines inotify’s private event and mark structures plus helpers translating internal fsnotify state to user-visible inotify semantics. Important symbols are `struct inotify_event_info`, `struct inotify_inode_mark`, `INOTIFY_E()`, `INOTIFY_USER_MASK`, `inotify_mark_user_mask()`, and ucount helpers for instances/watches. Dependencies are `fsnotify_backend.h`, public inotify constants, and slab allocation declarations. Integration role is analogous to `fanotify.h`: it defines the event payload and mark shape consumed by both `inotify_fsnotify.c` and `inotify_user.c`. Risk/study point: `inotify_mark_user_mask()` is where internal mark flags become public ABI bits like `IN_EXCL_UNLINK` and `IN_ONESHOT`.
