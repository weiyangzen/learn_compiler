# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_ctrls.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_ctrls.c`
- Purpose: maps V4L2 controls to firmware capability slots and emits HFI property writes for encoder/decoder session configuration.
- Important symbols/config: `iris_get_cap_id()` / `iris_get_v4l2_id()` form the bidirectional control map; `iris_ctrls_init()` instantiates controls from platform capability arrays; setters like `iris_set_bitrate_mode_gen1/gen2()`, `iris_set_min_qp()`, `iris_set_rotation()`, and `iris_set_ir_period()` encode driver policy into HFI payloads.
- Dependencies/integration: depends on `inst->fw_caps[]`, platform-populated `set` callbacks, V4L2 ctrl core, HFI command ops, and codec/domain selection in `iris_inst`.
- Risks/study notes: dynamic-control handling is enforced in `iris_op_s_ctrl()` by `CAP_FLAG_DYNAMIC_ALLOWED`; several setters mutate stored capability values (`peak bitrate`, `entropy mode`) before programming firmware, so debugging should inspect both control input and resulting `fw_caps`; `iris_set_properties()` ignores setter return values inside the loop, which may hide per-property failures if callers do not validate effects elsewhere.
