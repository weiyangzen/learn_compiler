# Research: sources/bpf-next/include/media/v4l2-jpeg.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-jpeg.h`
- Purpose/integration: JPEG bitstream parsing and reference-table helper header for V4L2 JPEG decoders/encoders. It models frame/scan headers, marker references, table references, and exposes a parser plus standard quant/Huffman tables.
- Key symbols/deps: `v4l2_jpeg_header` aggregates raw segment references (`sof`, `sos`, `dht`, `dqt`), parsed frame metadata, optional parsed scan/table storage, restart interval, entropy-coded-segment offset, and APP14 transform info. Depends on `linux/v4l2-controls.h` for `enum v4l2_jpeg_chroma_subsampling`.
- Risks/study notes: optional pointer fields in `v4l2_jpeg_header` must be preinitialized by the caller as documented; parsing logic can fill raw references without owning buffer memory, so lifetime of the input buffer matters. APP14 transform handling affects RGB/YCbCr/YCCK interpretation, which is easy to mishandle downstream.
