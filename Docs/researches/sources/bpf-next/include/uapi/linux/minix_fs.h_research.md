# Research: sources/bpf-next/include/uapi/linux/minix_fs.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/minix_fs.h`
- Purpose: On-disk UAPI layout definitions for Minix filesystem variants, including inode, superblock, and directory entry formats.
- Important symbols/deps: Defines V1/V2/V3 inode and superblock structs (`minix_inode`, `minix2_inode`, `minix_super_block`, `minix3_super_block`) plus constants like `MINIX_ROOT_INO`, link limits, and clean/error state bits.
- Integration/risk/study notes: These are raw disk-layout structs, so padding and integer widths are part of filesystem compatibility; some macros depend on external `BLOCK_SIZE`; study version differences carefully, especially 16-bit vs 32-bit fields and directory entry inode widths.
