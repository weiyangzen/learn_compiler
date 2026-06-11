# Research: sources/bpf-next/drivers/media/platform/qcom/venus/core.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/core.h`
- Purpose: main internal data model for the Venus driver, including core-wide resources, per-instance state, controls, buffer wrappers, and resource-table schema.
- Important symbols: `struct venus_resources`, `struct venus_core`, `struct venus_inst`, `struct venus_buffer`, control structs (`vdec_controls`, `venc_controls`), VPU/HFI version enums, and helper predicates like `IS_V4()`, `IS_IRIS2()`, `venus_caps_by_codec()`.
- Dependencies/integration: every major Venus source file includes this header; it is the shared in-memory contract between platform, PM, HFI, buffer, and V4L2 code.
- Risks/study notes: the structs are large and stateful, so concurrency matters; pay attention to lock ownership (`core->lock`, `inst->lock`, `pm_lock`, `ctx_q_lock`) and to fields mirrored from firmware state (`hfi_codec`, `fw_min_cnt`, `session_error`, `venus_ver`).
