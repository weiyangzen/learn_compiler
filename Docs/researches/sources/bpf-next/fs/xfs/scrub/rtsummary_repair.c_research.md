# Research: sources/bpf-next/fs/xfs/scrub/rtsummary_repair.c

Source group: `group-003698-f1dec44936f8`
Grouped report: `Docs/researches/groups/group-003698-f1dec44936f8_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtsummary_repair.c`
- Purpose: rebuild the realtime summary file into a hidden tempfile, then atomically swap it into place.
- Important symbols: `xrep_setup_rtsummary` creates the tempfile and reserves blocks using `m_rsumblocks + 2 * xfs_bmbt_calc_size(...)`; `xrep_rtsummary_prep_buf` copies summary words into each output buffer and installs rtgroup-aware headers/buffer ops; `xrep_rtsummary` drives prealloc, copy-in, exchange, cache reset, and old-block reap.
- Dependencies: tempfile helpers (`xrep_tempfile_*`), exchange helpers (`xrep_tempexch_*`), extent reap (`xrep_reap_ifork`), realtime summary helpers (`xfsum_copyout`, `xfs_rsumblock_infoptr`), rtgroup feature checks.
- Integration role: this is the `repair` implementation for `XFS_SCRUB_TYPE_RTSUM` selected from `scrub.c`.
- Risks: repair is hard-gated on `rmapbt` and `exchange_range`; reservation is only an estimate because the replacement extent layout is unknown up front; temp inode locking is polled with `delay(1)` while the live rtsummary inode stays locked; the function silently exits if scrub’s bitmap-block count disagrees with the mounted superblock.
- Study notes: after swap it clears the in-core summary cache and overwrites `mp->m_rsumlevels` / `mp->m_rsumblocks`, so this file updates both on-disk and runtime summary state.
