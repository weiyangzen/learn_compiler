# Research: sources/bpf-next/fs/adfs/file.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/adfs/file.c`
Purpose: wires ADFS regular files into VFS with mostly generic helpers. `adfs_file_operations` uses generic llseek/read/write/mmap/splice paths and `simple_fsync`; `adfs_file_inode_operations` exposes only `adfs_setattr`.
Dependencies: kernel generic file helpers plus `adfs_setattr` from ADFS inode code. Integration role: this is the thin VFS surface for regular-file inodes created in `adfs_iget()`.
Risks/study notes: no ADFS-specific read/write logic here, so correctness depends on `i_mapping->a_ops` and inode attribute handling elsewhere; fsync is minimal and may not imply rich metadata handling beyond generic/simple semantics.
