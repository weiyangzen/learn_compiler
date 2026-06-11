## `sources/bpf-next/drivers/scsi/scsi_debugfs.c`
- Purpose: debugfs/`seq_file` formatter for in-flight SCSI requests, exposing command bytes, retry state, timeout age, and command flags.
- Important symbols: `scsi_cmd_flags[]` maps selected `SCMD_*` bits to names; `scsi_flags_show()` prints set bits compactly; `scsi_cmd_list_info()` checks whether a command is on `eh_abort_list` or `eh_cmd_q`; `scsi_show_rq()` is the exported formatter.
- Dependencies: block MQ request private data via `blk_mq_rq_to_pdu()`, command formatting via `__scsi_format_command()`, and SCSI host error-handling lists protected by `shost->host_lock`.
- Integration role: wired into `scsi_lib.c` as blk-mq `.show_rq` under `CONFIG_BLK_DEBUG_FS`, so this is the debug view of the mid-layer request state machine.
- Risks: flag-name lookup assumes `SCMD_*` values remain power-of-two bit positions; list membership is only sampled while formatting; output omits flags without names and falls back to raw bit numbers.
- Study notes: read together with `scsi_error.c` and `scsi_lib.c` to interpret `eh_abort_list`, `eh_cmd_q`, `SCMD_INITIALIZED`, and the lifetime fields printed here.

## `sources/bpf-next/drivers/scsi/scsi_debugfs.h`
- Purpose: tiny interface header exposing `scsi_show_rq()` to other SCSI core code.
- Important symbols: forward declarations for `struct request` and `struct seq_file`, plus `void scsi_show_rq(struct seq_file *m, struct request *rq);`.
- Dependencies: intentionally minimal to avoid dragging block / seq headers into every includer.
- Integration role: included by `scsi_lib.c` for blk-mq debugfs hook registration.
- Risks: none in the header itself; ABI is internal and tightly coupled to `scsi_debugfs.c`.

## `sources/bpf-next/drivers/scsi/scsi_devinfo.c`
- Purpose: maintains static and dynamic per-device quirk / blacklist / whitelist flag tables, keyed by vendor+model, for scan-time behavior overrides.
- Important symbols: `struct scsi_dev_info_list` and `struct scsi_dev_info_list_table`; very large `scsi_static_device_list[]`; add/find helpers `scsi_dev_info_list_add_keyed()`, `scsi_dev_info_list_find()`, `scsi_get_device_flags_keyed()`; module params `dev_flags` and `default_dev_flags`.
- Configuration and dependencies: `/proc/scsi/device_info` read/write support is gated by `CONFIG_SCSI_PROC_FS`; uses `enum scsi_devinfo_key` keyed tables and visible quirk bits like `BLIST_*`.
- Integration role: `scsi_get_device_flags_keyed()` is the lookup API used during device discovery; `scsi_init_devinfo()` seeds the global list from module parameters and the built-in compatibility table.
- Risks: no locking is visible around list mutation/lookup, so callers rely on external serialization; matching semantics differ between “compatible” entries and exact padded entries; dynamic entries are inserted at the head while compatible/static ones go to the tail, so precedence depends on insertion order.
- Study notes: the parser `scsi_dev_info_list_add_str()` expects `vendor:model:flag[,v:m:f]` and mutates the input buffer with `strsep()`. The “compatible” path trims and prefix-matches model strings, which is easy to miss when debugging why a quirk fired.

## `sources/bpf-next/drivers/scsi/scsi_dh.c`
- Purpose: SCSI device-handler infrastructure for multipath / array-specific behavior, including registration, auto-selection, attachment, activation, and parameter setting.
- Important symbols: global handler registry `scsi_dh_list` under `list_lock`; static vendor/model-to-handler map `scsi_dh_blist[]`; `scsi_dh_lookup()`, `scsi_dh_handler_attach()`, `scsi_dh_activate()`, `scsi_dh_attach()`, and exported register/unregister helpers.
- Dependencies: `struct scsi_device_handler` callback table from `<scsi/scsi_dh.h>`, request-queue-to-device conversion via `scsi_device_from_queue()`, and module autoload through `request_module("scsi_dh_%s", name)`.
- Integration role: populates `sdev->handler`, which other core paths consult for `prep_fn`, `check_sense`, `activate`, `set_params`, and attach/detach semantics.
- Risks: name matching uses prefix `strncmp()` against handler names; auto-attach in `scsi_dh_add_device()` ignores attach errors by design; handler lookup is spinlock-protected but not reference-counted beyond module refs during attach.
- Study notes: ALUA is preferred automatically when `scsi_device_tpgs(sdev)` is true; otherwise the static vendor/model table drives default handler selection.

## `sources/bpf-next/drivers/scsi/scsi_error.c`
- Purpose: the SCSI mid-layer error-handling engine: timeout handling, abort scheduling, sense interpretation, retry policy, reset escalation, EH-thread orchestration, and reset ioctl support.
- Important symbols: entry points `scsi_schedule_eh()`, `scsi_timeout()`, `scsi_eh_scmd_add()`, `scsi_check_sense()`, `scsi_decide_disposition()`, `scsi_error_handler()`, `scsi_ioctl_reset()`, plus EH-command helpers `scsi_eh_prep_cmnd()`, `scsi_eh_restore_cmnd()`, and `scsi_send_eh_cmnd()`.
- Dependencies: LLDD error callbacks in `hostt` (`eh_abort_handler`, `eh_*_reset_handler`, `eh_timed_out`, `eh_should_retry_cmd`), device handlers via `sdev->handler->check_sense`, transport EH override via `transportt->eh_strategy_handler`, and work/completion primitives.
- Integration role: sits between normal completion in `scsi_lib.c` and device/host recovery. `scsi_timeout()` either schedules an abort work item or moves commands into `eh_cmd_q`; the per-host `scsi_error_handler()` thread drains that queue and escalates through STU, BDR, target reset, bus reset, and host reset.
- Risks: concurrency is subtle around `host_failed`, `scsi_host_busy()`, `SCMD_STATE_COMPLETE`, `eh_abort_list`, and RCU-based wakeup ordering; retry policy is distributed across sense analysis, host bytes, request failfast flags, and runtime deadlines; EH command submission temporarily rewrites the live `scsi_cmnd`, including encryption context when `CONFIG_BLK_INLINE_ENCRYPTION` is enabled.
- Study notes: good flow to trace is `scsi_timeout()` -> `scsi_abort_command()` / `scsi_eh_scmd_add()` -> `scsi_error_handler()` -> `scsi_unjam_host()` -> `scsi_eh_get_sense()` / `scsi_eh_ready_devs()` -> `scsi_eh_flush_done_q()`. Also note the sense-to-ML-status mapping (`SCSIML_STAT_*`) that later affects block-layer error reporting.

## `sources/bpf-next/drivers/scsi/scsi_ioctl.c`
- Purpose: user-kernel ioctl bridge for SCSI devices, including SG_IO, deprecated `SCSI_IOCTL_SEND_COMMAND`, CD-ROM packet commands, timeout/reserved-size controls, and reset dispatch.
- Important symbols: `scsi_cmd_allowed()` command allowlist; SG_IO path `sg_io()` with `scsi_fill_sghdr_rq()` / `scsi_complete_sghdr_rq()`; deprecated path `sg_scsi_ioctl()`; compatibility marshalling helpers `get_sg_io_hdr()`, `put_sg_io_hdr()`, `scsi_get_cdrom_generic_arg()`, `scsi_put_cdrom_generic_arg()`; top-level `scsi_ioctl()`.
- Dependencies: `scsi_execute_cmd()` from `scsi_lib.c`, `scsi_ioctl_reset()` from `scsi_error.c`, blk-mq request allocation/mapping helpers, compat syscall handling, and user copy APIs.
- Integration role: this is the central dispatch layer for block-device SCSI ioctls, translating user ABI structures into `struct request` / `struct scsi_cmnd` execution.
- Risks: unprivileged access is filtered only by `scsi_cmd_allowed()` and `open_for_write`; deprecated ioctl paths guess CDB length from opcode and cap payloads at `PAGE_SIZE`; SG_IO timeout is user-controlled but clamped to minimum defaults; multiple compat struct conversions create ABI-sensitive code paths.
- Study notes: `scsi_ioctl_block_when_processing_errors()` is the front-door guard against racing normal ioctls with EH, with a special nonblocking exception for `SG_SCSI_RESET`.

## `sources/bpf-next/drivers/scsi/scsi_lib.c`
- Purpose: core SCSI queueing library for blk-mq: request allocation/preparation, dispatch, completion, retries/requeue, scatterlist setup, state transitions, quiesce/block APIs, event emission, passthrough helpers, and common utility commands.
- Important symbols: blk-mq ops `scsi_mq_ops` / `scsi_mq_ops_no_commit`; request lifecycle `scsi_alloc_request()`, `scsi_prepare_cmd()`, `scsi_dispatch_cmd()`, `scsi_complete()`, `scsi_done()`, `scsi_io_completion()`; passthrough execution `scsi_execute_cmd()`; SG handling `scsi_alloc_sgtables()` / `scsi_free_sgtables()`; state helpers like `scsi_device_set_state()`, `scsi_device_quiesce()`, `scsi_host_block()`, `scsi_target_unblock()`.
- Dependencies: ties together block layer, `scsi_error.c` (`scsi_timeout`, `scsi_decide_disposition`, EH helpers), device handlers (`prep_fn`, attached handler data), debugfs request display (`scsi_show_rq()`), and transport/device metadata such as VPD pages.
- Integration role: this is the mid-layer’s execution center. Normal I/O enters via blk-mq `queue_rq`, gets converted into `scsi_cmnd`, sent to the LLDD, and later completes through SCSI disposition logic. It also exports many helper APIs used by upper drivers and LLDDs.
- Risks: fairness/blocking behavior is spread across host, target, device, and budget tokens; completion paths split between `scsi_complete()` and `scsi_io_completion()` with different retry semantics; queue quiesce/unquiesce correctness depends on `state_mutex`, `queue_stopped`, RCU barriers, and careful host/target busy accounting.
- Study notes: three useful threads to follow are `scsi_queue_rq()` for dispatch admission control, `scsi_execute_cmd()` for synchronous internal commands, and the device state model in `scsi_device_set_state()`. The VPD helpers (`scsi_vpd_lun_id()`, `scsi_vpd_lun_serial()`, `scsi_vpd_tpg_id()`) are also visible utility surfaces, not just internal plumbing.

## `sources/bpf-next/drivers/scsi/scsi_lib_dma.c`
- Purpose: thin DMA-dependent wrappers for mapping and unmapping a command’s S/G lists against the host DMA device.
- Important symbols: `scsi_dma_map()` and `scsi_dma_unmap()`, both exported.
- Dependencies: `cmd->device->host->dma_dev`, `scsi_sg_count()`, `scsi_sglist()`, and the generic DMA API `dma_map_sg()` / `dma_unmap_sg()`.
- Integration role: LLDDs or shared core paths can call these helpers instead of open-coding DMA setup for `struct scsi_cmnd`.
- Risks: assumes the command’s scatterlists were already allocated and populated; returns `-ENOMEM` on mapping failure even though the failure source is DMA mapping, not heap allocation.
- Study notes: this file is intentionally minimal; the interesting setup work happens earlier in `scsi_lib.c` via `scsi_alloc_sgtables()`.

## `sources/bpf-next/drivers/scsi/scsi_lib_test.c`
- Purpose: KUnit coverage for `scsi_check_passthrough()` retry matching in `scsi_lib.c`.
- Important symbols: constants `SCSI_LIB_TEST_MAX_ALLOWED` and `SCSI_LIB_TEST_TOTAL_MAX_ALLOWED`; synthetic failure tables exercising exact sense matches, `SCMD_FAILURE_*_ANY` wildcards, host-byte matches, per-failure retry limits, and `total_allowed` behavior.
- Dependencies: compiled only when `CONFIG_SCSI_LIB_KUNIT_TEST` pulls this file into `scsi_lib.c`; uses `scsi_build_sense()` and a stack `struct scsi_cmnd` with a local sense buffer.
- Integration role: validates the passthrough retry policy used by `scsi_execute_cmd()` through `scsi_check_passthrough()`, especially the interaction between specific failure definitions and aggregate retry budgets.
- Risks: scope is narrow; tests do not cover blk-mq integration, SG mapping, device state changes, or EH interactions. The suite is heavily synthetic and only proves table-matching semantics.
- Study notes: useful for understanding how `struct scsi_failures` is intended to be authored by callers of `scsi_execute_cmd()`.

## `sources/bpf-next/drivers/scsi/scsi_logging.c`
- Purpose: centralized formatting and printing helpers for SCSI commands, results, sense data, and device-prefixed log messages.
- Important symbols: `sdev_prefix_printk()`, `scmd_printk()`, `__scsi_format_command()`, `scsi_print_command()`, `scsi_print_sense_hdr()`, `__scsi_print_sense()`, `scsi_print_sense()`, and `scsi_print_result()`.
- Dependencies: SCSI debug string helpers like `scsi_opcode_sa_name()`, `scsi_extd_sense_format()`, `scsi_sense_key_string()`, plus `dev_printk()` and request metadata (`disk_name`, request tag).
- Integration role: shared observability layer used by the core queueing path, error handling, ioctl helpers, and debug-facing code to present consistent CDB/sense/result text.
- Risks: temporary buffers are only 128 bytes and allocated with `GFP_ATOMIC`, so logs can truncate or be silently dropped under pressure; long CDBs are handled by multiline printing but still depend on transient buffer allocation.
- Study notes: `__scsi_format_command()` is the reusable formatter also consumed by `scsi_debugfs.c`; `scsi_print_result()` reports the mid-layer disposition plus host byte, which is helpful when correlating with `scsi_decide_disposition()` in `scsi_error.c`.
