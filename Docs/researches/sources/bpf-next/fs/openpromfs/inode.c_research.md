# Research: sources/bpf-next/fs/openpromfs/inode.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/openpromfs/inode.c`
- Purpose: implements `openpromfs`, a read-mostly pseudo-filesystem exposing OpenPROM device tree nodes as directories and properties as files.
- Important symbols: `op_inode_info`, `openpromfs_lookup()`, `openpromfs_readdir()`, `property_show()`, `openprom_fill_super()`, `openpromfs_get_tree()`, `openprom_fs_type`.
- Dependencies: uses OF/OpenPROM structures (`device_node`, `property`, `of_find_node_by_path`, `kbasename`, `of_node_name_eq`) and generic seqfs/superblock helpers (`seq_open`, `simple_statfs`, `get_tree_single`, `kill_anon_super`).
- Integration role: maps firmware tree topology to VFS objects, with `unique_id` values becoming inode numbers and a custom inode cache (`op_inode_cachep`) holding either node or property payloads.
- Risks: global `op_mutex` serializes directory/property traversal; property formatting assumes stable property buffers and prints raw 32-bit words via casts; `"security-password"` handling exposes a writeable mode bit but no write op exists in this file.
- Study notes: `property_show()` decides between printable string concatenation and hex formatting; `openpromfs_lookup()` lazily initializes inode contents on `I_NEW`; root inode is wired to `/` from the firmware tree.
