# Research: sources/bpf-next/fs/efs/Kconfig

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/efs/Kconfig`
- Purpose: build-time option for the SGI EFS read-only filesystem.
- Important symbols/configuration: `CONFIG_EFS_FS`, depends on `BLOCK`, selects `BUFFER_HEAD`, and explicitly advertises read-only support.
- Dependencies/integration: enables the classic buffer-head-based EFS implementation.
- Study notes: the help text makes the read-only contract explicit; write support is not present anywhere in this subset.
