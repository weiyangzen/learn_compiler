# Research: sources/bpf-next/fs/xfs/scrub/symlink_repair.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/symlink_repair.c`
- Purpose: salvage whatever target bytes are still trustworthy, rebuild a replacement symlink in a hidden temp inode, then swap it into place.
- Important symbols: `xrep_setup_symlink` creates the temp symlink and reserves worst-case blocks; `xrep_symlink_salvage_remote` manually reads remote blocks and accepts partially damaged data if header checks still pass; `xrep_symlink_salvage_inline` copies local-form data unless prior inode repair already zapped it; `xrep_symlink_rebuild` writes the new target to the temp inode, commits, re-locks, and swaps; `xrep_symlink_swap` uses a local/local fast path or full tempexch path; `xrep_symlink_reset_fork` reaps old remote blocks from the temp inode and restores its dummy target.
- Dependencies: tempfile helpers, tempexch helpers, bmap/exchrange/defer APIs, symlink remote-format helpers, scrub health and trace helpers.
- Integration role: repair handler for `XFS_SCRUB_TYPE_SYMLINK`.
- Risks: salvage intentionally accepts some verifier failures if magic/header still look usable; the repair drops the target inode’s `ILOCK` while constructing temp contents, so concurrent `readlink()` can still see old corrupt data until the final swap; repair is unavailable without both `rmapbt` and `exchange_range`.
- Study notes: `DUMMY_TARGET` is deliberately longer than `NAME_MAX`, so unrecoverable symlinks become visibly broken instead of accidentally resolving to a real path.
