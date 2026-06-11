# Research: sources/bpf-next/fs/qnx6/super_mmi.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/qnx6/super_mmi.c`
- Purpose: handles mounting the MMI variant of QNX6 by validating/copying `qnx6_mmi_super_block` data into a normal `qnx6_super_block` shape.
- Important symbols: `qnx6_mmi_fill_super()`, `qnx6_mmi_copy_sb()`.
- Dependencies/config: buffer-head I/O, CRC32 validation, and the QNX6 shared helpers/types.
- Integration role: optional alternate superblock reader used when the `mmi_fs` mount option is set.
- Risks: active superblock is chosen by serial comparison after copying into a temporary normalized structure; any mismatch between MMI and standard layouts outside copied fields would be easy to miss.
- Study notes: this file is format-adaptation glue, not a full alternate filesystem implementation.
