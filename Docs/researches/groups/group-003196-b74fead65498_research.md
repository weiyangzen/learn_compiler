## `sources/bpf-next/drivers/scsi/elx/efct/efct_hw.c`
Purpose: core EFCT hardware/firmware interface for Broadcom FC adapters. It owns SLI4 mailbox commands, queue/event processing, HW IO object lifecycle, DMA-backed buffer setup, link events, stats queries, firmware writes, and reset/teardown.

Important symbols/configuration:
- `efct_hw_setup()` seeds `struct efct_hw`: mempools, list heads, queue entry sizing, CPU/EQ sizing, `n_io`, `n_sgl`, link callback, dump size probe.
- `efct_hw_init()` is the operational bring-up path: `sli_init()`, queue creation/mapping, RX buffer allocation/posting, FCFI/MRQ registration, request-tag pool, HW IO pool, loop-map DMA, queue arming, active-state transition.
- Mailbox path: `efct_hw_command()`, `efct_hw_command_process()`, `efct_hw_command_cancel()`, `efct_issue_mbox_rqst()`.
- IO lifecycle: `efct_hw_io_alloc()`, `efct_hw_io_free[_internal]()`, `efct_hw_io_abort()`, `efct_hw_wq_process_io()`, `efct_hw_wq_process_abort()`.
- Data path helpers: `efct_hw_io_init_sges()`, `efct_hw_io_add_sge()`, `efct_hw_io_send()`, `efct_hw_bls_send()`, `efct_els_hw_srrs_send()`, `efct_hw_send_frame()`.
- Event path: `efct_hw_cb_link()`, `__efct_read_topology_cb()`, `efct_hw_eq_process()`, `efct_hw_cq_process()`, `efct_hw_wq_process()`, `efct_hw_xabt_process()`.
- Stats/admin: `efct_hw_get_link_stats()`, `efct_hw_get_host_stats()`, `efct_hw_firmware_write()`, `efct_hw_port_control()`, `efct_hw_reset()`, `efct_hw_teardown()`.

Dependencies:
- Strongly coupled to `sli4.h` command builders/parsers (`sli_*`) and Linux DMA/mempool/list/lock primitives.
- Calls upward into discovery/transport code via `efc_domain_cb()`, `efc_dispatch_frame()`-adjacent flows, and LIO/scsi-facing code through callbacks.
- Uses queue constructors from `efct_hw_queues.c` and unsolicited RX processing from `efct_unsol.c`.

Integration role:
- This is the adapter execution engine beneath target/initiator logic. All higher-level SCSI/FCP work eventually becomes WQEs, mailbox commands, or RX buffer reposts here.

Risks:
- Many allocation-error paths leak partially initialized state unless later teardown is guaranteed; e.g. `efct_hw_setup_io()` and `efct_hw_rx_buffer_alloc()` have partial-failure cleanup gaps.
- Concurrency is subtle: mailbox pending/head lists, `abort_in_progress`, `xbusy`, and WQ pending/abort-requeue logic depend on precise lock/refcount ordering.
- `efct_hw_io_lookup()` assumes XRIs map densely into `hw->io[]`; bad firmware/resource assumptions would index unsafely.
- Some callbacks ignore or collapse detailed failure modes; several async helpers always return `-EIO` externally.

Study notes:
- Read in order: setup/init, queue event loop, HW IO lifecycle, abort path, teardown/reset.
- Track three resource namespaces separately: mailbox command contexts, request tags, and XRIs/HW IOs.
- The code distinguishes exchange ownership with `xbusy` and uses XABT completion to defer free when firmware still owns the exchange.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_hw.h`
Purpose: public hardware-layer definitions for EFCT. It declares sizing constants, queue/IO structs, state enums, callback types, and the exported hardware API.

Important symbols/configuration:
- Device constants: `EFCT_VENDOR_ID`, `EFCT_DEVICE_LANCER_G6/G7`.
- Queue sizing/tuning: `EFCT_HW_RQ_*`, `EFCT_HW_MAX_*`, `EFCT_HW_WQEC_SET_COUNT`, `EFCT_HW_EQ_DEPTH`, `EFCT_HW_MQ_DEPTH`.
- Core enums: `efct_cmd_opts`, `efct_hw_reset`, `efct_hw_io_type`, `efct_hw_io_state`, `efct_hw_port`, `efct_hw_state`.
- Central structs:
  - `struct efct_hw`: adapter-global state, queue arrays, hashes, DMA areas, IO pools, stats, link state.
  - `struct efct_hw_io`: per-XRI object with refcount, WQE buffer, SGL state, callbacks, abort bookkeeping.
  - `struct hw_eq/cq/mq/wq/rq`: software wrappers around SLI4 queues.
  - `struct reqtag_pool` and `struct hw_wq_callback`: request tag indirection for WQ completions.
- Exported API covers setup/init/reset/teardown, queue processing, IO alloc/send/abort, RX sequence free, stats, send-frame, and BLS/ELS/CT helpers.

Dependencies:
- Pulls in `../libefc_sli/sli4.h`, so most ABI-visible types are shaped by the SLI4 library.
- Forward declarations for `struct efct`, `struct efc`, queue wrappers, and Linux kernel primitives.

Integration role:
- Defines the contract consumed by queue management, unsolicited frame handling, SCSI transport, and xport/device setup.

Risks:
- Large shared structs make cross-file invariants implicit; many fields are mutated from multiple source files.
- Header exposes internal lifecycle helpers like `efct_hw_io_free_internal()`, increasing coupling.
- Typo-like names (`EFCT_HW_HOSY_STAT_RX_P_BSY_COUNT`) signal API rough edges and potential maintenance confusion.

Study notes:
- `struct efct_hw` and `struct efct_hw_io` are the key maps for understanding the rest of subset A.
- The queue wrappers model topology: `EQ -> CQ -> {MQ,WQ,RQ}`; `hw_rq_lookup[]` bridges raw RQ indices back to logical `hw_rq`.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_hw_queues.c`
Purpose: constructs and tears down the SLI queue topology, maps WQs to CPUs/interrupt vectors, and manages RQ-pair RX tracking/reposting.

Important symbols/configuration:
- `efct_hw_init_queues()` builds one EQ/WQ/CQ per configured vector, one MQ on vector 0, then a CQ set plus matching RQ set for MRQ operation.
- Constructors: `efct_hw_new_eq/cq/cq_set/mq/wq/rq_set()`.
- Destructors: `efct_hw_del_eq/cq/mq/wq/rq()`, `efct_hw_queue_teardown()`.
- CPU affinity: `efct_hw_map_wq_cpu()` uses `pci_irq_get_affinity()` to bind CPUs to `hw_wq[]`.
- RX path helpers:
  - `efct_hw_rqpair_process_rq()` parses RCQEs, pulls tracked `efc_hw_sequence`, fills lengths/fcfi, then calls `efct_unsolicited_cb()`.
  - `efct_hw_rqpair_put()`/`efct_hw_rqpair_sequence_free()` repost paired header/payload buffers and update `rq_tracker`.

Dependencies:
- Uses SLI queue alloc APIs (`sli_queue_alloc`, `sli_cq_alloc_set`, `sli_fc_rq_set_alloc`, `sli_rq_write`).
- Hands completed sequences to `efct_unsol.c`.
- Relies on `hw->config` and arrays defined in `efct_hw.h`.

Integration role:
- This file is the bridge between abstract queue counts in `efct_hw` and concrete SLI resources, plus the ingress path for unsolicited FCP/BLS frames.

Risks:
- `efct_hw_rqpair_process_rq()` returns `-EIO` on several RQ async statuses after partial recovery; callers need to tolerate that.
- RQ tracker correctness depends on matched header/payload queue indices; corruption here misroutes frames.
- Cleanup on partial queue-set allocation is coarse and depends on higher-level teardown.

Study notes:
- Understand the distinction between logical `hw_rq` objects and the two raw SLI queues (`hdr`, `data`) each one owns.
- The CQ set plus MRQ setup is what enables parallel RX scaling across EQs.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_io.c`
Purpose: allocates and recycles higher-level `struct efct_io` objects, separate from low-level `struct efct_hw_io`, and supports lookup of active target IOs by FC exchange IDs.

Important symbols/configuration:
- `struct efct_io_pool`: fixed pool of `EFCT_NUM_SCSI_IOS` pointers plus freelist and lock.
- `efct_io_pool_create()` allocates each `efct_io`, per-IO response DMA buffer, and software SGL array.
- `efct_io_pool_io_alloc()` resets most request-visible state and bumps xport allocation counters.
- `efct_io_pool_io_free()` returns object to freelist and frees associated HW IO if present.
- `efct_io_find_tgt_io()` walks a node’s `active_ios` to find a matching target command by `ox_id`/`rx_id`.

Dependencies:
- Uses `efct_hw_io_free()` for hardware cleanup.
- Depends on `struct efct_io` from `efct_io.h` and node/xport structures defined elsewhere.

Integration role:
- Sits between protocol-layer command objects and finite hardware XRIs. Higher layers allocate `efct_io`; dispatch code later binds an `efct_hw_io`.

Risks:
- `efct_io_pool_free()` frees SGL/response DMA but does not `kfree(io)` for each object visible in this file; either intentional elsewhere or a leak.
- Fixed pool size `8192` may be high in memory footprint and static even if hardware `n_io` is lower.
- Freelist operations are safe, but per-IO lifetime also depends on node list/refcount correctness outside this file.

Study notes:
- Distinguish pool allocation from active command lifetime: pool owns memory, refcounts govern in-flight use.
- `efct_io_find_tgt_io()` is central to ABTS/TMF lookup.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_io.h`
Purpose: defines the software IO object used by target/initiator logic, plus pool APIs and logging helpers.

Important symbols/configuration:
- Constants: `SCSI_CMD_BUF_LENGTH`, `SCSI_RSP_BUF_LENGTH`, `EFCT_NUM_SCSI_IOS`.
- `enum efct_io_type` distinguishes regular FCP IO, ELS/CT/BLS response, and abort objects.
- `struct efct_io` is the main protocol-layer state holder: node linkage, refcount, task tags, software SGL, target private state, HW binding (`hio`), callbacks, TMF data, response buffer, timeout, CS_CTL, and app id.
- `struct efct_io_cb_arg` is a tiny callback result wrapper.

Dependencies:
- Includes `efct_lio.h`, so target/LIO-private types are embedded in the generic IO object.
- Also references `union efct_hw_io_param_u` and `enum efct_hw_io_type` from the hardware layer.

Integration role:
- This is the shared IO state passed across unsolicited frame parsing, LIO target execution, SCSI data movement, and hardware dispatch.

Risks:
- Very broad struct with mixed ownership concerns; bugs can arise from stale fields across pool reuse if reset is incomplete.
- Tight inclusion on `efct_lio.h` increases layering coupling between generic IO state and target backend specifics.

Study notes:
- The most important split is `io_type` versus `hio_type`: software intent versus concrete hardware WQE type.
- `cmd_tgt`, `cmd_ini`, `seq_init`, `send_abts`, and the callback trio (`scsi_tgt_cb`, `abort_cb`, `bls_cb`) drive many state transitions.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_lio.c`
Purpose: Linux LIO target fabric integration for EFCT, including configfs WWN/TPG management, session create/destroy, command/TMF plumbing, SG mapping, and command completion handoff.

Important symbols/configuration:
- `lio_wq`: ordered workqueue serializing session create/delete interactions with LIO.
- WWN parsing/formatting helpers: `efct_format_wwn()`, `efct_lio_parse_wwn()`, `efct_lio_parse_npiv_wwn()`.
- Configfs enable handlers for physical and NPIV TPGs: `efct_lio_tpg_enable_store()`, `efct_lio_npiv_tpg_enable_store()`.
- Target-core fabric ops tables: `efct_lio_ops`, `efct_lio_npiv_ops`.
- Session lifecycle: `efct_scsi_new_initiator()`, `efct_lio_setup_session()`, `efct_scsi_del_initiator()`, `efct_lio_remove_session()`, `efct_session_cb()`.
- Command data path:
  - `efct_scsi_recv_cmd()` initializes `se_cmd` and submits into target core.
  - `efct_lio_write_pending()`, `efct_lio_queue_data_in()`, `efct_lio_datamove_done()`, `efct_lio_send_resp()`, `efct_lio_queue_status()`.
- TMF path: `efct_scsi_recv_tmf()`, `efct_lio_queue_tm_rsp()`, `efct_lio_tmf_done()`.

Dependencies:
- Heavy dependency on Linux target core (`target_*`, `core_tpg_register`, configfs attributes).
- Calls EFCT SCSI wrappers (`efct_scsi_send_resp`, `efct_scsi_send_rd_data`, `efct_scsi_recv_wr_data`, `efct_scsi_tgt_abort_io`).
- Uses FC vport helpers for NPIV (`fc_vport_create`, `fc_vport_terminate`).

Integration role:
- Adapts incoming EFCT FCP commands/TMFs to LIO’s `se_cmd`/`se_session` model and exposes the adapter as a target fabric named `efct` / `efct_npiv`.

Risks:
- Session workqueue serialization helps, but state spans workqueue, EFC node callbacks, and configfs operations.
- Several failure paths free or return early after partial target-core setup; these are easy places for leaks or stale node/session pointers.
- Data-path direction naming is confusing (`DMA_TO_DEVICE` used for initiator writes to target) and must be interpreted in kernel DMA semantics, not FC wording.

Study notes:
- Read together with `efct_lio.h` for states and container structs.
- The command flow is: unsolicited FCP cmd -> `efct_scsi_recv_cmd()` -> target-core callbacks -> `queue_data_in`/`write_pending`/`queue_status` -> EFCT SCSI helpers.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_lio.h`
Purpose: LIO-target-specific type definitions, state bits, debug macros, and top-level init/exit prototypes.

Important symbols/configuration:
- Debug/state macros: `efct_lio_io_printf`, `efct_lio_tmfio_printf`, `efct_set_lio_io_state`.
- `struct efct_scsi_tgt`: target-device-global state, high-watermark accounting, nport/tpg pointers, vport list, and WWNN.
- `struct efct_node`: target-side per-initiator/session wrapper with `se_session`, FC identifiers, active IO list, and refcount.
- `struct efct_scsi_tgt_io`: target-private per-command extension containing `se_cmd`, sense buffer, DMA direction, TMF metadata, segment mapping progress, error state, and response flags.
- Configfs/fabric objects: `efct_lio_vport`, `efct_lio_nport`, `efct_lio_tpg`, `efct_lio_nacl`, `efct_lio_vport_list_t`.
- Bitmask state values `EFCT_LIO_STATE_*` trace command progression through LIO and SCSI completion stages.

Dependencies:
- Includes `efct_scsi.h` and target-core headers; embedded types link LIO, generic IO, and FC transport layers.

Integration role:
- Provides the glue data model shared by `efct_lio.c`, `efct_scsi.c`, and unsolicited command handling.

Risks:
- State is tracked as ORed bits, not a linear enum, so ordering/invariant bugs are easy to hide.
- `struct efct_node` lifetime is sensitive because it is referenced from xarray lookup, session callbacks, and active IOs.

Study notes:
- `efct_scsi_tgt_io` is effectively the LIO shadow of `struct efct_io`; examine both together.
- The watermark fields in `struct efct_scsi_tgt` explain later task-set-full behavior.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_scsi.c`
Purpose: target-side SCSI/FCP execution layer sitting between unsolicited frame parsing/LIO logic and the hardware WQE layer. It owns command dispatch, pending-queue arbitration, SGL construction, FCP response formatting, BLS/TMF responses, and IO completion translation.

Important symbols/configuration:
- `efct_scsi_io_alloc()/free()` bind `efct_io` objects to nodes and maintain active-IO lists.
- `efct_target_io_cb()` translates WCQE status/ext-status into `enum efct_scsi_io_status`, handles auto-response completion flags, and calls saved target callback.
- `efct_scsi_io_dispatch()`, `efct_scsi_io_dispatch_abort()`, `efct_scsi_check_pending()`, `efct_scsi_dispatch_pending()` manage ordering when hardware XRIs are scarce.
- `efct_scsi_xfer_data()` prepares `iparam.fcp_tgt`, residual handling, WQ steering, auto-good-response policy, and statistics before dispatch.
- Public send helpers: `efct_scsi_send_rd_data()`, `efct_scsi_recv_wr_data()`, `efct_scsi_send_resp()`, `efct_scsi_send_tmf_resp()`.
- Abort/BLS helpers: `efct_scsi_tgt_abort_io()`, `efct_target_abort_cb()`, `efct_target_send_bls_resp()`, `efct_bls_send_rjt()`.

Dependencies:
- Uses `efct_hw_io_*` send/abort primitives and WQE builders through `efct_hw.c`.
- Higher-level callbacks come from LIO target code and unsolicited TMF/BLS handling.
- Updates xport FCP statistics stored in `struct efct_xport`.

Integration role:
- Central execution router for target IOs: it decides when an `efct_io` gets a scarce `efct_hw_io`, formats hardware parameters, and normalizes completion semantics back upward.

Risks:
- Pending-queue recursion and abort ordering are subtle; correctness depends on `io_pending_recursing`, list discipline, and async fallback callback via mailbox NOP.
- Residual trimming mutates the caller’s SGL lengths in place for overruns.
- `enable_tsend_auto_resp()` and `enable_treceive_auto_resp()` are compile-time macros, so response behavior is hard-coded here.

Study notes:
- Distinguish “software IO pending because no HW IO” from “hardware WQ pending because no WQ slot”; both queues exist.
- The abort path is special because it usually dispatches without allocating a new HW IO.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_scsi.h`
Purpose: public SCSI/FCP-facing API and constants for the EFCT target/initiator transport layer.

Important symbols/configuration:
- Command flags: `EFCT_SCSI_CMD_*` for direction/task attribute and first-burst error state.
- Data/response flags: `EFCT_SCSI_LAST_DATAPHASE`, `EFCT_SCSI_NO_AUTO_RESPONSE`, `EFCT_SCSI_LOW_LATENCY`, WQ steering/class masks.
- `struct efct_scsi_cmd_resp` models synthesized FCP response metadata including residuals and sense.
- `enum efct_scsi_io_status` is the normalized completion vocabulary used by upper layers.
- TMF enums: `efct_scsi_tmf_cmd`, `efct_scsi_tmf_resp`.
- `struct efct_scsi_sgl` is the software scatterlist entry format passed into hardware-SGL builders.
- Declares all exported target functions from `efct_scsi.c` and FC transport/vport helpers from `efct_xport.c`.

Dependencies:
- Includes SCSI host and FC transport headers; this is the public interface crossing into storage core and transport code.

Integration role:
- Serves as the protocol-level contract between unsolicited-frame logic, LIO target integration, xport registration, and the low-level hardware dispatch layer.

Risks:
- `EFCT_SCSI_WQ_CLASS(x)` looks suspicious: it masks before shifting instead of masking raw class value then shifting into place.
- API surface mixes target, transport, and vport helpers, reflecting broad cross-subsystem coupling.

Study notes:
- The flag namespace is important when reading `efct_unsol.c`, `efct_lio.c`, and `efct_scsi.c`.
- `enum efct_scsi_io_status` is the key translation layer from WCQE-local errors to storage-core-visible semantics.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_unsol.c`
Purpose: handles unsolicited receive sequences from the hardware RX path, dispatching FCP commands, TMFs, and ABTS/BLS traffic either to the target stack or to discovery.

Important symbols/configuration:
- `efct_unsolicited_cb()` is the entrypoint from RX queue processing. It first tries target/FCP dispatch, then falls back to `efc_dispatch_frame()` for discovery/libefc handling.
- `efct_dispatch_frame()` examines FC header type and routes FCP to `efct_dispatch_fcp_cmd()` or BLS ABTS to `efct_node_recv_abts_frame()`.
- `efct_node_find()` looks up active target nodes via `efct->lookup` xarray keyed by `(port_fc_id,node_fc_id)`.
- FCP command path:
  - `efct_validate_fcp_cmd()`
  - `efct_populate_io_fcp_cmd()`
  - `efct_get_flags_fcp_cmd()`
  - `efct_dispatch_fcp_cmd()`
- TMF path: `efct_dispatch_unsol_tmf()`.
- ABTS path: `efct_process_abts()`, `efct_node_recv_abts_frame()`.
- `efct_sframe_common_send()` and helpers synthesize FC frames using `efct_hw_send_frame()` for task-set-full/busy and FCP response cases when no normal IO is available.

Dependencies:
- Consumes RX `efc_hw_sequence` objects from `efct_hw_queues.c`.
- Uses target-side lookup/session state from `efct_lio.h` / `efct_scsi.c`.
- Falls back to discovery library via `efc_dispatch_frame()`.

Integration role:
- This is the ingress classifier for frames arriving from firmware. It decides whether a frame belongs to target execution or discovery/control handling.

Risks:
- Some error paths return without freeing or reposting the RX sequence in-file; this depends on caller/fallback behavior being correct.
- xarray lookup happens before backend notification; comments note shutdown races.
- ABTS handling manufactures TMF/BLS responses and depends on target IO lookup/refcount timing.

Study notes:
- Follow frame ownership carefully: RX sequence is typically freed/reposted after dispatch, but some special send-frame paths retain it until completion callback.
- Task-set-full/busy is generated with SEND_FRAME when no `efct_io` can be allocated.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_unsol.h`
Purpose: minimal header declaring unsolicited frame entrypoints.

Important symbols/configuration:
- Exports `efct_unsolicited_cb()`, `efct_dispatch_fcp_cmd()`, `efct_node_recv_abts_frame()`.

Dependencies:
- Implicitly depends on `struct efc_hw_sequence` and target node definitions from other headers.

Integration role:
- Lets hardware RX code and other transport logic call into the unsolicited-frame dispatcher without exposing implementation details.

Risks:
- Header guard name `__OSC_UNSOL_H__` does not match file prefix; harmless but inconsistent.
- Very thin interface means most semantics are only documented in implementation.

Study notes:
- Use together with `efct_hw_queues.c` and `efct_unsol.c`; this header alone carries almost no behavioral information.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_xport.c`
Purpose: top-level xport/device orchestration for EFCT. It binds hardware bring-up/teardown, IO pool creation, FC transport registration, SCSI host/vport creation, periodic stats collection, debugfs, and online/offline/shutdown controls.

Important symbols/configuration:
- `efct_xport_attach()` performs `efct_hw_setup()`, parses frame filters, creates the software IO pool.
- `efct_xport_initialize()` initializes pending-IO bookkeeping, calls `efct_hw_init()`, target init (`efct_scsi_tgt_new_device()`), initiator host init (`efct_scsi_new_device()`), starts periodic stats timer, and creates debugfs.
- Status/statistics:
  - `efct_xport_status()` exposes configured link state, operational port status, speed, stats snapshot, and stats reset.
  - Timer callbacks periodically refresh `xport->fc_xport_stats` via async mailbox commands.
- SCSI/FC transport setup:
  - `efct_scsi_new_device()`, `efct_scsi_del_device()`
  - `efct_scsi_reg_fc_transport()`, `efct_scsi_release_fc_transport()`
  - vport helpers `efct_scsi_new_vport()`, `efct_scsi_del_vport()`, `efct_vport_create/delete/disable()`
  - FC attribute getters `efct_get_host_*`, `efct_get_stats()`, `efct_reset_stats()`, `efct_issue_lip()`
- Operational control: `efct_xport_control()` handles port online/offline, orderly shutdown, and requested WWNN/WWPN overrides.
- Debugfs: `efct_xport_init_debugfs()`, `efct_xport_delete_debugfs()`.

Dependencies:
- Calls nearly every other layer in subset A: hardware init/teardown, IO pool, target init, SCSI host registration, FC transport, domain callbacks.
- Uses Linux FC transport and SCSI midlayer APIs extensively.

Integration role:
- This file is the subsystem entrypoint tying the adapter into the kernel storage stack and into higher-level EFCT control/state transitions.

Risks:
- `efct_xport_initialize()` has multi-stage init; failures after partial success depend on later labels for cleanup and may still leave timer/debugfs/host state gaps.
- `efct_scsi_new_device()` sets `shost->sg_tablesize` from `sli_get_max_sgl()` rather than the reduced preregistered usable count seen elsewhere.
- Stats timer reinitializes `timer_setup()` every cycle; functional, but unusual.
- Online/offline/shutdown correctness depends on domain-free callback ordering and firmware reset state.

Study notes:
- Read as the lifecycle wrapper around `efct_hw.c`.
- The FC transport function tables show what sysfs/transport attributes the driver actively supports versus what it leaves static/null.
