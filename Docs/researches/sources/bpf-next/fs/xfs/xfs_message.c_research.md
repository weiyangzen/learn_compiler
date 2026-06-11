# Research: sources/bpf-next/fs/xfs/xfs_message.c

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_message.c`
Purpose: central XFS printk/assertion helpers.

Important symbols/configuration:
- `xfs_printk_level` formats mount-scoped messages and optionally dumps a stack on high-severity errors.
- `_xfs_alert_tag` can turn selected alerts into `BUG()` via `xfs_panic_mask`.
- `asswarn` / `assfail` back the XFS assertion macros.
- `xfs_buf_alert_ratelimited` uses per-buftarg rate limiting.
- `xfs_warn_experimental` emits one-time warnings keyed by mount opstate bits.

Dependencies/integration:
- Consumes `struct xfs_mount`, global error/panic tunables, and kernel printk / ratelimit APIs.
- Used by virtually all XFS subsystems via macros from `xfs_message.h`.

Risks:
- Escalation behavior depends on runtime globals, so identical code paths can warn or BUG depending on configuration.
- `xfs_warn_experimental` assumes enum/table alignment; enforced with `BUILD_BUG_ON`.

Study notes:
- This file is policy, not just formatting: panic conversion and stack trace emission live here.
- Experimental feature warnings are latched through mount opstate bits, not static globals.
