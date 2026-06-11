# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-dv-timings.c

Source group: `group-002272-7d3d09e22b14`
Grouped report: `Docs/researches/groups/group-002272-7d3d09e22b14_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-dv-timings.c`
- Purpose: shared helpers for digital video timings, including preset enumeration, validation/matching, CVT/GTF detection, aspect/time-per-frame math, HDMI colorimetry decoding, EDID helpers, CEC physical-address helpers, and debugfs infoframe export.
- Important symbols: `v4l2_dv_timings_presets[]`, `v4l2_valid_dv_timings()`, `v4l2_enum_dv_timings_cap()`, `v4l2_match_dv_timings()`, `v4l2_detect_cvt()`, `v4l2_detect_gtf()`, `v4l2_hdmi_rx_colorimetry()`, `v4l2_num_edid_blocks()`, `v4l2_get_edid_phys_addr()`, `v4l2_set_edid_phys_addr()`, `v4l2_debugfs_if_alloc()`.
- Dependencies: V4L2 timings structs/macros, HDMI infoframe types from `linux/hdmi.h`, CEC EDID utilities, rational approximation helpers, `math64`, and `debugfs` under `CONFIG_DEBUG_FS`.
- Integration role: provides policy-free timing and metadata helpers that capture/receiver/bridge drivers can call instead of reimplementing protocol math and EDID parsing.
- Risks: several paths encode standard-specific assumptions directly in arithmetic and flag interpretation; ABI-sensitive callers must ensure header constants match these expectations. The YCbCr extended-colorimetry mappings for `XV_YCC_601`/`XV_YCC_709` look worth double-checking against spec intent.
- Study notes: reduced-blanking handling is split across validation, matching, and CVT/GTF detection; when tracing a mode issue, follow `flags`, `standards`, and pixelclock rounding together.
