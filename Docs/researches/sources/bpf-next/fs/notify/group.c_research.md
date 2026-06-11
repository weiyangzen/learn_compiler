# Research: sources/bpf-next/fs/notify/group.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/group.c`
Handles fsnotify group allocation, refcounting, shutdown, event-queue stop, and final destruction. Key functions are `fsnotify_alloc_group()`, `fsnotify_destroy_group()`, `fsnotify_group_stop_queueing()`, `fsnotify_get_group()`, `fsnotify_put_group()`, and `fsnotify_fasync()`. Dependencies include mark teardown (`fsnotify_clear_marks_by_group()`), queue flushing, overflow-event freeing via backend ops, memcg ownership, and wait logic for marks pinned during userspace waits. Its integration role is to give inotify/fanotify a common lifetime container with notification queue, marks list, and backend-specific hooks. Risks center on teardown ordering: queue shutdown, mark destruction, pending userspace waits, and delayed mark reaping must all complete before final free.
