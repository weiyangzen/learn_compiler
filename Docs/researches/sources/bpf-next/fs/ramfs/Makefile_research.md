# Research: sources/bpf-next/fs/ramfs/Makefile

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/ramfs/Makefile`
- **Purpose:** Build wiring for ramfs objects.
- **Important symbols/config:** Always builds `ramfs.o`; selects `file-mmu.o` when `CONFIG_MMU=y`, otherwise `file-nommu.o`, plus `inode.o`.
- **Dependencies:** Controlled by Kbuild `file-mmu-$(CONFIG_MMU)` pattern.
- **Integration role:** Chooses the file-operations implementation appropriate to MMU vs NOMMU environments.
- **Risks:** Behavior differs materially by config, especially around mmap and truncate semantics.
- **Study notes:** This file explains why `ramfs_file_operations` is defined in two mutually exclusive source files.
