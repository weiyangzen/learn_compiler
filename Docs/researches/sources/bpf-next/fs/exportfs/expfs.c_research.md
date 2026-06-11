# Research: sources/bpf-next/fs/exportfs/expfs.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/exportfs/expfs.c`
- Generic VFS export layer: encodes file handles from dentries/inodes and decodes them back, including reconnecting disconnected dentries for export/NFS use.
- Important symbols: `exportfs_encode_inode_fh()`, `exportfs_encode_fh()`, `exportfs_decode_fh_raw()`, `exportfs_decode_fh()`, `get_name()`, `reconnect_path()`, `find_acceptable_alias()`. Fallback fileid encoding is `FILEID_INO64_GEN`.
- Dependencies/integration: relies on filesystem-provided `struct export_operations` (`encode_fh`, `fh_to_dentry`, `fh_to_parent`, `get_parent`, `get_name`) and VFS helpers like `iterate_dir`, `lookup_one_unlocked`, alias walks, and dentry connection flags.
- Risks/study notes: correctness is race-sensitive around rename/unlink and disconnected dentries; `acceptable()` callback strongly affects decode results; generic `get_name()` is potentially expensive because it scans parent directories; error normalization often collapses to `-ESTALE`, so callers lose detail.
