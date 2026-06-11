# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_response.c

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_hfi_gen1_response.c`
- Purpose: parses gen1 firmware responses/events, updates instance format/state, and turns firmware buffer completions into VB2 completions.
- Important symbols/config: `iris_hfi_gen1_read_changed_params()` handles sequence-change payload parsing; `iris_hfi_gen1_session_etb_done()` / `ftb_done()` manage input/output dequeues; `pkt_infos[]` is the response type/size validation table; `iris_hfi_gen1_response_handler()` drains message and debug queues.
- Dependencies/integration: depends on instance lookup, V4L2 m2m buffer lists, `iris_get_buffer_size()`, colorspace helpers, source-change notifications, and state/sub-state helpers.
- Risks/study notes: sequence-change parsing walks a raw property blob and trusts `event_data2`; split-mode decoder output routing is subtle because DPB buffers come back on `stream_id == 0`; fatal session/system errors push the instance/core to error and schedule deferred recovery.
