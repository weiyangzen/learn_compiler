# Research: sources/bpf-next/fs/erofs/super.c

Source group: `group-003564-fafe221e8bf8`
Grouped report: `Docs/researches/groups/group-003564-fafe221e8bf8_research.md`

## `sources/bpf-next/fs/erofs/super.c`
- **Purpose:** Core EROFS superblock and mount lifecycle code: mount option parsing, superblock validation/loading, device table discovery, inode cache management, exportfs hooks, and module init/exit.
- **Important symbols/config:** `erofs_read_superblock()`, `erofs_fc_fill_super()`, `erofs_fc_parse_param()`, `erofs_scan_devices()`, `erofs_sops`, `erofs_fs_type`; mount params include `user_xattr`, `acl`, `cache_strategy`, `dax`, `device`, `fsid`, `domain_id`, `directio`, `fsoffset`, `inode_share`. Many paths are gated by `CONFIG_EROFS_FS_ZIP`, `CONFIG_EROFS_FS_XATTR`, `CONFIG_EROFS_FS_ONDEMAND`, `CONFIG_EROFS_FS_BACKED_BY_FILE`, `CONFIG_FS_DAX`.
- **Dependencies:** Uses xattr setup from `xattr.h`, compression setup via `z_erofs_*`, fscache/file-backed/block-backed I/O helpers, sysfs registration, shrinker registration, exportfs, fs context parsing, DAX helpers, and IDR-managed extra device state.
- **Integration role:** This is the EROFS entrypoint tying together on-disk format checks, mount policy, backing device/file setup, internal inode acquisition (`packed_nid`, `metabox_nid`, root), sysfs naming/registration, and shutdown cleanup (`put_super`, `kill_sb`, module teardown).
- **Risks:** Heavy feature interaction surface: DAX vs `inode_share`, file-backed nesting limits, extra device table mismatch, 48-bit/metabox marked experimental, fscache deprecated, blocksize/fsoffset alignment constraints, and many partial cleanups on error paths that must stay balanced.
- **Study notes:** Follow mount flow in order: `erofs_init_fs_context()` -> param parse -> `get_tree_*` -> `erofs_fc_fill_super()` -> `erofs_read_superblock()` -> `z_erofs_init_super()`/xattr prefix init/sysfs. The inode cache/free paths and device-context ownership are central for lifetime reasoning.
