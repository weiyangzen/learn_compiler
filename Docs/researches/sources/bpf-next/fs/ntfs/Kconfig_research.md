# Research: sources/bpf-next/fs/ntfs/Kconfig

Source group: `group-003629-3f8d6fd67f9c`
Grouped report: `Docs/researches/groups/group-003629-3f8d6fd67f9c_research.md`

## `sources/bpf-next/fs/ntfs/Kconfig`
Configuration for the legacy NTFS filesystem driver, plus optional debug logging and POSIX ACL support. Important symbols are `CONFIG_NTFS_FS`, `CONFIG_NTFS_DEBUG`, and `CONFIG_NTFS_FS_POSIX_ACL`; dependencies select `NLS`, `FS_IOMAP`, and optionally `FS_POSIX_ACL`. Integration role is build-time feature selection for the NTFS driver and its optional diagnostics/ACL behavior. Study note: the help text explicitly contrasts ACL support with Windows visibility and notes debug overhead.
