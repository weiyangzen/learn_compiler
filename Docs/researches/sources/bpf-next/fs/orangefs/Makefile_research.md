# Research: sources/bpf-next/fs/orangefs/Makefile

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/Makefile`
- Purpose: build manifest for the OrangeFS kernel module.
- Important symbols/config: `obj-$(CONFIG_ORANGEFS_FS) += orangefs.o`; `orangefs-objs := ...`.
- Dependencies: lists all compiled translation units, including VFS glue, userspace request device, debugfs/sysfs, xattr/ACL, directory/file/inode ops, and waitqueue/bufmap support.
- Integration role: defines OrangeFS as a monolithic module built from many subsystem-specific objects.
- Risks: object ordering is mostly informational, but this file is the quickest map of subsystem boundaries.
- Study notes: the visible subset covers core data path/control path pieces but references other units such as `protocol.h`, `orangefs-utils.c`, `super.c`, `waitqueue.c`, and `xattr.c`.
