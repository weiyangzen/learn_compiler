# Research: sources/bpf-next/fs/coda/cnode.c

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/cnode.c`
Purpose: Coda inode instantiation/lookup and fid-to-inode mapping.
Key symbols: `coda_fill_inode`, `coda_iget`, `coda_cnode_make`, `coda_replace_fid`, `coda_fid_to_inode`, `coda_cnode_makectl`, and `coda_ftoc`. `iget5_locked` uses Coda fid equality/hash rather than plain inode number.
Dependencies/integration: depends on Venus `getattr`, inode/file op tables from other Coda files, and `coda_inode_info.c_fid`.
Risks/study notes: inode type changes force inode hash removal and retry; `coda_replace_fid` comments acknowledge missing locking around fid replacement. `.CONTROL` is a synthetic inode created without consulting Venus.
