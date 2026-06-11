# Research: sources/bpf-next/fs/nfs/blocklayout/Makefile

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/nfs/blocklayout/Makefile`
Purpose: build composition for the pNFS block layout driver module. Important symbols: `obj-$(CONFIG_PNFS_BLOCK) += blocklayoutdriver.o` and `blocklayoutdriver-y += blocklayout.o dev.o extent_tree.o rpc_pipefs.o`. Integration role: composes the block layout driver only when `CONFIG_PNFS_BLOCK` is enabled. Study note: this shows `blocklayout.c` is only one slice; device and extent logic live in other files not shown.
