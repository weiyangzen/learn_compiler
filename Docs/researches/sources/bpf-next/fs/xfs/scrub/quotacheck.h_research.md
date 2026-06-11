# Research: sources/bpf-next/fs/xfs/scrub/quotacheck.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/quotacheck.h`
- Purpose: defines the shadow dquot counter format and control object for live quotacheck.
- Important symbols: `struct xqcheck_dquot`, flags `XQCHECK_DQUOT_WRITTEN`, `COMPARE_SCANNED`, `REPAIR_SCANNED`, `struct xqcheck`, and `xqcheck_counters_for`.
- Dependencies/integration: shared between quotacheck scrub and repair; `struct xqcheck` packages per-type sparse arrays, a mutex, inode-scan context, quota hooks, and the transaction-shadow hash table.
- Risks/study notes: sparse arrays plus flags again prevent treating absent records as initialized observations. The per-type array lookup helper is used everywhere and assumes only user/group/project dqtypes.
