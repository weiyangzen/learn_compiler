# Research: sources/bpf-next/fs/jffs2/os-linux.h

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/os-linux.h`
- Purpose: Linux-specific adaptation layer exposing inode/superblock accessors, time conversion helpers, read-only checks, write-buffer feature gates, and cross-file function prototypes.
- Important symbols: `JFFS2_INODE_INFO`, `JFFS2_SB_INFO`, `JFFS2_F_I_*` accessors, `JFFS2_NOW()`, `sleep_on_spinunlock()`, `jffs2_init_inode_info()`, `jffs2_can_mark_obsolete()`, `jffs2_is_writebuffered()`.
- Key configuration: the `CONFIG_JFFS2_FS_WRITEBUFFER` split is major. Without it, flash I/O macros collapse to direct MTD calls/stubs; with it, real NAND/DataFlash/UBI/NOR write-buffer helpers are declared. `CONFIG_JFFS2_SUMMARY` also changes `jffs2_can_mark_obsolete()`.
- Dependencies: Linux VFS (`struct inode`, `super_block`, `file_operations`, `inode_operations`), MTD API, and many JFFS2 module entry points declared here.
- Integration role: this header defines how generic JFFS2 code talks to Linux kernel primitives and which media-specific codepaths exist at compile time.
- Risks: many behaviors are macro-based, so semantic differences between direct-write and write-buffer builds are large; `sleep_on_spinunlock()` embeds scheduler state changes inline and must only be used in the expected locking context.
- Study notes: read this first to understand build-time feature matrices and why many `.c` files call `jffs2_flash_read/write` without caring whether the backend is direct MTD or buffered NAND.
