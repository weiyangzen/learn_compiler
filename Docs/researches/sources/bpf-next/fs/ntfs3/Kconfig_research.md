# Research: sources/bpf-next/fs/ntfs3/Kconfig

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs3/Kconfig`
- Purpose: Kconfig surface for the newer `ntfs3` driver.
- Important symbols/config:
  - `NTFS3_FS`: enables the driver, depends on `!NTFS_FS || m`, selects `BUFFER_HEAD`, `NLS`, `LEGACY_DIRECT_IO`.
  - `NTFS3_64BIT_CLUSTER`: optional 64-bit cluster support on 64-bit builds, explicitly incompatible with Windows mounting.
  - `NTFS3_LZX_XPRESS`: enables external compression formats.
  - `NTFS3_FS_POSIX_ACL`: enables Linux-only POSIX ACL support.
- Dependencies/integration:
  - Build-time switches affect object selection and runtime feature support in `Makefile`/source.
- Risks:
  - `NTFS3_64BIT_CLUSTER` produces volumes Windows cannot mount.
  - ACL behavior is Linux-specific and ignored by Windows.
- Study notes:
  - This file documents intended feature boundaries better than the code does.
