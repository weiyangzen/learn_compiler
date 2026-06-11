# Research: sources/bpf-next/fs/adfs/super.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/adfs/super.c`
Purpose: mount-time discovery, option parsing, superblock lifecycle, inode cache management, and filesystem registration for ADFS. Key symbols: `adfs_param_spec`, `adfs_parse_param()`, `adfs_probe()`, `adfs_validate_bblk()/adfs_validate_dr0()`, `adfs_fill_super()`, `adfs_context_ops`, `adfs_fs_type`.
Dependencies: fs_context/fs_parser APIs, block device mount helpers, ADFS map/inode code, and dir format backends from `dir_f.h`/`dir_fplus.h`. Integration role: constructs `adfs_sb_info`, discovers disc record/map, chooses directory format, creates root inode, and registers the FS.
Risks: reconfigure does a structure copy of `adfs_sb_info`, so any pointer-bearing fields need scrutiny; probe logic supports only specific disc-record layouts and falls back from boot block to sector 0. Study notes: mount options are limited to uid/gid/masks/filetype-suffix, superblock is `SB_NOATIME`, and root object metadata is synthesized partly from disc-record data.
