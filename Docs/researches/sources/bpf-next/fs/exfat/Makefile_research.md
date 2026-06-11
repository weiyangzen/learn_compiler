# Research: sources/bpf-next/fs/exfat/Makefile

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/Makefile`
- Purpose: object composition for the exFAT filesystem module/built-in.
- Important configuration: `obj-$(CONFIG_EXFAT_FS) += exfat.o`; `exfat-y` aggregates `inode.o namei.o dir.o super.o fatent.o cache.o nls.o misc.o file.o balloc.o`.
- Integration role: shows the subsystem split: inode/block mapping, namespace ops, directory entry handling, FAT/bitmap allocation, charset/upcase handling, and misc helpers.
- Risks/study notes: there is no separate test object listed here; any KUnit coverage must be elsewhere, unlike `fs/exec.c`.
