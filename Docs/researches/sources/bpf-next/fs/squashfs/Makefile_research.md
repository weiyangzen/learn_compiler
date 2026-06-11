# Research: sources/bpf-next/fs/squashfs/Makefile

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/Makefile`
- Purpose: defines the SquashFS object graph for Kbuild.
- Important symbols: `obj-$(CONFIG_SQUASHFS) += squashfs.o`; `squashfs-y` lists core objects; conditional additions map directly to Kconfig toggles (`file_cache.o`, `file_direct.o`, decompressor backends, `xattr.o`, codec wrappers).
- Dependencies: depends entirely on Kconfig resolution; no logic beyond object composition.
- Integration role: this is the mechanical link between configuration policy and final module contents.
- Risks: mutually exclusive Kconfig choices must stay consistent with object selection; otherwise unresolved references such as `squashfs_readpage_block()` or missing thread-op instances would surface at link time.
- Study notes: `squashfs.o` is a composite object, not a single source file.
