# Research: sources/bpf-next/fs/qnx4/namei.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx4/namei.c`
- Purpose: performs pathname lookup inside QNX4 directories.
- Important symbols: `qnx4_match()`, `qnx4_find_entry()`, and `qnx4_lookup()`.
- Dependencies/config: relies on `qnx4_block_map()`, fixed-size directory entries, and link-entry resolution through `struct qnx4_link_info`.
- Integration role: connects VFS lookup to on-disk directory scanning and inode-number derivation.
- Risks: scanning is linear; corrupted link entries can redirect inode lookup; code comments document a QNX quirk where new files may appear twice with one unusable placeholder entry.
- Study notes: lookup returns `d_splice_alias()` with an inode produced by `qnx4_iget()`, which is standard VFS alias handling for directories and hard links.
