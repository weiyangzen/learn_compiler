# Research: sources/bpf-next/include/media/v4l2-dv-timings.h

Source group: `group-003828-587113e91beb`
Grouped report: `Docs/researches/groups/group-003828-587113e91beb_research.md`

## `sources/bpf-next/include/media/v4l2-dv-timings.h`
- Purpose/integration: helper API for digital-video timing validation, matching, enumeration, aspect-ratio derivation, EDID helpers, HDMI colorimetry decoding, and optional debugfs export of HDMI InfoFrames.
- Key symbols/deps: `v4l2_valid_dv_timings()`, `v4l2_enum_dv_timings_cap()`, `v4l2_find_dv_timings_cap()`, `v4l2_detect_cvt()`, and `v4l2_detect_gtf()` are the main capability-driven timing helpers. Depends on `videodev2.h` timing structs and `debugfs.h`; `v4l2_hdmi_colorimetry` models HDMI-derived colorspace metadata; debugfs support is gated by `CONFIG_DEBUG_FS`.
- Risks/study notes: matching APIs rely on precise pixel-clock and flag tolerances; `match_reduced_fps` and `can_reduce_fps()` encode subtle standard-specific behavior. EDID helpers manipulate raw buffers directly, so size/block-count validation matters before calling them.
