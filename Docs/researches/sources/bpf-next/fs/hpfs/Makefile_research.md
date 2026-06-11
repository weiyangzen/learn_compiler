# Research: sources/bpf-next/fs/hpfs/Makefile

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/Makefile`
- Purpose: object list for the HPFS filesystem.
- Important symbols/configuration: `obj-$(CONFIG_HPFS_FS) += hpfs.o`; `hpfs-objs := alloc.o anode.o buffer.o dentry.o dir.o dnode.o ea.o file.o inode.o map.o name.o namei.o super.o`.
- Dependencies: `CONFIG_HPFS_FS`.
- Integration role: shows the subsystem split: allocation/maps, directory trees, EAs, file I/O, inode/superblock management.
- Risks/study notes: `super.o` is referenced but not present in this subset, so mount/error-policy details are intentionally out of scope here.
