# Research: sources/bpf-next/fs/xfs/scrub/quota.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/quota.c`
- Purpose: scrubs a single quota file/type by validating quota-file extent structure and then inspecting every dquot for internal consistency.
- Important symbols: `xchk_quota_to_dqtype`, `xchk_setup_quota`, `xchk_quota_data_fork`, `xchk_quota_item_bmap`, `xchk_quota_item`, `xchk_quota`.
- Dependencies/integration: depends on quota enablement flags, `xchk_metadata_inode_forks`, direct dquot iteration (`xchk_dqiter`, `xchk_dquot_iter`), quota-file bmapi lookups, and resource/timer checks against filesystem-wide limits and counters.
- Risks/study notes: quota scrub distinguishes corruption from warning-level conditions; e.g. over-large hardlimits warn, softlimit > hardlimit corrupts. It explicitly unlocks the quota inode after fork checks because normal dquot iteration obeys quota subsystem locking, not scrub’s inode lock regime.
