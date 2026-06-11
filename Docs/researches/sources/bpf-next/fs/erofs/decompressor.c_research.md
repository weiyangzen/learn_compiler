# Research: sources/bpf-next/fs/erofs/decompressor.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/decompressor.c`
- Purpose: generic decompressor registry plus LZ4 implementation and shared buffer-handling logic for compressed clusters.
- Important symbols: `z_erofs_load_lz4_config()`, `z_erofs_lz4_prepare_dstpages()`, `z_erofs_lz4_handle_overlap()`, `z_erofs_transform_plain()`, `z_erofs_decomp[]`, `z_erofs_parse_cfgs()`, and init/exit walkers.
- Dependencies/integration: bridges on-disk compression config records from the superblock to runtime `erofs_sb_info`; supplies the default LZ4 backend and generic “plain/interlaced” transforms.
- Risks: overlap handling is complex because input and output may alias during in-place I/O. The code conditionally uses vm-mapped page arrays, bounce buffers, or true in-place decode based on layout and padding.
- Study notes: `z_erofs_fixup_insize()` strips front zero padding by scanning for the first nonzero byte; that exact-on-disk-size reconstruction is a recurring requirement across codecs.
