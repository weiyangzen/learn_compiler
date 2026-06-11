# Research: sources/bpf-next/include/linux/f2fs_fs.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/f2fs_fs.h`
Large on-disk format header for F2FS. It defines filesystem geometry constants, superblock/checkpoint/orphan/node/NAT/SIT/summary/dentry layouts, corruption/stop-checkpoint reason enums, inline-data/compression flags, and many address/count macros derived from `PAGE_SIZE` and packed structure boundaries. Dependencies are endian types, page-size assumptions, and helper macros/functions defined elsewhere (`get_extra_isize()`, `addrs_per_page()`, `IS_INODE()`, `NM_I()`). Integration role is binary ABI: mount/recovery/fsck/checkpoint/node-address translation all depend on these exact structures and bitfields. Risks are high because the header is format-defining: packed flexible layouts (`f2fs_summary_block`, journals), bit-encoded fields (`vblocks`, node footer flag bits), and page-size-coupled formulas must remain consistent across kernel code and offline tooling.
