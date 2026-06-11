# Research: sources/bpf-next/fs/tracefs/event_inode.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/tracefs/event_inode.c`
- Purpose: eventfs layer for lazily materialized trace event directories/files under tracefs.
- Important symbols: `struct eventfs_inode` references are managed by `kref` plus SRCU; `eventfs_root_lookup()` creates dentries/inodes on demand from metadata arrays and child lists; `eventfs_iterate()` emits `getdents()` entries without precreating everything; `eventfs_create_dir()` / `eventfs_create_events_dir()` build metadata trees; `eventfs_remove_dir()` / `eventfs_remove_events_dir()` tear them down.
- Dependencies: tracefs inode wrappers, SRCU, dentry `d_fsdata`, fsnotify, security lockdown, mutex `eventfs_mutex`, `eventfs_entry` callbacks supplied by tracing code.
- Integration role: avoids permanently instantiating all tracing-event dentries/inodes; metadata exists independently and dentries are JIT-created and later discarded.
- Risks: heavy lifetime complexity. `ei->is_freed` gates use-after-free windows; callbacks run under internal locks and must not recurse into tracefs/eventfs. Directory link counts are intentionally fake (`1`) to avoid bookkeeping complexity.
- Study notes: follow the ownership model: dentries hold `eventfs_inode` refs in `d_fsdata`; directory inodes point at `ei` through `tracefs_inode.private`; freeing is two-phase via `list_del_rcu` then SRCU callback.
