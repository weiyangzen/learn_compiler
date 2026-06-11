# Research: sources/bpf-next/include/uapi/linux/romfs_fs.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/romfs_fs.h`
- Purpose: minimal on-disk ROMFS layout definitions for superblock and inode parsing.
- Important symbols/config: magic words `ROMSB_WORD0/1`, `ROMFS_MAGIC`, inode type mask `ROMFH_TYPE`, file-kind constants `ROMFH_*`, and alignment constants `ROMFH_SIZE/PAD/MASK`.
- Dependencies/integration: uses `linux/fs.h` for `BLOCK_SIZE`/`BLOCK_SIZE_BITS`; on-disk numeric fields are big-endian `__be32`.
- Risks: flexible-array `name[]` means callers must derive record boundaries manually; low 4 bits of `romfs_inode.next` contain type/exec flags, so naïve use as an offset is wrong.
- Study notes: this is a raw filesystem format header, not a runtime VFS API.
