# Research: sources/bpf-next/fs/efivarfs/super.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efivarfs/super.c`
- Purpose: efivarfs mount, dcache behavior, variable population/resync, and fs-context parsing.
- Important symbols: `efivarfs_ops_notifier()`, `efivarfs_d_compare()/d_hash()`, `efivarfs_fill_super()`, `efivarfs_unfreeze_fs()`, `efivarfs_init_fs_context()`, `efivarfs_type`, and super ops `efivarfs_ops`.
- Dependencies/integration: depends heavily on firmware helpers (`efivar_init`, `efivar_supports_writes`, `efivar_query_variable_info`) and uses a notifier to reflect firmware read-only/read-write transitions into `SB_RDONLY`.
- Risks: directory naming semantics are unusual: variable-name part is case-sensitive, GUID suffix case-insensitive, so custom dentry hash/compare are required. `unfreeze_fs()` resyncs the entire tree and can remove stale entries or create missing ones.
- Study notes: mount options only expose `uid`/`gid`. `fill_super()` enumerates all current firmware variables into persistent dentries; freeze/thaw is used as a coarse rescan hook.
