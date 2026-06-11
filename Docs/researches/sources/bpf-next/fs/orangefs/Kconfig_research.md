# Research: sources/bpf-next/fs/orangefs/Kconfig

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/Kconfig`
- Purpose: Kconfig entry for enabling OrangeFS support.
- Important symbols/config: `config ORANGEFS_FS`, `tristate`, `select FS_POSIX_ACL`.
- Dependencies: selecting the filesystem also forces POSIX ACL support in the kernel build.
- Integration role: top-level build-time switch for the entire OrangeFS subtree.
- Risks: ACL support is mandatory when enabled, so OrangeFS code assumes ACL helpers are present.
- Study notes: help text identifies OrangeFS as a parallel filesystem for high-end computing systems.
