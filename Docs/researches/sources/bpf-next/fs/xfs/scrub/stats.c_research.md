# Research: sources/bpf-next/fs/xfs/scrub/stats.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/stats.c`
- Purpose: collect per-scrub-type runtime/counter statistics and expose them through debugfs for both global and per-mount views.
- Important symbols: `struct xchk_scrub_stats` stores counters and timings; `name_map[]` maps scrub types to exported names; `xchk_stats_merge_one` translates scrub output flags plus `xchk_stats_run` into counters; `xchk_scrub_stats_read` formats a whole snapshot into text; `xchk_clear_scrub_stats_write` clears stats when written `1`.
- Dependencies: `stats.h`, scrub metadata flags, debugfs helpers, `xfs_debugfs_mkdir`, spinlocks, allocation helpers.
- Integration role: `scrub.c` feeds it after each completed operation; mount setup/teardown can allocate a per-mount stats object alongside the global one.
- Risks: formatting reads counters without per-record snapshot locking, so output is best-effort rather than globally consistent; the buffer-size estimate depends on `offsetof` layout assumptions inside `struct xchk_scrub_stats`.
- Study notes: “clean” means no bits in `XFS_SCRUB_OFLAG_UNCLEAN`; stats are skipped for `-ENOENT` operations in `scrub.c`, so absence of a type in stats does not mean “never requested” in every failure mode.
