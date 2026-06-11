# Research: sources/bpf-next/drivers/media/platform/qcom/venus/vdec_ctrls.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/vdec_ctrls.c`
- Purpose: defines V4L2 decoder controls, their setters/getters, and control-handler initialization for a decoder instance.
- Important symbols: `vdec_op_s_ctrl()`, `vdec_op_g_volatile_ctrl()`, `vdec_ctrl_ops`, `vdec_ctrl_init()`.
- Dependencies: V4L2 controls API, `core.h`, `helpers.h`, and helper queries like `venus_helper_get_profile_level()` / `venus_helper_get_bufreq()`.
- Integration role: maps userspace control IDs to `inst->controls.dec` fields and exposes volatile firmware-derived values such as active profile/level and minimum capture buffers.
- Risks and study notes: only a subset of controls is wired through to firmware later in `vdec_set_properties()`, so some controls are stored state until session setup. `V4L2_CID_MPEG_VIDEO_DEC_CONCEAL_COLOR` uses a 64-bit control and later gets bit-packed in `vdec.c`, so endianness/packing assumptions matter.
