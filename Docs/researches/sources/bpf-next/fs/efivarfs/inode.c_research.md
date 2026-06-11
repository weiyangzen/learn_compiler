# Research: sources/bpf-next/fs/efivarfs/inode.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efivarfs/inode.c`
- Purpose: inode creation, filename validation, create/unlink operations, and immutable-file attribute handling.
- Important symbols: `efivarfs_get_inode()`, `efivarfs_valid_name()`, `efivarfs_create()`, `efivarfs_unlink()`, `efivarfs_dir_inode_operations`, fileattr getters/setters, and `efivarfs_setattr()`.
- Dependencies/integration: encodes EFI variable names as `VariableName-GUID`. Creation parses the trailing GUID, blocks `LINUX_EFI_RANDOM_SEED_TABLE_GUID`, and sets immutability based on `efivar_variable_is_removable()`.
- Risks: name validation only checks GUID format and separator, not broader semantic validity of variable names. `setattr` intentionally omits `i_size` updates, so generic truncate-like metadata changes are constrained.
- Study notes: immutability is the main VFS policy lever here. Non-removable variables default to `S_IMMUTABLE`; removable status comes from the whitelist in `vars.c`.
