# Research: sources/bpf-next/fs/fat/Kconfig

Source group: `group-003582-35c72a477bd7`
Grouped report: `Docs/researches/groups/group-003582-35c72a477bd7_research.md`

## `sources/bpf-next/fs/fat/Kconfig`
Purpose: Kconfig surface for the FAT family. It defines the base FAT library option, the `msdos` and `vfat` filesystem frontends, defaults for codepage/charset behavior, and a KUnit test option.

Important symbols/configuration:
- `config FAT_FS`: tristate core support selected by consumers; selects `BUFFER_HEAD`, `NLS`, `LEGACY_DIRECT_IO`.
- `config MSDOS_FS` and `config VFAT_FS`: user-visible frontends that `select FAT_FS`.
- `config FAT_DEFAULT_CODEPAGE`, `FAT_DEFAULT_IOCHARSET`, `FAT_DEFAULT_UTF8`: default mount-time encoding policy.
- `config FAT_KUNIT_TEST`: test build gated by `KUNIT && FAT_FS`.

Dependencies/integration role:
- Controls which objects in `fs/fat/Makefile` build and whether charset-related runtime defaults exist.
- `VFAT_FS` additionally gates the default IO charset and UTF-8 behavior.

Risks:
- Help text notes an important build constraint: if `FAT_FS` is a module, dependent FAT-based filesystems must also be modules.
- Default charset/codepage values affect filename interoperability and user-visible behavior.

Study notes:
- This file is policy/config only; implementation lives in the FAT object lists and frontend-specific namei files.
- `FAT_DEFAULT_UTF8` is explicitly discouraged as a blanket default in the help text.
