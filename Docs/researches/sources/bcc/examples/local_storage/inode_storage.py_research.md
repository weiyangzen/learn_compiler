# Research: sources/bcc/examples/local_storage/inode_storage.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/local_storage/inode_storage.py`
- Purpose: demonstrates BPF local inode storage from an LSM hook.
- Key symbols/config: `BPF_INODE_STORAGE(inode_storage_map, int)` map; `LSM_PROBE(inode_rename, ...)` uses `inode_storage_get(..., BPF_LOCAL_STORAGE_GET_F_CREATE)` on `old_dentry->d_inode` and prints stored value.
- Integration/risk/study notes: depends on LSM BPF support and inode local storage helpers; sample never initializes a nonzero value, so printed data is only meaningful if storage was set elsewhere.
