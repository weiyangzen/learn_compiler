# Research: sources/bpf-next/fs/xfs/xfs_message.h

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_message.h`
Purpose: public logging/assertion macro layer for XFS.

Important symbols/configuration:
- Severity wrappers: `xfs_emerg` through `xfs_debug`.
- `xfs_alert_tag` exposes tagged alert escalation.
- `xfs_printk_ratelimited` and `xfs_printk_once` build the rate-limited / once-only families.
- Declares assertion helpers, `xfs_hex_dump`, buffer alert helper, and experimental feature enum.

Dependencies/integration:
- Pulls in `linux/once_lite.h`; relies on kernel printk indexing via `printk_index_subsys_emit`.
- Included widely through `xfs_platform.h`.

Risks:
- Debug logging compiles away outside `DEBUG`.
- Macros hide side effects and control-flow; callers need to know whether evaluation is conditional or one-shot.

Study notes:
- The header establishes the canonical logging API; most code never calls `printk` directly.
- The experimental feature enum is tightly coupled to the warning table in `xfs_message.c`.
