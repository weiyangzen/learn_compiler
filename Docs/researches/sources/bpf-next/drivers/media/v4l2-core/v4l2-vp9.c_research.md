# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-vp9.c

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-vp9.c`
Purpose: VP9 helper library for V4L2 stateless/stateful decoder support, exporting default probability tables and implementing probability/frame-context update/adaptation routines from the VP9 spec.

Important symbols/configuration:
- Large exported constant tables: `v4l2_vp9_kf_y_mode_prob`, `v4l2_vp9_kf_partition_probs`, `v4l2_vp9_kf_uv_mode_prob`, `v4l2_vp9_default_probs`.
- Probability update pipeline: `update_prob`, `update_tx_probs`, `update_coef_probs`, `update_skip_probs`, `update_inter_mode_probs`, `update_interp_filter_probs`, `update_is_inter_probs`, `update_frame_reference_mode_probs`, `update_y_mode_probs`, `update_partition_probs`, `update_mv_probs`.
- Public state update APIs: `v4l2_vp9_fw_update_probs`, `v4l2_vp9_reset_frame_ctx`, `v4l2_vp9_adapt_coef_probs`, `v4l2_vp9_adapt_noncoef_probs`, `v4l2_vp9_seg_feat_enabled`.
- Math helpers: `fastdiv`, `inv_recenter_nonneg`, `merge_prob`, variant-specific merge/adapt helpers.

Dependencies/integration:
- Depends on `media/v4l2-vp9.h` structures such as `v4l2_ctrl_vp9_frame`, `v4l2_ctrl_vp9_compressed_hdr`, `v4l2_vp9_frame_context`, and symbol-count structs.
- This is codec-domain logic for drivers/userspace interfaces that already parsed compressed headers and symbol counts.

Risks:
- Spec mapping is manual and dense; correctness depends on keeping these helper transforms aligned with VP9 sections cited in comments.
- `update_mv_prob()` returns `delta` instead of combining with previous probability when nonzero; this is deliberate per current interpretation here, but it is a hotspot for spec/regression review.
- `fastdiv()` only supports divisors up to 256 via lookup table; larger values hit `WARN_ON` and fall back to returning `dividend`.

Study notes:
- The comments map helpers directly to VP9 spec sections; treat them as a guide for correlating kernel implementation to normative behavior.
- This file is mostly algorithm/data, not device I/O.
