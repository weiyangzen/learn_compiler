# Research: sources/bpf-next/include/linux/ext2_fs.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/ext2_fs.h`
Minimal ext2 superblock sniffing helper. It defines a few constants (`EXT2_NAME_LEN`, `EXT2_LINK_MAX`, offsets inside the superblock) and `ext2_image_size(void *ext2_sb)`, which validates the magic and computes image size from block count and block-size shift. Dependencies are just endian helpers and the ext2 magic constant. Integration is likely image probing/size detection rather than full ext2 operation. Risk is binary-layout dependence on fixed superblock offsets; this helper only understands enough to size a valid-looking image.
