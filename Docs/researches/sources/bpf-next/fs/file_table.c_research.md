# Research: sources/bpf-next/fs/file_table.c

Source group: `group-003584-7ac698091ee9`
Grouped report: `Docs/researches/groups/group-003584-7ac698091ee9_research.md`

## `sources/bpf-next/fs/file_table.c`
- Purpose: manages global `struct file` object allocation, accounting, cache setup, final release, and deferred `fput()` execution.
- Important symbols: `alloc_empty_file()`, `alloc_empty_file_noaccount()`, `alloc_empty_backing_file()`, `file_init_path()`, `alloc_file_pseudo*()`, `__fput()`, `fput()`, `fput_close()`, `flush_delayed_fput()`, `files_init()`, `files_maxfiles_init()`.
- Dependencies/integration: ties into security hooks, per-cpu global open-file accounting (`nr_files`), SLAB caches with `SLAB_TYPESAFE_BY_RCU`, fsnotify, eventpoll, cdev lifetime, credentials, task_work, and delayed work fallback.
- Risks: final cleanup ordering is strict; backing files carry extra user-path/security payload and must go through `backing_file_free()`; delayed `fput` is context-sensitive and kernel threads may need synchronous variants to avoid deadlocks/leaks.
- Study notes: `init_file()` intentionally initializes `f_ref` last because RCU lookups may see recycled objects; pseudo/backing/noaccount variants are for kernel-internal files that should not affect user-visible file-count limits.
