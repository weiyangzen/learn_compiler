# Research: sources/bpf-next/fs/autofs/Makefile

Source group: `group-003526-9213667b913e`
Grouped report: `Docs/researches/groups/group-003526-9213667b913e_research.md`

## `sources/bpf-next/fs/autofs/Makefile`
Purpose: build recipe for the autofs filesystem objects. It maps `CONFIG_AUTOFS_FS` to composite target `autofs4.o` built from `init.o inode.o root.o symlink.o waitq.o expire.o dev-ioctl.o`. Integration note: this file shows the implementation split and confirms `dev-ioctl`/`expire` are first-class pieces of the module.
