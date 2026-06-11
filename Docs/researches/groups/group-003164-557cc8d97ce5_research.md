## `sources/bpf-next/drivers/s390/scsi/zfcp_dbf.h`
- Purpose: declares the zfcp debug-feature record formats and small inline helpers that decide when and how HBA/SCSI/ERP/SAN events are traced.
- Important symbols/configuration: fixed tag width `ZFCP_DBF_TAG_LEN == 7`; invalid sentinels for WWPN/LUN; packed record types `zfcp_dbf_rec`, `zfcp_dbf_san`, `zfcp_dbf_hba`, `zfcp_dbf_scsi`, `zfcp_dbf_pay`; central per-adapter trace object `struct zfcp_dbf`.
- Dependencies: depends on FC/FCP wire structs from `<scsi/fc/fc_fcp.h>` and on driver state/types from `zfcp_ext.h`, `zfcp_fsf.h`, `zfcp_def.h`; inline helpers call externally implemented trace writers such as `zfcp_dbf_hba_fsf_res()` and `zfcp_dbf_scsi_common()`.
- Integration role: this header is the trace ABI for the rest of the driver; ERP, FSF completion, task management, and SAN/ELS paths encode their state into these packed buffers before `zfcp_dbf.c` publishes them.
- Risks: packed layouts make field width/comments effectively ABI-sensitive; `zfcp_dbf_hba_fsf_resp_suppress()` intentionally down-levels benign FCP residual-underrun responses, so “missing” traces can be by design; `_zfcp_dbf_scsi()` retrieves the adapter through `hostdata[0]`, so trace helpers assume SCSI host wiring is already initialized.
- Study notes: the inline classification in `zfcp_dbf_hba_fsf_response()` is a useful map of FSF completion severity (`fs_rerr`, `fs_perr`, `fs_ferr`, `fs_open`, `fs_qtcb`, `fs_norm`); to understand actual formatting and debug areas, the companion implementation is `zfcp_dbf.c`, not shown here.

## `sources/bpf-next/drivers/s390/scsi/zfcp_def.h`
- Purpose: defines the driver’s shared state model: status-bit namespaces, ERP action enums, adapter/port/LUN/request structures, and a few core inline helpers.
- Important symbols/configuration: `ZFCP_COMMON_FLAGS` marks status bits propagated across adapter/port/LUN; common bits like `RUNNING`, `ERP_FAILED`, `UNBLOCKED`, `OPEN`, `ERP_INUSE` drive most recovery logic; `enum zfcp_erp_act_type` and `enum zfcp_erp_steps` are explicitly width-constrained for DBF record fields.
- Important structs: `zfcp_adapter` is the main object aggregating CCW device, QDIO, port list, ERP queues/thread, diagnostics, workqueue, stats, and mempools; `zfcp_port`, `zfcp_unit`, and `zfcp_scsi_dev` split configured target identity from live SCSI-device state; `zfcp_fsf_req` is the async command object used by FSF/QDIO.
- Dependencies: pulls in Linux block/SCSI/FC/ccw/debug headers plus local transport layers `zfcp_fsf.h`, `zfcp_fc.h`, `zfcp_qdio.h`; many later modules include this as the common vocabulary.
- Integration role: every major subsystem keys off these fields, especially `atomic_t status`, `erp_action`, `req_list`, `pool`, and `dbf`; `sdev_to_zfcp()` and `zfcp_scsi_dev_lun()` are the main adapters between SCSI midlayer objects and zfcp state.
- Risks: the same status word mixes lifecycle, link, accessibility, and ERP ownership; correctness depends on all modules respecting propagation rules and `ERP_INUSE`; adapter members like `scsi_host` and `diagnostics` are nullable during bring-up/teardown, which many call sites must guard.
- Study notes: this file is the best entry point for understanding the object graph and which fields are control-plane (`erp_*`, `events`, `scan_work`) versus data-path (`qdio`, `fsf_req_seq_no`, `pool`).

## `sources/bpf-next/drivers/s390/scsi/zfcp_diag.c`
- Purpose: implements a small cached-diagnostics layer for per-adapter port/config exchange data, with freshness checks and serialized on-demand refresh.
- Important symbols/configuration: `zfcp_diag_adapter_setup()` allocates `adapter->diagnostics` and initializes both cache headers with `max_age = 5s`; `zfcp_diag_update_xdata()` updates a cache atomically and rejects stale-in-time writes; `zfcp_diag_update_buffer_limited()` is the public rate-limited refresh entry.
- Dependencies: depends on `zfcp_diag.h` data definitions, `zfcp_def.h` for `zfcp_adapter`, and synchronous FSF helpers `zfcp_fsf_exchange_port_data_sync()` / `zfcp_fsf_exchange_config_data_sync()` for data collection.
- Integration role: bridges synchronous readers and asynchronous FSF handlers: callers request a fresh cache, while actual successful exchange handlers in `zfcp_fsf.c` populate the stored data via `zfcp_diag_update_xdata()`.
- Risks: the refresh path intentionally drops `hdr->access_lock` around `buffer_update()` because the FSF exchange sleeps; callers must tolerate `-EAGAIN` as “another thread updated/won the race” and `-EINTR` if the interruptible wait was interrupted.
- Study notes: freshness is based on `jiffies_to_msecs(now - hdr->timestamp) < diag->max_age`; the special-case first timestamp initialization guarantees the first access forces a refresh.

## `sources/bpf-next/drivers/s390/scsi/zfcp_diag.h`
- Purpose: declares the diagnostics cache structures and the small API used to maintain and refresh them.
- Important symbols/configuration: `struct zfcp_diag_header` wraps a spinlock, `updating`/`incomplete` bitfields, a jiffies timestamp, and an untyped backing buffer; `struct zfcp_diag_adapter` currently caches `fsf_qtcb_bottom_port` and `fsf_qtcb_bottom_config`.
- Dependencies: includes `zfcp_fsf.h` for the cached QTCB-bottom types and `zfcp_def.h` for adapter access; its APIs are implemented in `zfcp_diag.c`.
- Integration role: gives the rest of the driver a stable place to store the most recent Exchange Config Data and Exchange Port Data without reissuing those commands on every consumer access.
- Risks: the cache buffers are raw FSF layout copies, so any consumer must interpret them according to the exact definitions in `zfcp_fsf.h`; `buffer` is typeless and sized separately, so misuse outside these known wrappers would be easy.
- Study notes: `zfcp_diag_support_sfp()` is a thin feature-flag test (`FSF_FEATURE_REPORT_SFP_DATA`) and indicates this cache is also part of hardware-reporting/sysfs style functionality, not just ERP.

## `sources/bpf-next/drivers/s390/scsi/zfcp_erp.c`
- Purpose: implements the driver’s error recovery engine: enqueueing, dependency escalation, retry limits, asynchronous execution, and success/failure follow-up for adapter/port/LUN recovery.
- Important symbols/configuration: `ZFCP_MAX_ERPS == 3` caps retries before an object is marked `ERP_FAILED`; local ERP-only flags (`TIMEDOUT`, `CLOSE_ONLY`, `DISMISSED`, `LOWMEM`, `NO_REF`) refine behavior beyond the common status bits; the ready/running lists on `zfcp_adapter` are the ERP scheduler queues.
- Important flow: `zfcp_erp_action_enqueue()` computes the required action from the requested one, rejects impossible/redundant work, sets `ERP_PENDING`, and traces it; `zfcp_erp_thread()` drains `erp_ready_head`; `zfcp_erp_strategy()` moves one action through close/open state machines and handles memory pressure, dismissals, timeouts, retries, follow-up child recovery, and cleanup.
- Dependencies: tightly coupled to `zfcp_def.h` state, `zfcp_ext.h` exports, `zfcp_reqlist` for in-flight FSF lookup, `zfcp_diag.h` indirectly via adapter bring-up, and many external helpers (`zfcp_fsf_*`, `zfcp_fc_*`, `zfcp_scsi_*`, DBF tracing).
- Integration role: this is the control-plane coordinator. FSF handlers signal ERP via `zfcp_erp_notify()`, QDIO/FSF errors trigger reopen/shutdown helpers, and FC discovery/revalidation work items eventually feed back into ERP reopen paths.
- Risks: concurrency is nontrivial across `erp_lock`, `port_list_lock`, SCSI `host_lock`, request-list lock, timers, and refcounted device lifetimes; state changes during a running ERP can cause follow-up reopen actions (`ersscg*` paths); `NO_REF` is a deliberate escape hatch for shutdown of deleting SCSI devices and must only be used when the caller waits for completion.
- Study notes: the strategy helpers are easiest read by object level: adapter (`*_strategy_open/close`), forced port, normal port, LUN; DBF tags such as `ersfs_*`, `ersff_*`, `ersscg*`, `ertru_*` are a compact breadcrumb trail for replaying recovery decisions.

## `sources/bpf-next/drivers/s390/scsi/zfcp_ext.h`
- Purpose: central declaration hub for cross-file functions and globals, effectively the driver’s internal module interface.
- Important symbols/configuration: exports are grouped by implementation unit (`zfcp_aux.c`, `zfcp_erp.c`, `zfcp_fc.c`, `zfcp_fsf.c`, `zfcp_qdio.c`, `zfcp_scsi.c`, `zfcp_sysfs.c`, `zfcp_unit.c`); also exposes shared globals like `zfcp_fc_req_cache`, `zfcp_fsf_qtcb_cache`, and `zfcp_scsi_transport_template`.
- Dependencies: includes `zfcp_def.h` and `zfcp_fc.h`, so it sits above core type definitions and below per-module implementations.
- Integration role: serves as an index of subsystem boundaries and who calls whom; for this subset it makes the layering visible: ERP calls FSF/FC/SCSI helpers, FSF calls ERP/FC/QDIO helpers, FC calls ERP/FSF, and QDIO completion feeds FSF.
- Risks: coupling is high and mostly compile-time/global; there is little abstraction beyond C function boundaries, so behavioral contracts are encoded in comments and call patterns rather than types.
- Study notes: this header is the quickest way to find the implementation file behind an inline call site or trace helper mentioned elsewhere in the subset.

## `sources/bpf-next/drivers/s390/scsi/zfcp_fc.c`
- Purpose: handles Fibre Channel control-plane work above raw FSF transport: event posting, generic-services/WKA management, remote-port discovery, ELS processing, ADISC link testing, symbolic-name maintenance, and BSG CT/ELS passthrough.
- Important symbols/configuration: module params `no_auto_port_rescan`, `port_scan_backoff`, and `port_scan_ratelimit` control discovery behavior; `zfcp_fc_port_scan_time()` and `zfcp_fc_port_scan()` implement randomized rate-limited scans.
- Important flow: unsolicited incoming ELS from status-read buffers dispatch through `zfcp_fc_incoming_els()` to PLOGI/LOGO/RSCN handlers; normal discovery uses nameserver `GID_PN` and fabric scan `GPN_FT`; liveness testing uses ADISC via queued `test_link_work`; WKA ports (`ms/ts/ds/as`) are refcounted, opened on demand, and closed after a short delayed idle period.
- Dependencies: relies on `zfcp_ext.h` and `zfcp_fc.h`, plus SCSI FC transport/libfc APIs; sends actual CT/ELS traffic through `zfcp_fsf_send_ct()` and `zfcp_fsf_send_els()`, and feeds failures/successes back into ERP.
- Integration role: connects hardware-reported FC events and name-server lookups to zfcp object creation (`zfcp_port_enqueue()`), port reopen decisions, user-visible fc_transport events, and BSG userspace requests.
- Risks: a lot of async work depends on device refs being acquired/released correctly (`get_device()` around queued work and ADISC completion); `port->d_id` is intentionally zeroed before ADISC completes to force a fresh lookup on later recovery, which makes ordering subtle; GPN_FT scanning can create transient `NOESC` ports then later remove them if they never validate.
- Study notes: this file is best read in three clusters: WKA lifecycle, unsolicited-event handling, and discovery/link-test logic; the BSG path at the end shows how the driver exposes the same CT/ELS plumbing to userspace.

## `sources/bpf-next/drivers/s390/scsi/zfcp_fc.h`
- Purpose: defines FC-side request containers, WKA-port structures, sizing constants for CT/GPN_FT operations, and a few inline helpers for FCP command/response translation.
- Important symbols/configuration: `ZFCP_FC_CT_SIZE_PAGE`, `ZFCP_FC_GPN_FT_*`, and `ZFCP_FC_CTELS_TMO` size the nameserver exchanges; `struct zfcp_fc_req` is the all-in-one storage object reused for ADISC, GID_PN, GPN_FT, GSPN, and RSPN.
- Dependencies: uses FC ELS/FCP/NS wire types and `zfcp_fsf.h`; consumed heavily by `zfcp_fc.c` and indirectly by `zfcp_fsf.c`.
- Integration role: the inline helpers bridge SCSI/FCP semantics into wire-format IUs: `zfcp_fc_scsi_to_fcp()` builds an FCP command from a `scsi_cmnd`, `zfcp_fc_fcp_tm()` builds task-management commands, and `zfcp_fc_eval_fcp_rsp()` maps FCP response state back into SCSI result/sense/residual fields.
- Risks: `zfcp_fc_eval_fcp_rsp()` assumes the in-memory response buffer layout exactly matches `struct fcp_resp_with_ext` plus optional extension blocks; residual-underflow handling can convert a nominally good target status into `DID_ERROR` when Linux underflow expectations are violated.
- Study notes: this header complements `zfcp_fsf.h`: `zfcp_fsf.h` describes the adapter-facing QTCB, while this file describes higher-level FC protocol payloads that get embedded into those requests.

## `sources/bpf-next/drivers/s390/scsi/zfcp_fsf.c`
- Purpose: implements the adapter-facing FSF command layer: request allocation, QTCB construction, submission/completion, transport/protocol status handling, diagnostics exchanges, CT/ELS send paths, open/close of ports and LUNs, status-read processing, FCP I/O, and task management.
- Important symbols/configuration: software timeouts split into `ZFCP_FSF_SCSI_ER_TIMEOUT` and `ZFCP_FSF_REQUEST_TIMEOUT`; `fsf_qtcb_type[]` maps FSF commands to QTCB types; module param `ber_stop` controls whether excessive bit errors force shutdown or just warn.
- Important flow: `zfcp_fsf_req_create()` allocates `zfcp_fsf_req` plus optional `fsf_qtcb`; `zfcp_fsf_req_send()` inserts it into the request list and hands it to QDIO; `zfcp_fsf_req_complete()` removes timers, evaluates protocol/FSF status, calls the request-specific handler, notifies ERP if needed, and either frees or completes synchronous waiters.
- Dependencies: sits in the middle of almost everything: uses QDIO for transport, ERP for recovery decisions, FC helpers for ADISC/ELS/CT side effects, DBF for tracing, diagnostics for cache updates, and SCSI helpers for shost updates and DIF/DIX error mapping.
- Integration role: this is the hardware command engine for the driver. ERP state machines mostly decide *what* to do; `zfcp_fsf.c` performs it and translates adapter responses into status bits, SCSI completion state, link events, and diagnostic cache contents.
- Risks: async lifetime is critical and explicitly documented: after `zfcp_fsf_req_send()` on cleanup-owned async requests, touching `req` is unsafe; unknown response `req_id` in `zfcp_fsf_reqid_check()` is treated as fatal corruption and panics; many handlers set recovery state indirectly by mixing `req->status` flags with ERP reopen/shutdown calls.
- Additional visible risk: `FSF_FEATURE_MEASUREMENT_DATA` and `FSF_FEATURE_REQUEST_SFP_DATA` share the same bit value in `zfcp_fsf.h`, and this file tests both in different contexts; that may be intentional aliasing, but it is a notable point to verify against hardware specs.
- Study notes: a good reading order is status-read path, exchange-config/port handlers, open/close handlers, then FCP command path; the comments around QTCB payload setup and async completion are some of the most important behavioral documentation in the subset.

## `sources/bpf-next/drivers/s390/scsi/zfcp_fsf.h`
- Purpose: declares the FSF protocol contract between zfcp and the adapter: command IDs, status/protocol/status-qualifier codes, feature flags, packed QTCB layouts, status-read payloads, and the `zfcp_fsf_ct_els` helper wrapper.
- Important symbols/configuration: FSF command constants (`OPEN_PORT`, `OPEN_LUN`, `SEND_ELS`, `EXCHANGE_CONFIG_DATA`, etc.), protocol statuses (`FSF_PROT_*`), FSF statuses (`FSF_GOOD`, `FSF_PORT_BOXED`, `FSF_SECURITY_ERROR`, etc.), feature bits, and wire-struct sizes like `FSF_FCP_CMND_SIZE`, `FSF_FCP_RSP_SIZE`, `FSF_QTCB_LOG_SIZE`.
- Important structs: `fsf_qtcb_prefix`, `fsf_qtcb_header`, `fsf_qtcb_bottom_{io,support,config,port}`, and full `struct fsf_qtcb` define the packed command/response buffer layout; `fsf_status_read_buffer` models unsolicited status delivery; `zfcp_blk_drv_data` is the block-layer tracing payload.
- Dependencies: uses `<scsi/libfc.h>` and SCSI/FC types; included by nearly every other file in this subset.
- Integration role: this is the binary interface description that makes the rest of the driver meaningful; `zfcp_fsf.c` serializes/deserializes these layouts, `zfcp_diag.h` caches slices of them, and trace structures in `zfcp_dbf.h` embed some of them directly.
- Risks: everything is packed and hardware-facing, so field order/size is effectively ABI; misinterpreting endian conversion or status-qualifier meaning would cascade widely; feature-bit aliasing is visible here as well (`MEASUREMENT_DATA` and `REQUEST_SFP_DATA` both `0x00000200`).
- Study notes: reading this header side-by-side with `zfcp_fsf.c` is the fastest way to map each FSF handler to the exact part of the QTCB it consumes or produces.

## `sources/bpf-next/drivers/s390/scsi/zfcp_qdio.c`
- Purpose: manages QDIO queue setup, send-side SBAL bookkeeping, interrupt/tasklet processing, queue utilization accounting, and adapter recovery escalation on transport failures.
- Important symbols/configuration: module param `datarouter` controls multibuffer/data-router enablement; request-queue rescans use `ZFCP_QDIO_REQUEST_RESCAN_MSECS` and `ZFCP_QDIO_REQUEST_SCAN_MSECS`.
- Important flow: `zfcp_qdio_open()` establishes and activates QDIO, configures queue capabilities, seeds the response queue, and marks `ZFCP_STATUS_ADAPTER_QDIOUP`; `zfcp_qdio_send()` accounts, decrements free SBALs, submits to the output queue, and schedules completion polling; response completions go through `zfcp_qdio_int_resp()` into `zfcp_fsf_reqid_check()`.
- Dependencies: depends on `zfcp_ext.h` and `zfcp_qdio.h`, but behavior is tightly coupled to ERP and FSF: QDIO errors call `zfcp_qdio_handler_error()`, which triggers adapter shutdown or reopen, and FSF request creation assumes QDIO queue ownership rules from this layer.
- Integration role: this is the low-level transport shim between zfcp request objects and the s390 QDIO infrastructure; everything above it assumes correct SBAL chaining, queue fill accounting, and safe teardown.
- Risks: correctness hinges on exact synchronization between `req_q_lock`, tasklets, the request timer, and `req_q_free`; `zfcp_qdio_sbal_get()` may sleep and is only valid from process context while holding the request-queue lock; response-path multibuffer error tracing reconstructs payload pointers from returned SBALs, so count/index math must stay exact.
- Study notes: read together with `zfcp_qdio.h` inline helpers; most “real” logic here is queue lifecycle and error handling, while the header explains how requests are physically laid out into SBALs.

## `sources/bpf-next/drivers/s390/scsi/zfcp_qdio.h`
- Purpose: defines the QDIO runtime structures and the inline helper API for initializing, filling, limiting, chaining, and accounting request SBALs.
- Important symbols/configuration: `ZFCP_QDIO_MAX_SBALS_PER_REQ == 36` is the main upper bound for chained requests; `struct zfcp_qdio` holds queue memory, free-count state, locks, tasklets, timer, and queue capability limits; `struct zfcp_qdio_req` tracks per-request SBAL state.
- Dependencies: uses `<asm/qdio.h>` and interrupt infrastructure; included by `zfcp_def.h` and implemented against by `zfcp_qdio.c`.
- Integration role: these helpers are used throughout `zfcp_fsf.c` to map QTCBs and scatterlists into QDIO buffer elements, especially `zfcp_qdio_req_init()`, `zfcp_qdio_fill_next()`, `zfcp_qdio_set_sbale_last()`, `zfcp_qdio_sbals_from_sg()`, and the multibuffer helpers.
- Risks: the helpers encode subtle invariants, for example `zfcp_qdio_fill_next()` is only valid for single-SBAL requests, `zfcp_qdio_set_data_div()` writes into SBALE 0 metadata, and `sbal_limit` depends on the instantaneous `req_q_free` snapshot taken during request setup.
- Study notes: this header is the right place to understand the request memory layout before reading higher-level FSF send paths; the `req_id` in SBALE 0 and chained data segments after it explain how completion-side request lookup works.
