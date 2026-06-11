# Research: sources/bpf-next/fs/notify/dnotify/dnotify.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/notify/dnotify/dnotify.c`
Implements dnotify on top of fsnotify. Important symbols are global enable knob `dir_notify_enable`, caches `dnotify_struct_cache`/`dnotify_mark_cache`, singleton `dnotify_group`, the private `struct dnotify_mark`, and core routines `dnotify_recalc_inode_mask()`, `dnotify_handle_event()`, `dnotify_flush()`, `convert_arg()`, `attach_dn()`, and `fcntl_dirnotify()`. Integration role is a compatibility shim: it maps `DN_*` fcntl watches to fsnotify inode marks, uses `send_sigio()` on matching events, and tears down state on `close()`. Risks/study notes: concurrency is the main complexity here, especially the `fcntl`/`close` race handled under `fsnotify_group_lock()` and mark locks; one-shot registrations are deleted during event dispatch; security hooks (`security_path_notify`) and sysctl gating are in the hot path of watch creation.
