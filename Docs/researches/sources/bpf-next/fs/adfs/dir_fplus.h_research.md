# Research: sources/bpf-next/fs/adfs/dir_fplus.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/dir_fplus.h`
- Purpose: on-disk structure definitions and constants for ADFS F+ big directories.
- Dependencies/integration: used by `dir_fplus.c`; packed/aligned layouts define the binary format expected on media. Study note: `BIGDIRSTARTNAME` / `BIGDIRENDNAME` magic values are part of directory integrity validation, not just documentation.
