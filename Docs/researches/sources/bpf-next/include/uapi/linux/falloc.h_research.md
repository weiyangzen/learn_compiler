# Research: sources/bpf-next/include/uapi/linux/falloc.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/falloc.h`
- Purpose: flag definitions for `fallocate(2)` modes.
- Important symbols: `FALLOC_FL_KEEP_SIZE`, `PUNCH_HOLE`, `COLLAPSE_RANGE`, `ZERO_RANGE`, `INSERT_RANGE`, `UNSHARE_RANGE`, `WRITE_ZEROES`, plus `ALLOCATE_RANGE` and reserved `NO_HIDE_STALE`.
- Dependencies/integration/risk: documentation is embedded in comments; semantics and legal flag combinations are part of the ABI contract. Risk is misunderstanding mutually exclusive modes, especially `UNSHARE_RANGE` and `WRITE_ZEROES`.
