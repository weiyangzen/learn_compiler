# Research: sources/bpf-next/fs/notify/notification.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/notification.c`
Implements the generic notification queue: event insertion with merge/overflow handling, queue removal/peek helpers, queue flush, and event destruction. Important functions are `fsnotify_get_cookie()`, `fsnotify_insert_event()`, `fsnotify_remove_first_event()`, `fsnotify_peek_first_event()`, `fsnotify_flush_notify()`, and `fsnotify_destroy_event()`. Dependencies are backend-provided `free_event()` implementations and group state such as `overflow_event`, `q_len`, `max_events`, and `shutdown`. Integration role is shared queue infrastructure used by both fanotify and inotify; fanotify layers its own hashed merge scheme on top, while inotify uses tail-event merge. Risks are mostly queue correctness under locking and the special treatment of overflow events, which are per-group objects that must never be freed like normal events.
