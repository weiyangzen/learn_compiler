# Research: sources/bpf-next/fs/isofs/inode.c

Source group: `group-003595-aaee9f6b0350`
Grouped report: `Docs/researches/groups/group-003595-aaee9f6b0350_research.md`

## `sources/bpf-next/fs/isofs/inode.c`
Purpose: main ISO9660 mount, superblock, inode-cache, inode-read, block-mapping, and fs_context implementation. Important symbols/configuration: `struct isofs_options`, `isofs_param_spec`, `isofs_fill_super()`, `isofs_read_inode()`, `isofs_get_blocks()`, `__isofs_iget()`, `isofs_init_fs_context()`, `iso9660_fs_type`. Dependencies/integration: ties together volume descriptor parsing, Joliet/NLS selection, Rock Ridge parsing, zisofs enablement, address-space ops, export ops, block mapping, and mount option parsing. Risks/study notes: large file and Level 3 multi-extent support depend on chained section parsing; media-format detection is defensive but complex; blocksize/logical-zone-size handling and broken-disc fallbacks are central to correctness.
