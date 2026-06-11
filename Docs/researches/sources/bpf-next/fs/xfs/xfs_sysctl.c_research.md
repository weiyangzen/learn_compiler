# Research: sources/bpf-next/fs/xfs/xfs_sysctl.c

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_sysctl.c`
- Purpose: registers `/proc/sys/fs/xfs/*` tunables and handlers for runtime configuration of selected XFS globals and stats clearing.
- Important symbols: `xfs_table[]` defines sysctl entries; `xfs_sysctl_register()` / `xfs_sysctl_unregister()` manage registration; proc handlers `xfs_stats_clear_proc_handler()` and `xfs_panic_mask_proc_handler()` add side effects after generic int parsing.
- Dependencies: uses `xfs_params`, global stats (`xfsstats`), `xfs_stats_clearall()`, `xfs_panic_mask`, and Linux sysctl/proc helpers.
- Integration role: complements sysfs with older sysctl-based knobs, especially for error reporting, inheritance defaults, timers, and legacy stats reset.
- Risks:
  - `xfs_deprecated_dointvec_minmax()` exists but is unused in the visible table, suggesting incomplete deprecation wiring or dead code.
  - `xfs_stats_clear_proc_handler()` resets both live stats and `xfs_stats_clear` state; that side effect is easy to miss if only looking at `xfs_params`.
- Study notes: `CONFIG_PROC_FS` gates the custom handlers and the `stats_clear` entry, while `register_sysctl("fs/xfs", ...)` fixes the namespace path.
