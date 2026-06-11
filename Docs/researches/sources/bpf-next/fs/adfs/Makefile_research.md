# Research: sources/bpf-next/fs/adfs/Makefile

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/Makefile`
- Purpose: builds the ADFS filesystem from directory format handlers, file/inode logic, map logic, and superblock code.
- Dependencies/integration: `adfs-objs` shows the format split (`dir_f.o`, `dir_fplus.o`) plus common layers. Study note: format-specific directory parsing is intentionally isolated from generic inode/map code.
