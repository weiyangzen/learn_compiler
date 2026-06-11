# Research: sources/bpf-next/drivers/media/platform/qcom/venus/venc_ctrls.c

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/venc_ctrls.c`
- Purpose: defines encoder V4L2 controls, stores them in `inst->controls.enc`, and applies a small subset dynamically while streaming.
- Important symbols: `venc_calc_bpframes()` derives P/B-frame counts from GOP settings; `dynamic_bitrate_update()` pushes live bitrate changes; `venc_op_s_ctrl()` is the main control switch; `venc_ctrl_init()` registers the control set and defaults.
- Dependencies: V4L2 controls framework, `hfi_session_set_property()`, Venus core/version helpers (`IS_V4`, `IS_V6`), and the encoder control storage embedded in `struct venus_inst`.
- Integration role: this file populates state that `venc_set_properties()` later translates into HFI properties when a session starts or restarts.
- Risks/study notes: several controls are accepted and stored here but are not visibly applied in `venc_set_properties()` in the provided subset, so tracing “registered -> stored -> sent to firmware” is important. Live updates are inconsistent by design: bitrate/header/LTR/keyframe operations may hit firmware immediately, while most others only matter on stream start.
