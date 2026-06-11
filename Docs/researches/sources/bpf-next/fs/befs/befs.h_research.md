# Research: sources/bpf-next/fs/befs/befs.h

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/befs/befs.h`
- Purpose: core in-memory BeFS driver types, public helpers, and debug function declarations.
- Key symbols: `struct befs_mount_options`, `struct befs_sb_info`, `struct befs_inode_info`, `enum befs_err`, `BEFS_SB()`, `BEFS_I()`, `iaddr2blockno()`, `blockno2iaddr()`, `befs_iaddrs_per_block()`.
- Dependencies/integration: includes on-disk schema from `befs_fs_types.h` and conversion helpers via trailing `#include "endian.h"`; all driver C files use these accessors.
- Risks/study notes: `befs_inode_info` stores either a decoded datastream or inline symlink data; `struct befs_sb_info` combines decoded superblock fields with Linux mount/NLS state, so callers must distinguish on-disk facts from mount-policy overrides.
