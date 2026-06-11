# Research: sources/bpf-next/fs/befs/befs_fs_types.h

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/befs/befs_fs_types.h`
- Purpose: packed on-disk BeFS schema and constants.
- Key symbols: filesystem magic/cleanliness constants, inode flags, `befs_super_block`, `befs_inode`, `befs_disk_data_stream`, `befs_disk_block_run`, `befs_disk_btree_super`, `befs_btree_nodehead`, `BEFS_NAME_LEN`, `BEFS_SYMLINK_LEN`, `BEFS_DBLINDIR_BRUN_LEN`.
- Dependencies/integration: consumed by endian conversion code, inode/super validation, datastream mapping, and B+tree traversal.
- Risks/study notes: all disk structs are `PACKED`; the split between `fs16/fs32/fs64` disk types and host-side structs is central to correctness, especially on mixed-endian images.
