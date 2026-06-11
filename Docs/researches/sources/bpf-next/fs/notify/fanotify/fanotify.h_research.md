# Research: sources/bpf-next/fs/notify/fanotify/fanotify.h

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/fanotify/fanotify.h`
Defines fanotify’s internal event/mark data model: file-handle packing (`struct fanotify_fh`, `struct fanotify_info`), common event base (`struct fanotify_event`), concrete event variants for fid/path/permission/error/mount, and helpers for decoding variable-length payloads. Important symbols include permission-event states (`FAN_EVENT_*`), event type enum, inline handle storage macros, and accessors like `fanotify_event_object_fh()`, `fanotify_event_info()`, `fanotify_is_perm_event()`, and `fanotify_mark_user_flags()`. It depends heavily on `fsnotify_backend.h`, VFS path/file-handle types, and compile-time layout checks (`BUILD_BUG_ON`, alignment assumptions) so the user ABI serialization code in `fanotify_user.c` can safely interpret these buffers. Main risks are layout/order sensitivity in `fanotify_info_set_*` and name-copy helpers, plus subtle zero-length/“bad fh” cases that deliberately still report for error events; study this file alongside the copy-to-user paths because these inline helpers define the ABI shape.
