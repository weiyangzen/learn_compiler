# Research: sources/bpf-next/fs/adfs/Kconfig

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/Kconfig`
- Purpose: declares ADFS support and optional experimental write support.
- Dependencies/integration: `ADFS_FS` depends on block devices and selects `BUFFER_HEAD`; `ADFS_FS_RW` is a separate risk-bearing switch consumed by write paths in directory/inode code. Study note: write support is explicitly marked dangerous, matching the runtime guards in `dir.c`.
