# Research: sources/bpf-next/fs/gfs2/acl.h

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/acl.h`
- Purpose: exports ACL-related interfaces and the max-entry calculation macro.
- Important symbols/config: `GFS2_ACL_MAX_ENTRIES(sdp)`, `gfs2_get_acl`, `__gfs2_set_acl`, `gfs2_set_acl`.
- Dependencies/integration: `GFS2_ACL_MAX_ENTRIES` scales with superblock blocksize shift, so ACL capacity is filesystem-format dependent.
- Risks: consumers must pass a valid `gfs2_sbd`-backed inode context for the macro to make sense.
- Study notes: this header is thin; policy lives in `acl.c`.
