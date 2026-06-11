# Research: sources/bpf-next/drivers/s390/scsi/zfcp_fsf.c

Source group: `group-003164-557cc8d97ce5`
Grouped report: `Docs/researches/groups/group-003164-557cc8d97ce5_research.md`

## `sources/bpf-next/drivers/s390/scsi/zfcp_fsf.c`
- Purpose: implements the adapter-facing FSF command layer: request allocation, QTCB construction, submission/completion, transport/protocol status handling, diagnostics exchanges, CT/ELS send paths, open/close of ports and LUNs, status-read processing, FCP I/O, and task management.
- Important symbols/configuration: software timeouts split into `ZFCP_FSF_SCSI_ER_TIMEOUT` and `ZFCP_FSF_REQUEST_TIMEOUT`; `fsf_qtcb_type[]` maps FSF commands to QTCB types; module param `ber_stop` controls whether excessive bit errors force shutdown or just warn.
- Important flow: `zfcp_fsf_req_create()` allocates `zfcp_fsf_req` plus optional `fsf_qtcb`; `zfcp_fsf_req_send()` inserts it into the request list and hands it to QDIO; `zfcp_fsf_req_complete()` removes timers, evaluates protocol/FSF status, calls the request-specific handler, notifies ERP if needed, and either frees or completes synchronous waiters.
- Dependencies: sits in the middle of almost everything: uses QDIO for transport, ERP for recovery decisions, FC helpers for ADISC/ELS/CT side effects, DBF for tracing, diagnostics for cache updates, and SCSI helpers for shost updates and DIF/DIX error mapping.
- Integration role: this is the hardware command engine for the driver. ERP state machines mostly decide *what* to do; `zfcp_fsf.c` performs it and translates adapter responses into status bits, SCSI completion state, link events, and diagnostic cache contents.
- Risks: async lifetime is critical and explicitly documented: after `zfcp_fsf_req_send()` on cleanup-owned async requests, touching `req` is unsafe; unknown response `req_id` in `zfcp_fsf_reqid_check()` is treated as fatal corruption and panics; many handlers set recovery state indirectly by mixing `req->status` flags with ERP reopen/shutdown calls.
- Additional visible risk: `FSF_FEATURE_MEASUREMENT_DATA` and `FSF_FEATURE_REQUEST_SFP_DATA` share the same bit value in `zfcp_fsf.h`, and this file tests both in different contexts; that may be intentional aliasing, but it is a notable point to verify against hardware specs.
- Study notes: a good reading order is status-read path, exchange-config/port handlers, open/close handlers, then FCP command path; the comments around QTCB payload setup and async completion are some of the most important behavioral documentation in the subset.
