# Research: sources/bpf-next/fs/netfs/internal.h

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/internal.h`
Purpose: the main private header for the `fs/netfs` support library, collecting includes, externs, inline helpers, proc/stat/debug infrastructure, and FS-Cache bridge declarations. Important symbols/configuration: debug macros `_enter/_leave/_debug`, assert macros, proc/stat helpers, `netfs_is_cache_enabled()`, request/subrequest tracing helpers, and declarations for nearly all netfs/fscache internal cross-file APIs. Dependencies/integration: central compile-time switchboard for `CONFIG_PROC_FS`, `CONFIG_NETFS_STATS`, and `CONFIG_FSCACHE`; it also defines cache state accessors with acquire/release ordering. Study note: this is the best index file for navigating subsystem responsibilities and config-gated behavior.
