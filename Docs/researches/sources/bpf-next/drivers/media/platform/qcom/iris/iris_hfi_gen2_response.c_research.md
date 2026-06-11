# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_response.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen2_response.c`
- Purpose: validates and parses gen2 multi-packet responses, handles system/session errors and info packets, updates subscribed properties, and dequeues user/internal buffers.
- Important symbols/config: packet/header validators, range-dispatch tables for system/session packet classes, per-buffer handlers, source-change reconstruction from `src_subcr_params`, and debug-queue draining.
- Dependencies/integration: depends on queue reading, instance lookup, gen2 cached state in `iris_inst_hfi_gen2`, V4L2 buffer lists, colorspace helpers, and sub-state mutation helpers.
- Risks/study notes: response handling is two-pass for settings-change packets, first seeding source-change defaults then replaying packets; validation failures escalate to synthetic system error; `iris_hfi_gen2_is_valid_hfi_port()` appears to reject `HFI_PORT_NONE` even for `HFI_BUFFER_PERSIST` because the subsequent port check still requires BITSTREAM/RAW, so persistent-buffer release/return semantics deserve scrutiny.
