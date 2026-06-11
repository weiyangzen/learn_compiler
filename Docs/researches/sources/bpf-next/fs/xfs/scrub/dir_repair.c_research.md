# Research: sources/bpf-next/fs/xfs/scrub/dir_repair.c

Source group: `group-003694-74f3843ffcff`
Grouped report: `Docs/researches/groups/group-003694-74f3843ffcff_research.md`

## `sources/bpf-next/fs/xfs/scrub/dir_repair.c`
- Purpose: rebuilds a corrupted directory by salvaging entries into a temporary directory, then atomically exchanging directory data forks; with parent pointers enabled, it prefers reconstructing from filesystem-wide parent-pointer scans.
- Main state: `struct xrep_dir` owns staged dirent storage (`xfarray` + `xfblob`), tempdir exchange state (`xrep_tempexch`), parent-scan/adoption state, counters, and reusable `xfs_da_args`.
- Salvage path: `xrep_dir_recover_sf`, `xrep_dir_recover_data`, and `xrep_dir_recover_dirblock` extract plausible entries from shortform or block/data directory contents; `xrep_dir_flush_stashed` periodically replays staged entries to the tempdir to cap memory use.
- Parent-pointer path: `xrep_dir_scan_dirtree` scans all files for parent pointers and child dirents relevant to the target directory, with `xrep_dir_live_update` capturing concurrent dirent changes for replay into the tempdir.
- Replay/exchange: `xrep_dir_replay_update` applies staged add/remove operations to the tempdir under real directory locking/transactions; `xrep_dir_swap` and `xrep_dir_rebuild_tree` finalize dotdot, normalize fork formats, exchange mappings, fix link counts, and reset the tempdir.
- Adoption/orphanage: if no parent is found, the rebuilt directory can be attached to the orphanage via `xrep_dir_move_to_orphanage`; parent selection and dotdot handling are carefully separated from content reconstruction.
- Dependencies: relies on tempfile/orphanage/findparent/adoption helpers, atomic mapping exchange support, dirent hooks, xattr listing, readdir, reap helpers, and many transaction/locking helpers from `common.c`.
- Risks: this code intentionally drops and reacquires locks/transactions many times, so correctness depends on live-update capture and revalidation; repair requires `rmapbt` and `exchange_range` support; corrupted/zapped directories or parent pointers can force cancellation or incomplete repair.
- Study notes: the code chooses one reconstruction source: raw dirent salvage when parent pointers are absent, or parent-pointer-driven reconstruction when they are available.
