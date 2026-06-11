# Research: sources/bpf-next/fs/hfs/Makefile

Source group: `group-003590-c61a0bf704f9`
Grouped report: `Docs/researches/groups/group-003590-c61a0bf704f9_research.md`

## `sources/bpf-next/fs/hfs/Makefile`
- Purpose: object list for the HFS filesystem and optional KUnit test object.
- Important symbols/config: `obj-$(CONFIG_HFS_FS) += hfs.o`, the `hfs-objs` aggregation list, and `obj-$(CONFIG_HFS_KUNIT_TEST) += string_test.o`.
- Dependencies/integration/risk/study notes: establishes that `attr.c`, `bfind.c`, `bitmap.c`, `bnode.c`, and many other objects compose one `hfs` module/built-in object; only `string_test.o` is test-visible here.
