# Research: sources/bpf-next/drivers/scsi/isci/request.c

Source group: `group-003215-9da22c39090b`
Grouped report: `Docs/researches/groups/group-003215-9da22c39090b_research.md`

## `sources/bpf-next/drivers/scsi/isci/request.c`
- Purpose: implements request construction, protocol-specific task-context population, request state machines, frame/completion/event handlers, abort handling, and libsas completion mapping for SSP/STP/SATA/SMP/TMF work.
- Important symbols: `sci_request_build_sgl()` and `to_sgl_element_pair*_dma()` build SCU SGL chains; `scu_ssp_request_construct_task_context()`, `scu_sata_request_construct_task_context()`, and `sci_io_request_construct_smp()` populate hardware task contexts; `sci_io_request_frame_handler()` and `sci_io_request_tc_completion()` are the main runtime dispatchers; `isci_request_io_request_complete()` translates SCI/SCU outcomes into libsas task status.
- Dependencies: heavy coupling to `request.h`, `scu_task_context.h`, `sas.h`, `scu_completion_codes.h`, `scu_event_codes.h`, Linux DMA/scatterlist APIs, libsas task structures, and remote-device/RNC APIs.
- Integration role: this is the core execution layer between libsas tasks and SCU hardware. It consumes RNC state, emits SCU task contexts and post-context commands, reacts to unsolicited frames and completion codes, and finishes tasks back into the SCSI/SAS stack.
- Protocol coverage: SSP normal I/O and TMF, SMP request/response framing, STP/SATA raw/UDMA/NCQ/PIO, ATAPI packet paths, and DIF insert/strip setup for protected SCSI I/O.
- Risks: large stateful surface with many protocol-specific branches. `req_state_name()` lacks bounds checking. PIO and ATAPI flows reconstruct task contexts mid-flight and depend on unsolicited frame ordering. Early-completion paths synthesize or reinterpret device responses. `isci_request_execute()` returns `ret` initialized to `0` regardless of `status`, which is notable if callers expect SCI error codes from this function.
- Study notes: follow the lifecycle in order: `isci_*_request_build()` -> `sci_request_start()` -> state-specific frame/TC handlers -> `SCI_REQ_COMPLETED` enter hook -> `isci_request_io_request_complete()`. Also note the cross-file link where `sci_request_handle_suspending_completions()` converts selected SCU completion codes into RNC suspend requests.
