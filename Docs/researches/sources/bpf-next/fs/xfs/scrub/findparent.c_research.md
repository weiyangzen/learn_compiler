# Research: sources/bpf-next/fs/xfs/scrub/findparent.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/findparent.c`
- Purpose: implements live-safe parent discovery for XFS directory repair/scrub. It scans directories for child dirents pointing at `sc->ip`, with shortcuts for self-root cases and dcache hints.
- Important symbols: `struct xrep_findparent_info`, `xrep_findparent_dirent`, `xrep_findparent_walk_directory`, `__xrep_findparent_scan_start`, `xrep_findparent_scan`, `xrep_findparent_confirm`, `xrep_findparent_self_reference`, `xrep_findparent_from_dcache`. The `parent_tentative` flag tracks parent observations inferred from live dotdot changes instead of direct scan evidence.
- Dependencies/integration: tightly coupled to `xchk_iscan` live inode scanning, directory walking via `xchk_dir_walk`, dirent notifier hooks via `xfs_dir_hook_*`, inode health gates via `xfs_inode_has_sickness`, and scrub termination/error plumbing. It is used by repair paths that must release `sc->ip`’s ILOCK during global scans and then reconcile live changes.
- Risks/study notes: correctness depends on lock discipline and live-update coverage. Known failure/abort paths include sick directories, “zapped” directories, metadata-vs-regular tree mismatch, duplicate parent detection, and transient `-EBUSY`. Confirm logic intentionally special-cases root, metadir root, and unlinked dirs.
