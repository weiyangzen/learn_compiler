# Research: sources/bpf-next/fs/notify/fdinfo.h

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/notify/fdinfo.h`
Small interface header that exposes `inotify_show_fdinfo()` and `fanotify_show_fdinfo()` when `CONFIG_PROC_FS` is enabled and maps them to `NULL` otherwise. Its main role is build-time wiring of fdinfo callbacks into file-operations tables without scattered `#ifdef`s in callers. Dependencies are just procfs types and forward declarations for `seq_file` and `file`. Study note: this header is intentionally minimal, but its `NULL` macro fallback is ABI-relevant because file ops embed these symbols conditionally.
