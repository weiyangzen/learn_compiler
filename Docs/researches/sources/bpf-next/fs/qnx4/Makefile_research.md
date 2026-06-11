# Research: sources/bpf-next/fs/qnx4/Makefile

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx4/Makefile`
- Purpose: builds the QNX4 filesystem module/object set.
- Important symbols: `qnx4-objs := inode.o dir.o namei.o bitmap.o`.
- Dependencies/config: controlled by `CONFIG_QNX4FS_FS`.
- Integration role: shows that inode/superblock logic is central, with separate directory, lookup, and bitmap helpers.
- Risks: no write-path objects are present, matching the read-only design.
- Study notes: useful as a quick map of the driver surface area.
