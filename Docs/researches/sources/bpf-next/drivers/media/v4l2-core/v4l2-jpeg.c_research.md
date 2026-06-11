# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-jpeg.c

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-jpeg.c`
Purpose: shared V4L2 JPEG helper library for parsing JPEG headers and exporting default JPEG tables used by drivers/users of `media/v4l2-jpeg.h`.

Important symbols/configuration:
- Marker constants (`SOF0`, `DHT`, `DQT`, `DRI`, `APP14`, `SOS`, etc.) encode JPEG syntax.
- Exported reference data: `v4l2_jpeg_ref_table_*`, `v4l2_jpeg_zigzag_scan_index`; these are ABI-like shared constants for JPEG quantization/Huffman defaults.
- Core parser entrypoint: `v4l2_jpeg_parse_header(void *buf, size_t len, struct v4l2_jpeg_header *out)`.
- Internal stream helpers: `jpeg_get_byte`, `jpeg_get_word_be`, `jpeg_skip`, `jpeg_next_marker`, `jpeg_reference_segment`.
- Header parsers: `jpeg_parse_frame_header`, `jpeg_parse_scan_header`, `jpeg_parse_quantization_tables`, `jpeg_parse_huffman_tables`, `jpeg_parse_restart_interval`, `jpeg_parse_app14_data`.

Dependencies/integration:
- Depends on kernel unaligned access helpers and V4L2 JPEG structs/enums from `media/v4l2-jpeg.h`.
- Designed for media drivers that need marker offsets, parsed frame/scan metadata, quant/Huffman table references, restart interval, and Adobe APP14 transform.
- Stops parsing at `SOS` and returns `ecs_offset`, leaving entropy-coded data untouched.

Risks:
- `DHT`/`DQT` segment references are stored into `out->dht[out->num_dht++ % 4]` / `out->dqt[...]`; more than 4 such segments silently wrap the saved references even though counts continue.
- Quantization parsing depends on `out->frame.precision`; if `DQT` appears before `SOF`, precision may still be default/zero in caller-provided storage.
- Strict baseline/extended support only; many legal JPEG variants are rejected (`SOF2+`, arithmetic coding, unusual sampling, >4 components).

Study notes:
- Good file to understand how V4L2 normalizes bitstream metadata into reusable driver-facing structs.
- The parser is intentionally shallow: validates marker layout and captures references, not full entropy decoding.
