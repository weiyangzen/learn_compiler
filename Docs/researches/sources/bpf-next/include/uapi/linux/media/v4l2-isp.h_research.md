# Research: sources/bpf-next/include/uapi/linux/media/v4l2-isp.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/media/v4l2-isp.h`
- Purpose: Generic V4L2 ISP parameter-buffer ABI for extensible block-based configuration payloads.
- Important symbols/deps: `enum v4l2_isp_params_version` establishes versioning, `struct v4l2_isp_params_block_header` standardizes per-block headers and is `aligned(8)`, and `struct v4l2_isp_params_buffer` is a versioned flexible-array envelope using `__counted_by(data_size)`.
- Integration/risk/study notes: This header is intentionally driver-agnostic, leaving `type` and most flags driver-specific; block serialization is gapless and size-driven, so malformed `size`/`data_size` fields are the main parser risk; study this as the generic pattern that newer ISP drivers can adopt instead of fixed monolithic structs.
