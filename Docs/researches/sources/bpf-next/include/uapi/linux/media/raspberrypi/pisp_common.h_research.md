# Research: sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_common.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_common.h`
- Purpose: Shared PiSP UAPI primitives used by both front-end and back-end headers: image format encoding, Bayer order, compression/decompression, black-level adjust, white-balance gain, and AXI settings.
- Important symbols/deps: `struct pisp_image_format_config` is the core format carrier; `enum pisp_image_format` encodes bit depth, planar layout, chroma subsampling, channel ordering, shifting, compression mode, HOG/integral/wallpaper flags, with helper macros such as `PISP_IMAGE_FORMAT_BPS(fmt)` and `PISP_IMAGE_FORMAT_COMPRESSED(fmt)`.
- Integration/risk/study notes: The `format` field is a packed bitfield ABI reused across PiSP blocks, so callers must compose flags consistently; macros embed semantics like “three-channel” and compression mode that downstream code likely branches on; `struct pisp_axi_config` differs from the BE-local AXI struct, so watch for similar names with different layouts.
