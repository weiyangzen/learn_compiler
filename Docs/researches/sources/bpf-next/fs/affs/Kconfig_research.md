# Research: sources/bpf-next/fs/affs/Kconfig

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/Kconfig`
Purpose: build-time configuration for Amiga FFS support. `AFFS_FS` is tristate, depends on `BLOCK`, and selects `BUFFER_HEAD` and `LEGACY_DIRECT_IO`.
Integration role: enables the AFFS module/object build and signals dependence on classic buffer-head and direct-I/O infrastructure.
Risks/study notes: help text states write support exists for hard-drive partitions but not Amiga floppies; `LEGACY_DIRECT_IO` selection matches the code’s direct-I/O path in `file.c`.
