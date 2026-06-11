# Research: sources/bpf-next/fs/hfsplus/Makefile

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfsplus/Makefile`
- Purpose: object composition for the HFS+ module and KUnit test artifact.
- Important symbols/configuration: `hfsplus-objs` enumerates the full subsystem, including B-tree, extents, catalog, attributes, xattr, unicode, and partition code; `obj-$(CONFIG_HFSPLUS_KUNIT_TEST)` adds `unicode_test.o`.
- Dependencies/integration: maps directly onto Kconfig symbols and shows that attributes/xattr support is part of the main module, not optional per-file components.
- Risks/study notes: useful as a source map for subsystem boundaries; `attributes.o` and `xattr_*` participation indicates extended attributes are first-class in this HFS+ tree.
