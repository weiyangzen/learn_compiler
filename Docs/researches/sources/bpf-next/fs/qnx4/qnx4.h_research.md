# Research: sources/bpf-next/fs/qnx4/qnx4.h

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx4/qnx4.h`
- Purpose: shared internal definitions and helpers for the QNX4 driver.
- Important symbols: `struct qnx4_sb_info`, `struct qnx4_inode_info`, helper accessors `qnx4_sb()`, `qnx4_i()`, `qnx4_raw_inode()`, directory union `union qnx4_directory_entry`, and `get_entry_fname()`.
- Dependencies/config: includes `linux/qnx4_fs.h` for on-disk structure definitions.
- Integration role: encapsulates the gcc-union-field-size workaround and centralizes driver-private VFS state.
- Risks: `get_entry_fname()` depends on status bits to distinguish inode vs link entries; wrong status interpretation breaks both readdir and lookup.
- Study notes: the large comment around `de_name[48]` is important: it documents a compiler-driven layout workaround, not just a cosmetic union trick.
