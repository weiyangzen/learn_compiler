# Research: sources/bpf-next/fs/jffs2/Makefile

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jffs2/Makefile`
- Purpose: object list and feature-gated build composition for the JFFS2 module.
- Important symbols/configuration: base `jffs2-y` always includes core files like `build.o`, `background.o`, `fs.o`, `super.o`; optional objects are added for write-buffering, xattrs, security, ACLs, summary, and individual compressors.
- Dependencies: directly mirrors `Kconfig` symbols such as `CONFIG_JFFS2_FS_WRITEBUFFER`, `CONFIG_JFFS2_FS_POSIX_ACL`, and compressor flags.
- Integration role: defines which implementation units become part of `jffs2.o`, so it is the concrete bridge from Kconfig decisions to final binary contents.
- Risks: feature interactions are compile-time, so missing an object here would silently drop capability even if code exists; compression and xattr-related ABI behavior is only present when their objects are linked.
- Study notes: use this file to delimit the reachable subset for any given config before reading individual `.c` files.
