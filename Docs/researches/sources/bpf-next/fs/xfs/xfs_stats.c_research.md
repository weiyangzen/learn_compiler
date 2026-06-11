# Research: sources/bpf-next/fs/xfs/xfs_stats.c

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_stats.c`
- Purpose: aggregates and exposes XFS runtime statistics from per-CPU `struct xfsstats` storage, and provides reset logic plus legacy `/proc` compatibility.
- Important symbols: `counter_val()` sums a 32-bit counter at an index across `for_each_possible_cpu`; `xfs_stats_format()` emits grouped text stats plus 64-bit “extra precision” counters (`xs_xstrat_bytes`, `xs_write_bytes`, `xs_read_bytes`, `xs_defer_relog`, `xs_gc_bytes`); `xfs_stats_clearall()` zeroes per-CPU stats but preserves stateful inode counters `xs_inodes_active` and `xs_inodes_meta`.
- Dependencies: relies on the layout contract from `xfs_stats.h` via `xfsstats_offset(...)`, Linux per-CPU APIs, `scnprintf`, `seq_file`, procfs helpers, and the global `xfsstats`.
- Integration role: backs sysfs stats output (`xfs_sysfs.c`), global/module-level counters initialized in `xfs_super.c`, and optional procfs nodes `fs/xfs/stat`, `fs/xfs/xqmstat`, `fs/xfs/xqm`.
- Risks: formatting depends on `struct __xfsstats` field order matching the `xstats[]` endpoint table; reordering fields without updating endpoints changes exported ABI/text layout. `PATH_MAX` is used as the formatting bound, so output shape is constrained by that fixed buffer contract.
- Study notes: the grouped loop uses a monotonic `j` cursor, so each section boundary is encoded only by offsets, not explicit field lists; quota proc output is maintained as legacy compatibility rather than the main reporting path.
