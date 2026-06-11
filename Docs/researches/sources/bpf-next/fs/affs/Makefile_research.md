# Research: sources/bpf-next/fs/affs/Makefile

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/Makefile`
Purpose: defines how AFFS is built. `obj-$(CONFIG_AFFS_FS) += affs.o` and `affs-objs := super.o namei.o inode.o file.o dir.o amigaffs.o bitmap.o symlink.o`.
Integration role: shows module composition and that all visible AFFS source files participate in one aggregate object.
Study notes: the commented `ccflags-y := -DDEBUG=1` indicates built-in debug tracing hooks via `pr_debug`.
