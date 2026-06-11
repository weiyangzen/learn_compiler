# Research: sources/bpf-next/fs/btrfs/props.h

Source group: `group-003539-f256e520b5e1`
Grouped report: `Docs/researches/groups/group-003539-f256e520b5e1_research.md`

## `sources/bpf-next/fs/btrfs/props.h`
- Purpose: public declarations for the property subsystem.
- Important symbols: initialization via `btrfs_props_init()`, property mutation/validation via `btrfs_set_prop()`, `btrfs_validate_prop()`, `btrfs_ignore_prop()`, inode-load path via `btrfs_load_inode_props()`, and inheritance via `btrfs_inode_inherit_props()`.
- Dependencies/config: forward declarations for inode/path/transaction types; includes `linux/types.h` and `linux/compiler_types.h` for `__init`.
- Integration role: used by inode/xattr/creation paths to keep property handling centralized.
- Risks/study notes: the API exposes validation and ignore checks separately, so callers must preserve the expected call ordering documented in `props.c`.
