# Research: sources/bpf-next/drivers/s390/scsi/zfcp_qdio.c

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_qdio.c`
- Purpose: manages QDIO queue setup, send-side SBAL bookkeeping, interrupt/tasklet processing, queue utilization accounting, and adapter recovery escalation on transport failures.
- Important symbols/configuration: module param `datarouter` controls multibuffer/data-router enablement; request-queue rescans use `ZFCP_QDIO_REQUEST_RESCAN_MSECS` and `ZFCP_QDIO_REQUEST_SCAN_MSECS`.
- Important flow: `zfcp_qdio_open()` establishes and activates QDIO, configures queue capabilities, seeds the response queue, and marks `ZFCP_STATUS_ADAPTER_QDIOUP`; `zfcp_qdio_send()` accounts, decrements free SBALs, submits to the output queue, and schedules completion polling; response completions go through `zfcp_qdio_int_resp()` into `zfcp_fsf_reqid_check()`.
- Dependencies: depends on `zfcp_ext.h` and `zfcp_qdio.h`, but behavior is tightly coupled to ERP and FSF: QDIO errors call `zfcp_qdio_handler_error()`, which triggers adapter shutdown or reopen, and FSF request creation assumes QDIO queue ownership rules from this layer.
- Integration role: this is the low-level transport shim between zfcp request objects and the s390 QDIO infrastructure; everything above it assumes correct SBAL chaining, queue fill accounting, and safe teardown.
- Risks: correctness hinges on exact synchronization between `req_q_lock`, tasklets, the request timer, and `req_q_free`; `zfcp_qdio_sbal_get()` may sleep and is only valid from process context while holding the request-queue lock; response-path multibuffer error tracing reconstructs payload pointers from returned SBALs, so count/index math must stay exact.
- Study notes: read together with `zfcp_qdio.h` inline helpers; most “real” logic here is queue lifecycle and error handling, while the header explains how requests are physically laid out into SBALs.
