# Research: sources/bpf-next/fs/xfs/scrub/quota_repair.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/quota_repair.c`
- Purpose: repairs quota-file mappings, on-disk dquot blocks, and in-core dquot logical inconsistencies, then triggers quotacheck when counters may still need recomputation.
- Important symbols: `xrep_quota_item_fill_bmap_hole`, `xrep_quota_item_bmap`, `xrep_quota_item`, `xrep_quota_block`, `xrep_quota_data_fork`, `xrep_quota_problems`, `xrep_quota`.
- Dependencies/integration: uses bmapi write/convert, deferred extent work, direct buffer repair of `struct xfs_dqblk`, dquot join/logging, and `xrep_force_quotacheck` when repaired counters were only capped to physical maxima rather than recomputed.
- Risks/study notes: there are two repair layers: structural block/fork repair and logical dquot-field repair. `xrep_quota_block` is intentionally verifier-oriented, rewriting entire dquot chunks if block contents are inconsistent enough to break regular dqiterate.
