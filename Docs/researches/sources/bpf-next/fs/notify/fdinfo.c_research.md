# Research: sources/bpf-next/fs/notify/fdinfo.c

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/fdinfo.c`
Provides `/proc/*/fdinfo` rendering for inotify and fanotify file descriptors, iterating a group’s marks and printing user-visible metadata. Important pieces are the generic `show_fdinfo()` walker, `show_mark_fhandle()` gated by `CONFIG_EXPORTFS`, and per-subsystem printers `inotify_fdinfo()` / `fanotify_fdinfo()` plus their exported wrappers. Dependencies are `fsnotify_group` / `fsnotify_mark` internals, connector type helpers from `fsnotify.h`, and optional exportfs fid encoding to expose a stable handle when possible. Integration-wise, this is diagnostics/introspection only, but it depends on mark masks/flags being kept consistent with user-facing semantics (`inotify_mark_user_mask()`, `fanotify_mark_user_flags()`). Risks are low but include lock ordering/overflow sensitivity while walking marks and the fact that fdinfo visibility varies by connector type and by whether fid export is supported.
