# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda-jpeg.c

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-jpeg.c`
Purpose: JPEG-specific support for both classic CODA table programming and CODA960 direct JPEG encode/decode pipelines, including header parsing/generation, Huffman/Q-matrix handling, BBC/GBU setup, and JPEG IRQ completion.

Important symbols/configuration:
- JPEG marker constants and CODA9 format enum (`CODA9_JPEG_FORMAT_*`).
- Default Huffman and quantization tables: `luma_dc/chroma_dc/luma_ac/chroma_ac`, `luma_q/chroma_q`.
- Shared helpers: `coda_jpeg_write_tables()`, `coda_jpeg_check_buffer()`, `coda_jpeg_decode_header()`, `coda_set_jpeg_compression_quality()`.
- CODA960 encode ops: `coda9_jpeg_start_encoding()`, `coda9_jpeg_prepare_encode()`, `coda9_jpeg_finish_encode()`.
- CODA960 decode ops: `coda9_jpeg_start_decoding()`, `coda9_jpeg_prepare_decode()`, `coda9_jpeg_finish_decode()`.
- IRQ: `coda9_jpeg_irq_handler()`.

Dependencies:
- V4L2 JPEG parser API (`v4l2_jpeg_parse_header`) and scan/header structs.
- `coda.h` state, GDI helpers, DMA-contig buffers, mem2mem queueing, tracepoints.
- Uses `coda_hw_reset()` after each direct JPEG run as a workaround.

Integration role:
- Supplies both generic JPEG table support for BIT mode and full direct JPEG `coda9_jpeg_*_ops` for CODA960 nodes selected in `coda-common.c`.
- Converts parsed JPEG headers into hardware-specific Huffman/Q-matrix/BBC/GBU register programming.

Risks:
- Huffman table generation/validation is complex and split across encode/decode representations; malformed tables can fail late or subtly.
- Direct JPEG paths rely on many magic register sequences and post-run reset workarounds, indicating hardware sensitivity.
- Decode header path currently requires 3 components and limited subsampling support; unsupported JPEG variants fail.
- Some buffers are reused as static/default tables (`luma_q`, `chroma_q`) and later conditionally freed/reset; ownership assumptions matter.

Study notes:
- Separate “generic JPEG helpers” from “CODA960 direct JPEG pipeline”; they serve different node types.
- Header generation is done in software for direct encode, while entropy-coded payload is produced by hardware after the synthesized header.
