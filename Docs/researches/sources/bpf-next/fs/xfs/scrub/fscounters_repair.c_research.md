# Research: sources/bpf-next/fs/xfs/scrub/fscounters_repair.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/fscounters_repair.c`
- Purpose: repairs filesystem summary counters by overwriting in-core counters with scrub-computed values while the filesystem is frozen.
- Important symbols: `xrep_fscounters` only exports one repair entry point; it updates `m_icount`, `m_ifree`, `XC_FREE_BLOCKS`, and realtime free counters with special handling for rtgroups / zoned filesystems.
- Dependencies/integration: consumes `struct xchk_fscounters` from scrub setup; relies on freeze having already been taken by setup logic.
- Risks/study notes: repair is intentionally strict about `fsc->frozen`; without freeze it treats the state as corruption. `sb_frextents` is directly updated only in the non-rtgroup case.
