# Research: sources/bpf-next/fs/xfs/xfs_globals.c

Source group: `group-003701-d62eed701664`
Grouped report: `Docs/researches/groups/group-003701-d62eed701664_research.md`

## `sources/bpf-next/fs/xfs/xfs_globals.c`
- Defines global/tunable XFS parameters (`xfs_params`) and non-sysctl global behavior knobs (`xfs_globals`).
- Important configuration includes timers (`syncd_timer`, `fstrm_timer`, `blockgc_timer`), inheritance defaults, `rotorstep`, error level/panic mask, and bulk-load slack defaults.
- Integration role is centralized runtime configuration consumed across the XFS codebase. Risk/study note: even with `CONFIG_SYSCTL=n`, these globals still exist and are used directly.
