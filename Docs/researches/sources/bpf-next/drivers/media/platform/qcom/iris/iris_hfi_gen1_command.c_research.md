# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_command.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_command.c`
- Purpose: implements the older HFI command protocol: session open/start/stop/drain, property encoding, and buffer submission/release.
- Important symbols/config: `iris_hfi_gen1_buf_type_from_driver()`, packet builders like `iris_hfi_gen1_packet_session_set_property()`, buffer command split across compressed/uncompressed/internal forms, and config-param dispatch in `iris_hfi_gen1_session_set_config_params()`.
- Dependencies/integration: relies on `iris_hfi_queue_cmd_write*()`, `iris_wait_for_session_response()`, instance sub-state helpers, platform config-param arrays, and visible buffer helpers like `iris_destroy_internal_buffer()`.
- Risks/study notes: property marshalling is handwritten per HFI property and is the main ABI-risk area; `iris_hfi_gen1_session_start()` only meaningfully starts on output plane and piggybacks resource-load state; the gen1 path encodes split-mode decoder behavior explicitly (`HFI_BUFFER_OUTPUT` vs `OUTPUT2`), so format/count/size logic must match `iris_buffer.c`.
