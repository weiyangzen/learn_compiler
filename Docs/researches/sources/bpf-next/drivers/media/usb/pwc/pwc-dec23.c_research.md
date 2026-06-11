# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-dec23.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-dec23.c`
- Purpose: full software decompressor for codec2/codec3 compressed webcam frames into planar YUV420.
- Important symbols: table builders (`build_subblock_pattern`, `build_bit_powermask_table`, `build_table_color`, `fill_table_dc00_d800`), init `pwc_dec23_init()`, bitstream macros, block decoder `decode_block()`, band decoder `DecompressBand23()`, and public `pwc_dec23_decompress()`.
- Dependencies: ROM tables from `pwc-timon.h` and `pwc-kiara.h`, mutexes, slab/string helpers; state layout in `pwc_dec23_private`.
- Integration role: consumes camera command byte `cmd[2]` to derive coding mode, precomputes decode tables, then converts compressed payload bands into the buffer exposed to V4L2.
- Risks: performance-sensitive and difficult to audit; many static lookup tables and custom bitstream operations increase correctness risk; pointer arithmetic on raw stream data assumes trusted frame layout and dimensions.
- Study notes: `cmd[2]` is effectively part of the compressed-stream ABI; `last_cmd_valid/last_cmd` avoids expensive table rebuilds when the mode is unchanged.
