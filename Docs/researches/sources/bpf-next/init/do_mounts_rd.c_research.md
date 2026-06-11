# Research: sources/bpf-next/init/do_mounts_rd.c

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/init/do_mounts_rd.c`
- Purpose: identify, optionally decompress, and load a legacy RAM disk image from `/initrd.image` into `/dev/ram`.
- Important symbols: `rd_image_start`, deprecated `ramdisk_start=` parser, `identify_ramdisk_image()`, `nr_blocks()`, `rd_load_image()`, decompression callbacks `compr_fill/compr_flush`, error handler, and `crd_load()`.
- Dependencies/integration: recognizes multiple filesystem magics and compression formats, uses `decompress_method()`/`decompress_fn`, and writes through `kernel_write()` to the ramdisk file.
- Risks: legacy/deprecated boot path again. Detection logic is heuristic by magic numbers and offsets; unsupported decompressor configuration is fatal for compressed images. Copy loop breaks after first disk chunk, reflecting old multi-disk assumptions rather than general streaming.
- Study notes: the return contract from `identify_ramdisk_image()` is subtle: `>0` means uncompressed KiB count, `0` means compressed image, `<0` means not recognized/error.
