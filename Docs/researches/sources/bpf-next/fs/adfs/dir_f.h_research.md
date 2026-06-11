# Research: sources/bpf-next/fs/adfs/dir_f.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/dir_f.h`
- Purpose: on-disk structure definitions for F-format directory headers, entries, and tails.
- Dependencies/integration: consumed by `dir_f.c`; packed layouts are ABI-critical because code copies them directly to/from disk buffers. Study note: `ADFS_NEWDIR_SIZE` and `ADFS_NUM_DIR_ENTRIES` drive bounds and iteration limits in the parser.
