# Research: sources/bpf-next/fs/gfs2/xattr.h

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/gfs2/xattr.h`
- Purpose: EA layout macros and small data structures shared by the xattr implementation and ACL code.
- Important symbols/config: on-disk navigation macros like `GFS2_EA_REC_LEN`, `GFS2_EA_SIZE`, `GFS2_EA2NAME`, `GFS2_EA2DATA`, `GFS2_EA2DATAPTRS`, `GFS2_EA2NEXT`, and structs `gfs2_ea_request` / `gfs2_ea_location`.
- Dependencies/integration/risk/study notes: these macros encode the EA binary format, so off-by-one/alignment mistakes here would affect all EA walking and mutation logic.
