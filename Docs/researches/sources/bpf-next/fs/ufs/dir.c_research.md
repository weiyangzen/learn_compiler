# Research: sources/bpf-next/fs/ufs/dir.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/ufs/dir.c`
- **Purpose:** UFS directory entry lookup, iteration, insertion, deletion, empty-directory checks, and directory file operations.
- **Key symbols:** `ufs_find_entry()` scans folios for a matching `ufs_dir_entry`; `ufs_add_link()` creates or splits directory records; `ufs_delete_entry()` merges the removed record into the previous slot; `ufs_make_empty()` writes `.` and `..`; `ufs_readdir()` uses `dir_emit()` with iversion-based revalidation; `ufs_check_folio()` validates on-disk directory structure.
- **Dependencies / integration:** Uses `ufs_prepare_chunk()` and block-mapped pagecache from `inode.c`, UFS superblock geometry, and file-private iversion cookies for seekdir/readdir stability.
- **Risks / study notes:** Structural validation is thorough and reports exact corruption modes. Directory operations are chunk-size aware (`s_dirblksize`), and record-splitting/merging rules are central to write-side correctness.
