# Research: sources/bpf-next/fs/f2fs/Makefile

Source group: `group-003576-e828d4d487f3`
Grouped report: `Docs/researches/groups/group-003576-e828d4d487f3_research.md`

## `sources/bpf-next/fs/f2fs/Makefile`
- Purpose: object composition for the `f2fs.o` built-in/module.
- Important mapping: unconditional core objects include `checkpoint.o`, `gc.o`, `data.o`, `node.o`, `segment.o`, `recovery.o`; optional objects include `debug.o` under `CONFIG_F2FS_STAT_FS`, `xattr.o` under `CONFIG_F2FS_FS_XATTR`, `acl.o` under `CONFIG_F2FS_FS_POSIX_ACL`, `compress.o` under `CONFIG_F2FS_FS_COMPRESSION`, and `iostat.o` under `CONFIG_F2FS_IOSTAT`.
- Integration role: confirms that the ACL implementation here depends on xattr support being enabled separately, and that compression is a distinct subsystem rather than always-on core logic.
- Risks: none in logic, but it encodes build reachability. For research, it is the quickest way to tell whether a source file is optional or unconditional.
- Study notes: use this file to bound cross-file analysis; for example `compress.c` only exists when compression is configured.
