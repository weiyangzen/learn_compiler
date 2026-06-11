## `sources/bpf-next/drivers/s390/cio/device_fsm.c`
- Purpose: core CCW device finite-state machine for recognition, online/offline transitions, timeout handling, path verification triggers, and interrupt delivery policy.
- Important symbols: `ccw_device_timeout`, `ccw_device_set_timeout`, `ccw_device_recognition`, `ccw_device_online`, `ccw_device_offline`, `ccw_device_verify_done`, `ccw_device_kill_io`, and the global `dev_jumptable[NR_DEV_STATES][NR_DEV_EVENTS]`.
- Dependencies: tightly coupled to `ccw_device_private`/`io_subchannel_private` from `io_sch.h`, request helpers from `device_id.c`/`device_pgid.c`/status code, low-level CIO helpers like `cio_enable_subchannel`, `cio_update_schib`, `cio_cancel_halt_clear`, and driver callbacks (`notify`, `path_event`, `handler`).
- Integration role: this is the dispatch hub that translates hardware events (`NOTOPER`, interrupt, timeout, verify) into state-specific actions and cross-calls recognition, PGID verify, basic sense completion, and driver notification paths.
- Risks: many state transitions depend on packed flag bits (`donotify`, `doverify`, `fake_irb`, `pgroup`, `mpath`) and lock discipline around `cdev->ccwlock`; fake IRB queuing during verify and delayed verify after sense/interrupts are subtle and easy regression points.
- Study notes: read this with `io_sch.h` open for state/flag layout, then pair with `device_status.c` for IRB accumulation and `device_pgid.c`/`device_id.c` for the request-backed states referenced by `ccw_device_request_event`.

## `sources/bpf-next/drivers/s390/cio/device_id.c`
- Purpose: builds and runs SENSE ID recognition I/O and falls back to `diag210` on z/VM when direct recognition fails.
- Important symbols: `diag210_to_senseid`, `diag210_get_dev_info`, `snsid_init`, `snsid_check`, `snsid_callback`, `ccw_device_sense_id_start`; key constants are `SENSE_ID_RETRIES`, `SENSE_ID_TIMEOUT`, `SENSE_ID_MIN_LEN`, `SENSE_ID_BASIC_LEN`.
- Dependencies: uses `ccw_request` from `io_sch.h`, `senseid` DMA storage in `ccw_device_dma_area`, VM detection via `machine_is_vm()`, and completion callback into `ccw_device_sense_id_done()` in the FSM.
- Integration role: provides the recognition request implementation behind `DEV_STATE_SENSE_ID` and `DEV_STATE_DISCONNECTED_SENSE_ID`.
- Risks: the `diag210_to_senseid()` device-class mapping table is static and incomplete by construction; unknown VM tuples become `-ENODEV`. `snsid_check()` restarts on short/incomplete data, so request retry behavior matters for flaky hardware.
- Study notes: the request object is assembled manually: one `CCW_CMD_SENSE_ID`, path mask from `pam & opm`, a validation callback, then `ccw_request_start()`.

## `sources/bpf-next/drivers/s390/cio/device_ops.c`
- Purpose: exported public CCW device operations API: option toggles, start/halt/clear/resume, transport-mode start helpers, path/channel queries, and DMA helpers.
- Important symbols: `ccw_device_set_options_mask`, `ccw_device_start_timeout_key`, `ccw_device_clear`, `ccw_device_halt`, `ccw_device_resume`, `ccw_device_get_ciw`, `ccw_device_tm_start_timeout_key`, `ccw_device_dma_zalloc/free`.
- Dependencies: relies on device state from `ccw_device_private`, low-level CIO primitives (`cio_start_key`, `cio_clear`, `cio_halt`, `cio_tm_start_key`, `cio_resume`), path data in `subchannel`, and channel-path descriptors via CHP helpers.
- Integration role: this is the external driver-facing façade above the FSM; it enforces state preconditions and sometimes feeds the FSM with `DEV_EVENT_VERIFY` when path-related start failures occur.
- Risks: `fake_irb` queuing during verify can make start calls succeed logically without issuing I/O immediately; callers must understand that `0` can mean deferred completion. `ccw_device_tm_start_timeout_key()` treats non-`ONLINE` as `-EIO`, unlike some command-mode paths.
- Study notes: option bits are split between desired `options.*` and established `flags.*`; verify code later copies `options` into `flags`.

## `sources/bpf-next/drivers/s390/cio/device_pgid.c`
- Purpose: path verification and path-group management implementation, including SENSE/SET PGID, NOOP path probing, disband, and steal-lock flows.
- Important symbols: `ccw_device_verify_start`, `verify_start`, `snid_do/callback/done`, `spid_do/callback/start`, `pgid_wipeout_start`, `ccw_device_disband_start`, `ccw_device_stlck`.
- Dependencies: uses `ccw_request`, `pgid` DMA buffers, `subchannel` path masks (`pam`, `opm`, `vpm`), configuration commit via `cio_commit_config`, and FSM callbacks `ccw_device_verify_done`/`ccw_device_disband_done`.
- Integration role: backs `DEV_STATE_VERIFY`, `DEV_STATE_DISBAND_PGID`, and `DEV_STATE_STEAL_LOCK`, deciding which paths are usable and whether pathgroup/multipath can actually be established.
- Risks: fallback logic mutates runtime capability flags (`flags.mpath`, `flags.pgroup`) on `-EOPNOTSUPP`; `pgid_unknown` triggers destructive wipeout/reverify; behavior depends heavily on per-path masks like `path_noirq_mask`, `pgid_valid_mask`, `pgid_todo_mask`.
- Study notes: the verify pipeline is `SENSE PGID` or `NOOP` per path, analyze masks, maybe `SET PGID`, maybe wipe out partial groups, then report to the FSM.

## `sources/bpf-next/drivers/s390/cio/device_status.c`
- Purpose: accumulates IRB/SCSW/ESW/ECW status across interrupts and issues basic SENSE when required.
- Important symbols: `ccw_device_accumulate_irb`, `ccw_device_do_sense`, `ccw_device_accumulate_basic_sense`, `ccw_device_accumulate_and_sense`, plus helpers for ECW/ESW validity and path-not-oper handling.
- Dependencies: uses `cdev->private->dma_area->irb` as the accumulator, static sense CCW from `io_subchannel_private->dma_area`, low-level `cio_start`, and FSM event injection via `dev_fsm_event(..., DEV_EVENT_VERIFY)`.
- Integration role: feeds the online interrupt path in `device_fsm.c`; the FSM depends on the accumulated IRB and `flags.dosense`/`flags.doverify` decisions made here.
- Risks: accumulation rules are architecture-specific and branch on nuanced SCSW flag combinations; incorrect changes here would distort what the device driver sees. Basic-sense retry/delay logic interacts with `DEV_STATE_W4SENSE`.
- Study notes: transport-mode IRBs bypass accumulation and are copied wholesale; command-mode interrupts are merged field-by-field with validity checks.

## `sources/bpf-next/drivers/s390/cio/eadm_sch.c`
- Purpose: CSS driver for EADM subchannels, used to submit AOB-based operations and route completions to SCM.
- Important symbols: `eadm_start_aob`, `eadm_subchannel_start/clear/irq/timeout`, `eadm_subchannel_probe/remove/shutdown`, `eadm_subchannel_driver`.
- Dependencies: `eadm_private` from `eadm_sch.h`, low-level instructions `ssch`/`csch`, CSS driver framework, ISC registration, and `scm_irq_handler()` for completion dispatch.
- Integration role: provides a pool/list of EADM subchannels, finds an idle one, starts an AOB, and handles timeout or unsolicited interrupts by scheduling evaluation.
- Risks: global `eadm_list` plus per-subchannel locking is subtle; timeout forces `clear` asynchronously; unsolicited IRQs mark state `EADM_NOT_OPER` and defer recovery through CSS todo work.
- Study notes: this is separate from CCW device FSM code; it uses subchannels directly, with its own small state machine (`EADM_IDLE/BUSY/NOT_OPER`).

## `sources/bpf-next/drivers/s390/cio/eadm_sch.h`
- Purpose: private state definition for the EADM subchannel driver.
- Important symbols: `struct eadm_private`, `get_eadm_private`, `set_eadm_private`.
- Dependencies: needs `union orb` from `orb.h`, `struct subchannel`, completions, timers, and list support.
- Integration role: stored in `dev->drvdata` for EADM subchannels and shared by probe/start/IRQ/timeout code.
- Risks: `completion` is an external pointer with temporary stack-backed use in quiesce paths; lifetime must remain bounded by the wait protocol.
- Study notes: `__aligned(8)` matters because ORB and low-level I/O structures have alignment requirements.

## `sources/bpf-next/drivers/s390/cio/fcx.c`
- Purpose: helper library for constructing finalized FCX/transport-mode control blocks (`tcw`, `tccb`, `tsb`, `tidaw`, `dcw`).
- Important symbols: `tcw_init/finalize`, `tcw_set_*`, `tccb_init`, `tccb_add_dcw`, `tcw_add_tidaw`, getters like `tcw_get_tccb`/`tcw_get_tsb`.
- Dependencies: relies on FCX ABI structs from `<asm/fcx.h>` and DMA address conversion helpers.
- Integration role: low-level builder utilities consumed by transport-mode users and by the higher-level incremental builder in `itcw.c`.
- Risks: `tcw_finalize()` assumes contiguous non-TTIC TIDAW lists; count calculation is architecture-specific, especially `calc_cbc_size()` and `tccbl` packing.
- Study notes: read alongside `itcw.c`; `fcx.c` is the primitive layer, `itcw.c` is the convenience wrapper.

## `sources/bpf-next/drivers/s390/cio/idset.c`
- Purpose: small bitmap-backed set implementation specialized for subchannel IDs.
- Important symbols: `idset_sch_new`, `idset_sch_add/del/del_subseq`, `idset_sch_contains`, `idset_is_empty`, `idset_add_set`.
- Dependencies: `max_ssid` from CSS code, Linux bitmap/vmalloc helpers.
- Integration role: utility for tracking large sets of subchannels compactly.
- Risks: `idset_sch_del_subseq()` clears from a start position to the end of the current SSID’s ID range only; callers must not assume cross-SSID clearing.
- Study notes: storage is `num_ssid * num_id` bits flattened as `ssid * num_id + id`.

## `sources/bpf-next/drivers/s390/cio/idset.h`
- Purpose: public declaration surface for the `idset` helper.
- Important symbols: opaque `struct idset` plus the subchannel-oriented API.
- Dependencies: only `struct subchannel_id`.
- Integration role: hides bitmap layout while exposing set operations to other CIO code.
- Risks: no generic iterator or bounds-checked API is exposed here; callers depend on constructor-selected dimensions.
- Study notes: this header intentionally keeps the implementation opaque.

## `sources/bpf-next/drivers/s390/cio/io_sch.h`
- Purpose: core private declarations for I/O subchannels and CCW device internals.
- Important symbols: `struct io_subchannel_private`, `struct ccw_request`, `struct senseid`, `enum cdev_todo`, `struct ccw_device_dma_area`, `struct ccw_device_private`.
- Dependencies: CSS, ORB, IRQ, `ccwdev` ABI, and QDIO hooks.
- Integration role: this is the shared contract between FSM, request engines, recognition, PGID verify, QDIO hookup, and low-level I/O handlers.
- Risks: many packed bitfields (`options`, `flags`) are stateful cross-file protocol; small semantic differences between `options.*` and `flags.*` are important. DMA area contents are reused for multiple request types.
- Study notes: most of the repository subset hangs off `ccw_device_private`; understanding its masks and flag bits is prerequisite for the other files.

## `sources/bpf-next/drivers/s390/cio/ioasm.c`
- Purpose: thin wrappers around s390 channel-subsystem instructions with tracing and exception-table handling.
- Important symbols: exported `stsch`, `ssch`, `csch`, `chsc`, `hsch`; non-exported wrappers for `msch`, `tsch`, `tpi`, `rsch`, `xsch`, `stcrw`.
- Dependencies: inline assembly, exception tables, tracepoints from `trace.h`, and optional CRW injection via `cio_inject`.
- Integration role: hardware instruction boundary layer used by higher CIO, QDIO, and EADM code.
- Risks: `__ssch()` sets an `exception` flag but returns `CC_TRANSFORM(ccode)` unconditionally, unlike `__stsch()`/`__msch()`; if intentional it is non-obvious, and if accidental it would mask program-check faults. Some wrappers are not exported even though public prototypes exist elsewhere.
- Study notes: every public wrapper emits a corresponding tracepoint, so tracing lives at the exact instruction interface.

## `sources/bpf-next/drivers/s390/cio/ioasm.h`
- Purpose: prototypes for low-level channel instruction wrappers and trace inclusion.
- Important symbols: declarations for `stsch`, `msch`, `tsch`, `ssch`, `csch`, `tpi`, `chsc`, `rsch`, `hsch`, `xsch`, `stcrw`.
- Dependencies: CIO/ORB types, CHPID/SCHID/CRW ABI, and `trace.h`.
- Integration role: common include for all higher layers issuing raw channel instructions.
- Risks: because the interface is very low-level, callers must interpret transformed condition codes and negative errors correctly.
- Study notes: pairing this header with `trace.h` shows the intended observability surface.

## `sources/bpf-next/drivers/s390/cio/isc.c`
- Purpose: reference-counted registration of I/O interruption subclasses.
- Important symbols: `isc_register`, `isc_unregister`, static `isc_refs[]`, `isc_ref_lock`.
- Dependencies: `system_ctl_set_bit/clear_bit` from s390 control-register support.
- Integration role: central bookkeeping so multiple drivers can share ISC numbers safely.
- Risks: `isc_unregister()` only warns on misuse; it does not hard-fail. Callers must serialize registration lifetimes correctly and avoid interrupt-context use.
- Study notes: simple file, but it underpins EADM/QDIO interrupt enablement.

## `sources/bpf-next/drivers/s390/cio/itcw.c`
- Purpose: incremental builder for FCX transport command blocks stored inside one caller-supplied contiguous buffer.
- Important symbols: `struct itcw`, `itcw_calc_size`, `itcw_init`, `itcw_add_dcw`, `itcw_add_tidaw`, `itcw_set_data`, `itcw_finalize`.
- Dependencies: FCX structs/helpers from `<asm/fcx.h>` and `fcx.c` APIs like `tcw_init`, `tccb_add_dcw`, `tcw_finalize`.
- Integration role: convenience layer that handles alignment, 4K-boundary issues, optional interrogate TCW creation, and TTIC insertion.
- Risks: buffer must sit below the 2G physical limit; restrictions are explicit in comments. `itcw_add_tidaw()` silently inserts TTICs when crossing a page boundary, so maximum TIDAW counts must include that overhead.
- Study notes: `fit_chunk()` is the allocator core; it enforces both alignment and “must not cross 4K” constraints for selected chunks.

## `sources/bpf-next/drivers/s390/cio/orb.h`
- Purpose: ABI definitions for command-mode, transport-mode, and EADM ORBs plus the shared `union orb`.
- Important symbols: `struct cmd_orb`, `struct tm_orb`, `struct eadm_orb`, `union orb`.
- Dependencies: only fixed-width types and DMA address types.
- Integration role: shared wire-format contract used by CCW I/O, transport-mode I/O, and EADM start paths.
- Risks: packed bitfields are architecture-facing; layout changes would be ABI breaks. Consumers assume exact alignment (`__aligned(4)`).
- Study notes: compare field usage with `device_fsm.c`, `eadm_sch.c`, and low-level `ssch()` callers.

## `sources/bpf-next/drivers/s390/cio/qdio.h`
- Purpose: main internal header for QDIO queue state, helper macros, inline buffer-state instructions, and exported setup/runtime prototypes.
- Important symbols: `enum qdio_irq_states`, `struct qdio_q`, `struct qdio_irq`, SLSB state macros, `do_sqbs`, `do_eqbs`, and queue iteration macros.
- Dependencies: heavy dependency on QDIO ABI, CHSC, debug, page layout, and CSS general characteristics.
- Integration role: common contract across `qdio_main.c`, `qdio_setup.c`, `qdio_debug.c`, and `qdio_thinint.c`.
- Risks: many queue semantics are encoded in macros and inline helpers; queue ownership/state bits are easy to misuse. `struct qdio_irq` lifetime spans setup, activation, polling, thin interrupts, and debugfs.
- Study notes: treat this as the map for all QDIO code paths; it explains the meaning of buffer states and the IRQ/queue data model.

## `sources/bpf-next/drivers/s390/cio/qdio_debug.c`
- Purpose: QDIO debugfs and s390 debug-buffer support, including per-device DBF allocation and queue/statistics views.
- Important symbols: `qdio_allocate_dbf`, `qdio_setup_debug_entries`, `qdio_shutdown_debug_entries`, `qdio_debug_init/exit`, `qstat_show`, `qperf_show`.
- Dependencies: debugfs, seq_file, s390 debug buffers, QDIO queue/state helpers, and `qdio_get_ssqd_desc`.
- Integration role: observability layer for QDIO queues, buffer states, perf counters, and SSQD dumps.
- Risks: debugfs write handler directly toggles and clears live perf stats; readers depend on current queue pointers remaining valid. DBF reuse is keyed by generated name, not object identity.
- Study notes: the `statistics` file is read/write and doubles as a simple perf-stat enable switch.

## `sources/bpf-next/drivers/s390/cio/qdio_debug.h`
- Purpose: debug macro/header layer for QDIO.
- Important symbols: `DBF_EVENT`, `DBF_ERROR`, `DBF_DEV_EVENT`, `DBF_HEX`, `DBF_DEV_HEX`, plus init/shutdown prototypes.
- Dependencies: s390 debug APIs and `struct qdio_irq`.
- Integration role: centralizes formatted debug logging used throughout QDIO code.
- Risks: macros format into fixed 32-byte buffers, so messages are intentionally truncated.
- Study notes: `DBF_DEV_EVENT` is level-gated per-device debug area; setup/error channels are global.

## `sources/bpf-next/drivers/s390/cio/qdio_main.c`
- Purpose: main QDIO runtime: SIGA operations, queue inspection, establish/activate/shutdown, interrupt handling, and public buffer enqueue APIs.
- Important symbols: `qdio_int_handler`, `qdio_establish`, `qdio_activate`, `qdio_shutdown`, `qdio_allocate/free`, `qdio_inspect_input_queue`, `qdio_add_bufs_to_input_queue`, `qdio_add_bufs_to_output_queue`, `qdio_start_irq`, `qdio_stop_irq`.
- Dependencies: QDIO structures/macros from `qdio.h`, setup/debug/thinint helpers, CCW device APIs, CIWs from sense ID, and low-level SIGA assembly.
- Integration role: runtime engine above generic CCW I/O; it establishes queues via CCWs, then runs steady-state producer/consumer logic via SLSB/SIGA or QEBSM.
- Risks: state machine is spread across IRQ states and queue ownership bits; busy-bit retry policy in `qdio_kick_outbound_q()` can delay callers for seconds. Activation errors route through the input handler as `error_handler`.
- Study notes: separate the lifecycle into allocate -> establish -> activate -> queue operations -> shutdown/free; most confusion comes from mixing those phases.

## `sources/bpf-next/drivers/s390/cio/qdio_setup.c`
- Purpose: allocates QDIO queues/buffers, builds QIB/QDR/SLIB/SL/SLSB structures, and queries SSQD capabilities.
- Important symbols: `qdio_alloc_buffers/free/reset_buffers`, `qdio_allocate_qs/free_queues`, `qdio_setup_get_ssqd`, `qdio_setup_ssqd_info`, `qdio_setup_irq`, `qdio_shutdown_irq`.
- Dependencies: `qdio.h` data structures, CHSC SSQD helpers, CCW device handler replacement, and CSS general characteristics.
- Integration role: construction/configuration layer invoked by `qdio_allocate()` and `qdio_establish()`.
- Risks: queue descriptors and storage lists are raw DMA-addressed structures; alignment and zeroing requirements are strict. `setup_queues_misc()` zeroes the queue object after capturing `sl_page/sl/slib`, so that preservation pattern must stay intact.
- Study notes: `check_and_setup_qebsm()` is the feature gate that decides whether runtime uses the subchannel token path.

## `sources/bpf-next/drivers/s390/cio/qdio_thinint.c`
- Purpose: thin-interrupt support for QDIO, including indicator allocation, adapter interrupt registration, and dispatch to active QDIO devices.
- Important symbols: `qdio_establish_thinint`, `qdio_shutdown_thinint`, `test_nonshared_ind`, `tiqdio_thinint_handler`, `set_subchannel_ind`.
- Dependencies: adapter interrupt (`airq`) framework, CHSC SADC, RCU list management, indicator pool, and QDIO runtime helpers.
- Integration role: optional interrupt-delivery path used by supported QDIO devices instead of relying only on classic I/O interrupt handling.
- Risks: shared vs non-shared indicator behavior matters for lost-work avoidance; shutdown uses RCU deletion plus explicit indicator reset. `test_nonshared_ind()` is a fast-path correctness helper for polling restart.
- Study notes: only 63 devices get private indicators; the 64th slot is shared across the remainder.

## `sources/bpf-next/drivers/s390/cio/scm.c`
- Purpose: SCM bus and device management for storage-class memory discovered via CHSC and serviced through EADM/AOB infrastructure.
- Important symbols: `scm_driver_register/unregister`, `scm_irq_handler`, `scm_update_information`, `scm_process_availability_information`, `scmdev_setup`, `scmdev_update`.
- Dependencies: generic device/bus model, CHSC SCM info retrieval, EADM AOB request layout, and SCM-specific driver/device structs from `<asm/eadm.h>`.
- Integration role: bus-level layer that enumerates SCM devices, exposes sysfs attributes, and forwards asynchronous completion callbacks to SCM drivers.
- Risks: `scm_add()` updates existing devices by matching physical address only; changes outside `rank`/`oper_state` do not trigger notify logic in `scmdev_update()`. Enumeration loops over CHSC resume tokens and aborts on first allocation/register failure.
- Study notes: this file is mostly device-model plumbing; actual I/O completion is a thin `aob` -> driver callback handoff.

## `sources/bpf-next/drivers/s390/cio/trace.c`
- Purpose: instantiates and exports CIO tracepoints.
- Important symbols: `CREATE_TRACE_POINTS` include of `trace.h`, `EXPORT_TRACEPOINT_SYMBOL(...)` list.
- Dependencies: tracepoint definitions in `trace.h`.
- Integration role: makes low-level CIO instruction tracepoints available to modules and tracing infrastructure.
- Risks: correctness here depends almost entirely on the definitions in `trace.h`.
- Study notes: small file; the real semantics live in the header-generated trace events.

## `sources/bpf-next/drivers/s390/cio/trace.h`
- Purpose: tracepoint schema for low-level CIO operations, interrupts, and CHSC traffic.
- Important symbols: event classes `s390_class_schib`, `s390_class_schid`, events such as `s390_cio_stsch`, `s390_cio_tsch`, `s390_cio_ssch`, `s390_cio_chsc`, `s390_cio_interrupt`, `s390_cio_stcrw`.
- Dependencies: tracepoint framework, CIO/ORB/CHSC structs, lowcore access for `tpi`.
- Integration role: observability contract used by `ioasm.c` wrappers and interrupt paths.
- Risks: the `s390_cio_chsc` `TP_fast_assign` block uses `entry->request/response` instead of `__entry->...` in the visible snippet, which looks like a compile-time typo. CHSC payload capture is truncated to fixed 64-byte request/response windows.
- Study notes: good reference for which fields the subsystem considers diagnostically important.

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_async.c`
- Purpose: VFIO region implementation for asynchronous CCW command submission/status.
- Important symbols: `vfio_ccw_async_region_read`, `vfio_ccw_async_region_write`, `vfio_ccw_register_async_dev_regions`, `vfio_ccw_async_region_ops`.
- Dependencies: VFIO CCW private state and region-registration helpers from `vfio_ccw_private.h`, `io_mutex`, and the VFIO CCW FSM.
- Integration role: exposes one device region where userspace can write an async command region and trigger `VFIO_CCW_EVENT_ASYNC_REQ`.
- Risks: write path uses `mutex_trylock()` and returns `-EAGAIN` instead of blocking; userspace must handle retries. Return semantics are unusual: success is `count` unless the region wrote back a `ret_code`.
- Study notes: this file is intentionally small; most behavior lives in the VFIO CCW FSM not shown here.

## `sources/bpf-next/drivers/s390/cio/vfio_ccw_chp.c`
- Purpose: VFIO CCW channel-path-related status regions for SCHIB snapshots and queued CRWs.
- Important symbols: `vfio_ccw_schib_region_read`, `vfio_ccw_crw_region_read`, `vfio_ccw_register_schib_dev_regions`, `vfio_ccw_register_crw_dev_regions`.
- Dependencies: subchannel access via `to_subchannel`, `cio_update_schib`, VFIO region plumbing, queued CRW list in `vfio_ccw_private`, and optional `eventfd_signal`.
- Integration role: presents read-only device regions so userspace can poll subchannel information and consume queued channel-report words.
- Risks: CRW dequeue happens before `io_mutex` acquisition, so list access relies on external serialization assumptions not visible here. SCHIB reads refresh hardware state on every access and can fail with `-ENODEV`.
- Study notes: CRW region behaves like a single-entry pop interface plus eventfd re-notification if more entries remain.
