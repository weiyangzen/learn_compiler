# Research: sources/bpf-next/fs/xfs/scrub/quota.h

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/quota.h`
- Purpose: declares quota scrub helpers and the dquot iterator cursor state.
- Important symbols: `xchk_quota_to_dqtype`, `struct xchk_dqiter`, `xchk_dqiter_init`, `xchk_dquot_iter`.
- Dependencies/integration: `xchk_dqiter` caches quota-file mapping state (`bmap`, `if_seq`, `quota_ip`) so scrub/repair code can iterate dquots efficiently across multiple files.
- Risks/study notes: the iterator’s stale-mapping detection via `if_seq` is important because quota-file mappings can change during repair paths.
