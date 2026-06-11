# Research: sources/bpf-next/fs/qnx6/Makefile

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx6/Makefile`
- Purpose: builds the QNX6 filesystem and its optional debug instrumentation.
- Important symbols: `qnx6-objs := inode.o dir.o namei.o super_mmi.o`; `ccflags-$(CONFIG_QNX6FS_DEBUG) += -DDEBUG`.
- Dependencies/config: controlled by `CONFIG_QNX6FS_FS` and `CONFIG_QNX6FS_DEBUG`.
- Integration role: shows that MMI-superblock support is a separate compilation unit.
- Risks: debug logging is compile-time, not runtime.
- Study notes: the presence of `super_mmi.o` signals that the driver supports a second superblock flavor/placement scheme.
