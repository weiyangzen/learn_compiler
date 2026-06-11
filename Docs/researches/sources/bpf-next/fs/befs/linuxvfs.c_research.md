# Research: sources/bpf-next/fs/befs/linuxvfs.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/befs/linuxvfs.c`
- Purpose: main BeFS VFS driver: mount/reconfigure, inode cache, inode decode, lookup/readdir, NLS translation, export ops, and folio/block mapping.
- Key symbols: `befs_sops`, `befs_dir_operations`, `befs_aops`, `befs_export_operations`, `befs_get_block()`, `befs_lookup()`, `befs_readdir()`, `befs_iget()`, `befs_fill_super()`, `befs_parse_param()`, `befs_show_options()`, `befs_init_fs_context()`, `befs_fs_type`.
- Dependencies/integration: ties together every BeFS helper module; uses `get_tree_bdev()`, `fs_context` parsing, `load_nls*()`, `befs_btree_*`, `befs_check_inode()`, `befs_count_blocks()`, and superblock validation.
- Risks/study notes: read-only policy is enforced by forcing `SB_RDONLY`; encoding conversion failures surface directly in lookup/readdir; study `befs_iget()` for object layout decisions, especially regular-vs-symlink handling and how mount options override on-disk uid/gid.
