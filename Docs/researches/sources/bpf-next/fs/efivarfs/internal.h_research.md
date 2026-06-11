# Research: sources/bpf-next/fs/efivarfs/internal.h

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efivarfs/internal.h`
- Purpose: shared efivarfs types and cross-file declarations.
- Important symbols: `efivarfs_mount_opts`, `efivarfs_fs_info`, `struct efi_variable`, `struct efivar_entry`, `efivar_entry()` container helper, and prototypes for init/get/set/delete/validation helpers.
- Dependencies/integration: bridges VFS inodes with EFI variable identity by embedding `struct inode vfs_inode` in `struct efivar_entry`.
- Risks/study notes: `open_count` and `removed` are core lifetime fields used by `file.c`. This header also shows the boundary between filesystem code and lower EFIVAR namespace helpers.
