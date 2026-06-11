# Research: sources/bpf-next/fs/xfs/scrub/quotacheck_repair.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/quotacheck_repair.c`
- Purpose: writes shadow quotacheck results back into live dquots and manages the superblock CHKD flags so mount-time quotacheck remains a recovery fallback if repair is interrupted.
- Important symbols: `xqcheck_commit_dquot`, `xqcheck_commit_dqtype`, `xqcheck_chkd_flags`, `xrep_quotacheck`.
- Dependencies/integration: allocates fresh transactions per dquot, joins/logs dquots, may create missing dquots with `xfs_qm_dqget(..., true, ...)`, and clears then restores `XFS_{U,G,P}QUOTA_CHKD` around the repair window.
- Risks/study notes: the deliberate clear-then-repair-then-set CHKD sequence is crash-safety logic, not just bookkeeping. Counter updates also adjust `reserved` fields alongside `count`, which matters because quota accounting stores both.
