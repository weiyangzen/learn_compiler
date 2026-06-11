# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_msgs.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_msgs.c`
- Purpose: firmware message ingest and dispatch pipeline from core IRQ/kfifo level down to per-instance workqueues and codec callbacks.
- Important symbols/config: `handlers[]` maps canonical `VPU_MSG_ID_*` to handler functions; `vpu_handle_msg()` reads RPC messages and routes by instance index; `vpu_inst_run_work()` drains instance-local FIFOs; `vpu_isr()` and `vpu_isr_thread()` bridge mailbox IRQ codes to work processing.
- Dependencies/integration: depends on RPC receive/convert/unpack hooks, `vpu_response_cmd()` two-phase acknowledgements, instance ops (`buf_done`, `event_notify`, `get_one_frame`, `mem_request`, etc.), and V4L2 error signaling.
- Risks/study notes: message completion is split into unhandled (`handled=0`) at core routing time and handled (`handled=1`) after callback execution; unsupported/error string payloads are explicitly NUL-terminated in-place before logging.
