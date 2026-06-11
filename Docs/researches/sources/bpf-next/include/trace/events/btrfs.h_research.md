# Research: sources/bpf-next/include/trace/events/btrfs.h

Source group: `group-003855-3f4a2966cc90`
Grouped report: `Docs/researches/groups/group-003855-3f4a2966cc90_research.md`

## `sources/bpf-next/include/trace/events/btrfs.h`
- Purpose: very large Btrfs tracepoint definition header covering transactions, inode lifecycle, extent maps, file extents, ordered extents, writeback, sync, block groups, delayed refs, chunk allocation, COW, space reservation/flush, free-extent search, extent-state lifetime, workqueues, qgroups, prelim refs, extent I/O trees, space-info accounting, tree locks, RAID56 I/O, and extent-map shrinker activity.
- Important symbols/configuration: `show_*` formatter macros convert Btrfs enums/flags to stable strings; `FLUSH_ACTIONS`, `FI_TYPES`, `QGROUP_RSV_TYPES`, `IO_TREE_OWNER`, `FLUSH_STATES` are exported with `TRACE_DEFINE_ENUM()` before being remapped to printable tables; `TP_STRUCT__entry_btrfs`, `TP_fast_assign_btrfs`, and `TP_printk_btrfs` standardize an FSID prefix on most events.
- Dependencies: includes `linux/writeback.h`, `linux/tracepoint.h`, `trace/events/mmflags.h`; relies heavily on Btrfs internal helpers/macros (`btrfs_root_id`, `btrfs_ino`, `BTRFS_I`, `btrfs_file_extent_*`, `btrfs_header_*`, block-rsv counters, shrinker state).
- Integration role: this is tracing ABI surface for Btrfs. Reusable event classes (`btrfs__inode`, `btrfs__ordered_extent`, `btrfs__work`, `btrfs__block_group`, etc.) minimize duplication while keeping field layouts stable for perf/ftrace/BPF consumers.
- Risks: tracepoint fields expose many internal structure details; changes to enum values, flag names, or field widths are ABI-sensitive. Some events intentionally avoid dereferencing freed objects (`btrfs__work__done`). There are a few conditional/null-safe patterns (`TRACE_EVENT_CONDITION`, zeroed FSID, nullable roots/inodes) that matter when reading traces.
- Study notes: good entry points are the common wrappers/macros first, then event clusters by subsystem. The file also shows common kernel tracing patterns: enum export pass, event classes, dynamic strings, and “print only” symbolic decoding.
