# Research: sources/bpf-next/lib/lzo/Makefile

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lzo/Makefile`
Purpose: kernel build wiring for LZO compressor/decompressor objects.

Important symbols/configuration:
- `lzo_compress-objs := lzo1x_compress.o lzo1x_compress_safe.o`
- `lzo_decompress-objs := lzo1x_decompress_safe.o`
- Feature gates: `CONFIG_LZO_COMPRESS` and `CONFIG_LZO_DECOMPRESS`.

Dependencies:
- Standard kbuild composite-object mechanism; no code logic here.

Integration role:
- Builds separate compressor and decompressor modules/objects, with both safe and unsafe compression variants linked into `lzo_compress.o`.

Risks:
- The split implies symbol naming and macro-generated variants in the source must remain consistent with the objects listed here.

Study notes:
- Useful for understanding why `lzo1x_compress_safe.c` is just a macro wrapper around the main compressor source.
