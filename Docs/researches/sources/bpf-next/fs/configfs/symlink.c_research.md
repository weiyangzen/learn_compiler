# Research: sources/bpf-next/fs/configfs/symlink.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/configfs/symlink.c`
Purpose: implements configfs’s special link semantics between config items. Important symbols: `configfs_symlink_mutex`, relative-path builders (`item_depth`, `item_path_length`, `fill_item_path`, `configfs_get_target_path`), `create_link()`, `get_target()`, `configfs_symlink()`, `configfs_unlink()`, and `configfs_symlink_inode_operations`. Dependencies include dcache/path lookup, target item ref acquisition, dirent link counts, and client callbacks `allow_link`/`drop_link`. Integration role: adds link objects that behave more like resolved object references than ordinary symlinks; study note is the explicit warning comment about ABI-driven ugly locking because target resolution must happen outside the parent directory lock.
