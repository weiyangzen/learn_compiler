# Research: sources/bpf-next/fs/qnx6/qnx6.h

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx6/qnx6.h`
- Purpose: shared internal definitions, endian-conversion helpers, mount-option macros, and cross-file declarations for the QNX6 driver.
- Important symbols: `struct qnx6_sb_info`, `struct qnx6_inode_info`, accessors `QNX6_SB()` / `QNX6_I()`, endian helpers `fs{16,32,64}_to_cpu()` and `cpu_to_fs*()`, mount-option macros, `BYTESEX_LE/BE`.
- Dependencies/config: includes `linux/qnx6_fs.h`; optional debug declaration under `CONFIG_QNX6FS_DEBUG`.
- Integration role: central abstraction for byte-order awareness and private superblock/inode state.
- Risks: nearly every on-disk field access depends on these helpers, so `s_bytesex` must be initialized correctly before deeper parsing.
- Study notes: this header is the semantic backbone of the QNX6 code; it explains why the rest of the driver can look relatively byte-order-agnostic.
