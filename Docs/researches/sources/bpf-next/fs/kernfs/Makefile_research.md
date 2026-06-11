# Research: sources/bpf-next/fs/kernfs/Makefile

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/kernfs/Makefile`
Purpose: build manifest for kernfs objects.

Important symbols/configuration: `obj-y := mount.o inode.o dir.o file.o symlink.o`.

Dependencies/integration: `dir.c` is one component of the core pseudo-filesystem; final linkage depends on `CONFIG_KERNFS` selection by users.

Risks: none beyond standard object composition.

Study notes: useful for scoping the kernfs surface area in this subset.
