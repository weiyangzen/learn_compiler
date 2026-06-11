# Research: sources/bpf-next/fs/adfs/dir_f.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/dir_f.c`
- Purpose: parser/updater for fixed-size E/F-format ADFS directories.
- Dependencies/integration: implements the `adfs_dir_ops` vtable with record validation, checkbyte computation, entry iteration, entry update, and commit sequence/checkbyte maintenance. Risks/study notes: directory integrity depends on exact legacy layout rules (`Nick`/`Hugo`, tail/header mirrors, custom checkbyte); malformed entries are treated as corruption.
