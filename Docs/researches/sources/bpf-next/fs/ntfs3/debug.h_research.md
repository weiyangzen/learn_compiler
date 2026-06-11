# Research: sources/bpf-next/fs/ntfs3/debug.h

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs3/debug.h`
- Purpose: debug/logging surface for `ntfs3`.
- Important symbols/config:
  - Pointer helpers `Add2Ptr` and `PtrOffset`.
  - Logging frontends `ntfs_printk()` / `ntfs_inode_printk()` when `CONFIG_PRINTK` is enabled.
  - Macros `ntfs_err`, `ntfs_warn`, `ntfs_info`, `ntfs_notice`, and inode-specific variants.
- Dependencies/integration:
  - Used throughout `ntfs3` for structured logging without embedding prefix logic in every file.
- Risks:
  - Minimal; mostly compile-time abstraction.
- Study notes:
  - `Add2Ptr`/`PtrOffset` are pervasive in on-disk-structure walking across `ntfs3`.
