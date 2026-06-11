# Research: sources/bpf-next/fs/ext2/Makefile

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/Makefile`
- Kbuild definition for ext2 object composition.
- Base image is `ext2-y := balloc.o dir.o file.o ialloc.o inode.o ioctl.o namei.o super.o symlink.o trace.o`; optional objects are added for xattrs, ACLs, and security labels.
- `CFLAGS_trace.o := -I$(src)` is notable: tracepoint code needs the local include path for generated/inline trace definitions.
- Integration role: exposes how the filesystem is split functionally, and shows ACL/xattr/security are true compile-time extensions rather than always-on code.
