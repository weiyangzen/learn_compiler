# Research: sources/bpf-next/fs/overlayfs/dir.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/overlayfs/dir.c`
- Purpose: overlayfs directory mutation layer for create/mkdir/mknod/symlink/link/unlink/rmdir/rename/tmpfile, plus whiteout, opaque-dir, redirect, temp-entry, and cleanup handling.
- Important symbols: `ovl_cleanup()`, `ovl_whiteout()`, `ovl_create_real()`, `ovl_create_temp()`, `ovl_set_opaque()`, `ovl_instantiate()`, `ovl_create_over_whiteout()`, `ovl_remove_upper()`, `ovl_remove_and_whiteout()`, `ovl_set_redirect()`, `ovl_rename()`, `ovl_tmpfile()`, `ovl_dir_inode_operations`.
- Dependencies/integration: coordinates upper/workdir/index transitions, ACL/security hooks, credential overrides, rename helpers, and copy-up paths from `copy_up.c`.
- Risks/study notes: the file is dominated by race-sensitive rename/whiteout/opaque logic and restarts on `-ESTALE`/`-ECHILD`-style conditions; redirects are bounded by `redirect_max` and can deliberately force `-EXDEV`; many operations are split between overlay-visible state updates and real upper/workdir manipulations, so tracing lock/write ordering is important.
