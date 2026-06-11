# Research: sources/bpf-next/fs/coda/coda_fs_i.h

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/coda_fs_i.h`
Purpose: Coda private inode/file structures and core flags.
Key symbols: `struct coda_inode_info` with fid, permission-cache fields, flags, mapcount, and `c_lock`; `struct coda_file_info` with container file, mmap count, and access-intent support; flags `C_VATTR`, `C_FLUSH`, `C_DYING`, `C_PURGE`.
Dependencies/integration: embedded `struct inode vfs_inode`; included by most Coda implementation files.
Risks/study notes: header comment states which fields are protected by `c_lock` and which are immutable; that lock contract is important for later directory/file code.
