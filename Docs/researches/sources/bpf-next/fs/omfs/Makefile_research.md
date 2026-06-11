# Research: sources/bpf-next/fs/omfs/Makefile

Source group: `group-003648-9f5d130383d8`
Grouped report: `Docs/researches/groups/group-003648-9f5d130383d8_research.md`

## `sources/bpf-next/fs/omfs/Makefile`
- Purpose: build recipe for OMFS objects.
- Important configuration: `obj-$(CONFIG_OMFS_FS) += omfs.o` and `omfs-y := bitmap.o dir.o file.o inode.o`.
- Integration role: assembles OMFS from four source files, with `inode.o` carrying module registration and the others supplying allocation, directory, and file logic.
- Study note: there are no optional subfeatures here; the implementation is compact and monolithic once enabled.
