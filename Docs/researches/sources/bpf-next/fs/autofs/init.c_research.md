# Research: sources/bpf-next/fs/autofs/init.c

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/autofs/init.c`
Purpose: module entry/exit for autofs and registration of the filesystem type. Important symbols are `autofs_fs_type`, `init_autofs_fs()`, and `exit_autofs_fs()`, with module aliases and metadata. Integration is minimal but critical: it wires in fs-context parsing, superblock teardown, and the dev-ioctl miscdevice lifecycle, so init/exit ordering is the main thing to verify.
