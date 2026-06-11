# Research: sources/bpf-next/fs/netfs/fscache_proc.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/fscache_proc.c`
Purpose: creates/removes procfs entries for FS-Cache observability. Important symbols: `fscache_proc_init()` creates `/proc/fs/netfs/{caches,volumes,cookies}` and a symlink `/proc/fs/fscache -> netfs`; `fscache_proc_cleanup()` removes the subtree. Dependencies/integration: depends on seq ops defined in cache/volume/cookie code and on procfs helpers. Risk: init error cleanup is simple and assumes subtree removal is sufficient; good file to study proc surface shape.
