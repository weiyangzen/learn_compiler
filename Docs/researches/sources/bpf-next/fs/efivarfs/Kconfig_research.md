# Research: sources/bpf-next/fs/efivarfs/Kconfig

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efivarfs/Kconfig`
- Purpose: build-time switch for EFI variable filesystem support.
- Important symbols/configuration: `CONFIG_EFIVAR_FS` is a `tristate`, depends on `EFI`, defaults to module, and builds `efivarfs`.
- Dependencies/integration: enables the entire `fs/efivarfs` subtree.
- Risks/study notes: no runtime logic here; important point is that efivarfs is intended as the replacement for older sysfs-based EFI variable exposure and removes the old 1024-byte size limitation.
