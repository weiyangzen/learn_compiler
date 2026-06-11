# Research: sources/bpf-next/include/linux/qnx6_fs.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/qnx6_fs.h`
On-disk layout contract for the QNX6 filesystem, including inode, directory entry, long filename, root node, and superblock formats. Important symbols are the fixed sizes, filename limits, `QNX6_MOUNT_MMI_FS`, and the alternate `qnx6_mmi_super_block`; risks are exact on-disk ABI requirements, use of `__fs*` typed fields, and fixed-width name/layout assumptions.
