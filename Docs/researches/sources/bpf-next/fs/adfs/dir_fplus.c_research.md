# Research: sources/bpf-next/fs/adfs/dir_fplus.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/adfs/dir_fplus.c`
- Purpose: parser/updater for variable-size F+ (“bigdir”) ADFS directories.
- Dependencies/integration: implements `adfs_dir_ops` for big directories, validating header/tail fields, calculating offsets into name tables, iterating entries, and updating per-entry metadata. Risks/study notes: bounds checking is more complex than F-format because sizes, counts, and name storage are variable; validation explicitly guards against overflow and oversize directory images.
