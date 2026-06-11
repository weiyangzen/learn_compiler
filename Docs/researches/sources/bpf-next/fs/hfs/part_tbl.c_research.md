# Research: sources/bpf-next/fs/hfs/part_tbl.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/part_tbl.c`
- Purpose: parser for classic Macintosh partition maps.
- Important symbols: packed on-disk structs `new_pmap` and `old_pmap`; `hfs_part_find()` scans either map format for `"Apple_HFS"` or old `"TFS1"` entries and returns partition start/size.
- Dependencies/integration: used by `hfs_mdb_get()` when the initial probe is not already at an HFS MDB.
- Risks/study notes: it walks raw 512-byte blocks and trusts packed structure layouts and big-endian fields. Partition selection depends on `HFS_SB(sb)->part`, so incorrect option parsing or malformed maps can misdirect the mount.
