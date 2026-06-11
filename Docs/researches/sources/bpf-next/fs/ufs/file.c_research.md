# Research: sources/bpf-next/fs/ufs/file.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/ufs/file.c`
- **Purpose:** Minimal regular-file `file_operations` table for UFS.
- **Key symbols:** `ufs_file_operations` is mostly generic VFS helpers: `generic_file_read_iter`, `generic_file_write_iter`, `generic_file_mmap_prepare`, `simple_fsync`, splice helpers, and leasing.
- **Dependencies / integration:** Works with inode/address-space operations defined in `inode.c`.
- **Risks / study notes:** This file is intentionally thin; the real semantics live in mapping and block-allocation callbacks elsewhere.
