# Research: sources/bpf-next/fs/notify/fsnotify.h

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/fsnotify.h`
Internal fsnotify header with connector/object helper accessors, exported lifecycle APIs for clearing marks, and declaration of the global mark SRCU plus group-comparison utilities. Important helpers are `fsnotify_conn_*()`, `fsnotify_object_sb()`, `fsnotify_sb_marks()`, and the inline object-specific clear-mark wrappers. It depends on `linux/fsnotify.h`, list/srcu types, and mount internals. Integration-wise, it is the glue header shared by core mark/group/notification code and by subsystem frontends such as fanotify and inotify. Study note: most complexity lives in the corresponding `.c` files; this header is useful mainly for understanding the object model and which cleanup operations are expected to exist.
