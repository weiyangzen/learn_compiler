## `sources/bpf-next/drivers/firmware/arm_scmi/protocols.h`
- Purpose: shared SCMI protocol/core header defining version helpers, common command IDs, transfer/message data structures, protocol registration metadata, iterator helpers, and fastchannel helper interfaces used by all protocol implementations.
- Important symbols: `PROTOCOL_REV_*` macros, `enum scmi_common_cmd`, `struct scmi_xfer` state/flag model (`SCMI_XFER_SENT_OK`, `SCMI_XFER_RESP_OK`, `SCMI_XFER_DRESP_OK`, raw/channel-set flags), `struct scmi_protocol_handle`, `struct scmi_proto_helpers_ops`, `struct scmi_xfer_ops`, `struct scmi_protocol`, and register/unregister macros for built-in protocols.
- Dependencies/integration/risk/study notes: tightly coupled to Linux kernel primitives (`completion`, `spinlock`, `refcount`, `static_key`-style transfer control via core ops) and to `linux/scmi_protocol.h`; the transfer lifecycle and refcount comments are central for understanding RX/TX races, delayed responses, raw mode, and why protocol code must only use `ph->xops`/`ph->hops` rather than forging messages directly.

## `sources/bpf-next/drivers/firmware/arm_scmi/quirks.c`
- Purpose: runtime quirk registry/activation framework built on static keys; matches quirks against SCMI vendor, sub-vendor, implementation-version ranges, and optional DT compatible strings.
- Important symbols: `struct scmi_quirk`, `DEFINE_SCMI_QUIRK`, `DEFINE_SCMI_QUIRK_EXPORTED`, `scmi_quirks_table`, `scmi_quirk_signature()`, `scmi_quirk_range_parse()`, `scmi_quirks_initialize()`, `scmi_quirks_enable()`. Current built-ins are `clock_rates_triplet_out_of_spec` and `perf_level_get_fc_force`.
- Dependencies/integration/risk/study notes: depends on `quirks.h`, OF machine compatible matching, kernel hashtable, and `static_branch_enable`; matching broadens from exact vendor+subvendor to looser signatures in `scmi_quirks_enable()`. Risks include silent overmatching within a hash bucket, malformed range strings disabling a quirk, and reliance on compile-time table maintenance across `.c` and `.h`.

## `sources/bpf-next/drivers/firmware/arm_scmi/quirks.h`
- Purpose: public quirk declaration/usage header, compiling either real static-branch checks or no-op stubs depending on `CONFIG_ARM_SCMI_QUIRKS`.
- Important symbols: `DECLARE_SCMI_QUIRK`, `SCMI_QUIRK(_qn, _blk)`, declarations for `clock_rates_triplet_out_of_spec` and `perf_level_get_fc_force`, plus init/enable prototypes.
- Dependencies/integration/risk/study notes: consumers embed quirk-local fixup snippets behind `SCMI_QUIRK(...)`; disabled-config mode still compiles the guarded code via `if (0)` which preserves syntax checking. Study this with `quirks.c` to understand how a named static key becomes a local runtime patch point.

## `sources/bpf-next/drivers/firmware/arm_scmi/raw_mode.c`
- Purpose: debug/development-only SCMI raw mode exposing debugfs endpoints for injecting bare SCMI messages and snooping replies, notifications, and RX-path errors.
- Important symbols: queue/buffer/waiter state in `struct scmi_raw_queue`, `struct scmi_raw_mode_info`, `struct scmi_xfer_raw_waiter`, `struct scmi_raw_buffer`, `struct scmi_dbg_raw_data`; major flows are `scmi_xfer_raw_get_init()`, `scmi_do_xfer_raw_start()`, `scmi_xfer_raw_worker()`, `scmi_raw_mode_init()/cleanup()`, `scmi_raw_message_report()`, and `scmi_raw_error_report()`.
- Dependencies/integration/risk/study notes: depends on SCMI core raw hooks from `common.h`, transport descriptors (`scmi_desc` ops), workqueues, xarray per-channel queues, and debugfs. Key risks are queue exhaustion, userspace needing unique sequence tokens to avoid inflight-registration retries, deferred cleanup for timed-out TX, and overwrite-on-full semantics for notifications/errors but not replies.

## `sources/bpf-next/drivers/firmware/arm_scmi/raw_mode.h`
- Purpose: small public header for raw mode queue IDs and lifecycle/reporting entry points.
- Important symbols: queue enum (`SCMI_RAW_REPLY_QUEUE`, `SCMI_RAW_NOTIF_QUEUE`, `SCMI_RAW_ERRS_QUEUE`), `scmi_raw_mode_init()`, `scmi_raw_mode_cleanup()`, `scmi_raw_message_report()`, `scmi_raw_error_report()`.
- Dependencies/integration/risk/study notes: includes `common.h` and acts as the bridge between SCMI core RX paths and raw-mode instrumentation; queue indices are ABI-like within this subsystem because `raw_mode.c` uses them to map debugfs files.

## `sources/bpf-next/drivers/firmware/arm_scmi/reset.c`
- Purpose: SCMI Reset protocol implementation plus reset-issued notification handling.
- Important symbols: protocol version `0x30001`; commands `RESET_DOMAIN_ATTRIBUTES`, `RESET`, `RESET_NOTIFY`, `RESET_DOMAIN_NAME_GET`; domain cache structs `reset_dom_info`/`scmi_reset_info`; ops exposed through `scmi_reset_proto_ops`; notification plumbing via `reset_events`, `reset_event_ops`, `reset_protocol_events`.
- Dependencies/integration/risk/study notes: depends on `protocols.h` transfer/helper ops and `notify.h` event types. Integration centers on per-domain capability discovery, optional extended names for protocol v3+, and async reset support via `do_xfer_with_response()`. Risk: init loop ignores return values from `scmi_reset_domain_attributes_get()`, so partial domain metadata failure does not abort protocol init.

## `sources/bpf-next/drivers/firmware/arm_scmi/scmi_power_control.c`
- Purpose: SCMI SystemPower consumer driver translating SCMI system-power notifications into orderly poweroff/reboot or suspend behavior.
- Important symbols: `struct scmi_syspower_conf`, state machine `SCMI_SYSPOWER_IDLE/IN_PROGRESS/REBOOTING`, `scmi_userspace_notifier()`, `scmi_request_graceful_transition()`, `scmi_request_forceful_transition()`, reboot notifier and delayed timeout work.
- Dependencies/integration/risk/study notes: integrates as an `scmi_driver` for `SCMI_PROTOCOL_SYSTEM`, acquires protocol support via `devm_protocol_acquire`, and registers an SCMI event notifier. Risks include intentionally ignoring forceful platform notifications, single-transition semantics after first valid event, and timeout-driven forced actions if userspace orderly shutdown stalls.

## `sources/bpf-next/drivers/firmware/arm_scmi/sensors.c`
- Purpose: large SCMI Sensor protocol implementation covering sensor/axis discovery, interval enumeration, config, readings, and two notification classes.
- Important symbols: many wire structs and bitfield macros; iterator-based discovery helpers (`iter_*` functions) for sensor descriptors, axis descriptors, axis extended names, and update intervals; public ops in `sensor_proto_ops`; notification support in `sensor_event_ops`/`sensor_protocol_events`.
- Dependencies/integration/risk/study notes: heavily depends on `ph->hops->iter_response_*`, `extended_name_get`, and version-dependent parsing between SCMIv2 and v3. Key risks are subtle buffer-layout walking with variable descriptor sizes, protocol-version assumptions called out in comments, a likely width mismatch in `scmi_sensor_config_get()` using `get_unaligned_le64()` into `u32 *sensor_config`, and non-fatal fallback behavior when optional interval/name retrieval fails.

## `sources/bpf-next/drivers/firmware/arm_scmi/shmem.c`
- Purpose: shared-memory transport helper implementing the SMT-like memory layout and common shmem operations used by mailbox/SMC/OP-TEE static-shmem transports.
- Important symbols: `struct scmi_shared_mem`, 32-bit aligned copy helpers, `shmem_tx_prepare()`, `shmem_fetch_response()`, `shmem_fetch_notification()`, `shmem_poll_done()`, `shmem_setup_iomap()`, and exported `scmi_shared_mem_operations_get()`.
- Dependencies/integration/risk/study notes: depends on DT `shmem` phandles, optional `reg-io-width`, and SCMI core transport abstractions. The most important behavior is waiting for channel-free before overwriting shared memory, then encoding interrupt/poll flags and packed SCMI header. Risk centers on permanent transport degradation after channel timeout, plus alignment assumptions when `reg-io-width=4`.

## `sources/bpf-next/drivers/firmware/arm_scmi/system.c`
- Purpose: SCMI System Power protocol event support; this file provides notification enablement/report decoding rather than imperative power-control ops.
- Important symbols: protocol version `0x20001`, command `SYSTEM_POWER_STATE_NOTIFY`, `struct scmi_system_info`, `scmi_system_request_notify()`, `scmi_system_fill_custom_report()`, and `system_protocol_events`.
- Dependencies/integration/risk/study notes: paired with `scmi_power_control.c`, which is the consumer of these notifications. It infers graceful-timeout support from major version >= 2 and conditionally expects a shorter payload otherwise. Risk is strict payload-size validation: mismatched server payload sizing causes the report to be dropped.

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/Kconfig`
- Purpose: build-time configuration for SCMI transport backends and transport capability marker symbols.
- Important symbols/config: capability booleans `ARM_SCMI_HAVE_TRANSPORT`, `ARM_SCMI_HAVE_SHMEM`, `ARM_SCMI_HAVE_MSG`; transport choices for mailbox, SMC, OP-TEE, VirtIO; atomic-mode toggles for SMC and VirtIO; VirtIO version-1 compliance toggle.
- Dependencies/integration/risk/study notes: these options gate which transport drivers exist and what transport features the core can assume. Study the `select` graph: mailbox/SMC imply shmem, OP-TEE implies both shmem and msg, VirtIO implies msg. Atomic-mode configs change locking/polling behavior in corresponding C files.

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/Makefile`
- Purpose: object composition and build ordering for SCMI transport modules.
- Important symbols/config: module object groups for `scmi_transport_{smc,mailbox,optee,virtio}`; special `CFLAGS_REMOVE_smc.o += $(CC_FLAGS_FTRACE)` when `THUMB2_KERNEL && CC_IS_CLANG`.
- Dependencies/integration/risk/study notes: the SMC entry is intentionally listed before mailbox to preserve DT compatible matching precedence. The Thumb2/Clang rule avoids SMCCC register conflict with frame-pointer/ftrace use, which is ABI/toolchain-relevant rather than purely stylistic.

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/mailbox.c`
- Purpose: mailbox-based SCMI transport using shared memory plus one to four mailbox channels depending on DT topology.
- Important symbols: `struct scmi_mailbox`, `mailbox_chan_validate()`, `mailbox_chan_setup()`, `tx_prepare()`, `rx_callback()`, `mailbox_send_message()`, `mailbox_mark_txdone()`, `mailbox_clear_channel()`, and `scmi_mailbox_desc`.
- Dependencies/integration/risk/study notes: depends on mailbox framework, `common.h`, and shmem ops from the transport core. Integration is highly DT-shape-sensitive (`mboxes`/`shmem` counts determine uni/bidir channel roles). Key risk is queue semantics: the driver serializes TX with `chan_lock` to prevent mailbox-layer queueing from distorting SCMI per-message timeouts.

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/optee.c`
- Purpose: SCMI transport over OP-TEE PTA, supporting either SMT-in-shmem or MSG-in-TEE-shared-memory flows.
- Important symbols: PTA command enum, capability bits `PTA_SCMI_CAPS_*`, `struct scmi_optee_channel`, `struct scmi_optee_agent`, session/capability/channel setup helpers, `invoke_process_smt_channel()`, `invoke_process_msg_channel()`, and transport ops in `scmi_optee_ops`.
- Dependencies/integration/risk/study notes: depends on TEE client APIs, one global OP-TEE agent instance, and either core shmem ops or core msg ops. Integration is single-device/single-service by design. Risks include global singleton lifecycle, best-effort switch to system session, and different behavior depending on whether DT provides `shmem` or transport falls back to dynamic TEE SHM.

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/smc.c`
- Purpose: SMC/HVC SCMI transport over shared memory, with optional IRQ completion and optional atomic-mode locking.
- Important symbols: `struct scmi_smc`, shared-memory page/offset encoding macros, `smc_channel_lock_*`, `smc_chan_setup()`, `smc_send_message()`, `smc_mark_txdone()`, and `scmi_smc_desc`.
- Dependencies/integration/risk/study notes: depends on SMCCC, DT properties (`arm,smc-id`, optional `a2p` IRQ, `arm,scmi-smc-param`, Qualcomm-compatible cap-id placement), and shmem ops. Study the atomic-vs-mutex channel lock split and the assumption `sync_cmds_completed_on_ret = true`; if firmware violates that assumption, response timing behavior becomes fragile.

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/virtio.c`
- Purpose: VirtIO SCMI transport with one TX virtqueue and optional RX virtqueue, supporting polling, IRQ completion, deferred processing of prefetched replies, and per-message lifetime tracking.
- Important symbols: `struct scmi_vio_channel`, `struct scmi_vio_msg`, poll-state enum, `scmi_vio_complete_cb()`, `scmi_vio_deferred_tx_worker()`, `virtio_send_message()`, `virtio_mark_txdone()`, `virtio_poll_done()`, and `scmi_virtio_desc`.
- Dependencies/integration/risk/study notes: depends on virtio core, `virtio_scmi` UAPI, core msg transport helpers, and a global single `scmi_vdev`. This is the most concurrency-heavy transport here: refcounts protect channels/messages against races between polling and IRQ paths, and timed-out polled messages are intentionally not force-freed until the host returns buffers. Study this file if transport correctness under late replies matters.

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/Kconfig`
- Purpose: build-time menu for NXP i.MX vendor SCMI protocol extensions.
- Important symbols/config: toggles for `IMX_SCMI_BBM_EXT`, `IMX_SCMI_CPU_EXT`, `IMX_SCMI_LMM_EXT`, `IMX_SCMI_MISC_EXT`; each depends on SCMI protocol support or `COMPILE_TEST && OF`, with some extra driver dependencies.
- Dependencies/integration/risk/study notes: these are vendor protocol modules layered on top of the generic SCMI core. The dependency split shows that BBM is standalone while CPU/LMM/MISC expect additional platform-specific driver symbols.

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/Makefile`
- Purpose: build mapping for i.MX SCMI vendor modules.
- Important symbols/config: `obj-$(CONFIG_IMX_SCMI_*) += imx-sm-*.o` for BBM, CPU, LMM, and MISC.
- Dependencies/integration/risk/study notes: purely ties Kconfig options to module objects; useful when tracing module names mentioned in Kconfig help into actual source files.

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-bbm.c`
- Purpose: NXP BBM vendor SCMI protocol implementing RTC/GPR/button-related control plus RTC/button notifications.
- Important symbols: protocol commands `IMX_BBM_*`, attribute extractors `GET_RTCS_NR`/`GET_GPRS_NR`, RTC notify/alarm flags, `struct scmi_imx_bbm_info`, notifier mapping `evt_2_cmd`, protocol ops `scmi_imx_bbm_proto_ops`, and event ops/report fill function.
- Dependencies/integration/risk/study notes: integrates as a vendor-matched `module_scmi_protocol` with `vendor_id`/`sub_vendor_id`. Risks include `scmi_imx_bbm_notify()` ignoring `src_id` for RTC enable and hardcoding `rtc_id=0`, plus `*src_id = r->rtc_evt` in report fill which looks like event-type rather than source ID.

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-cpu.c`
- Purpose: NXP CPU vendor protocol for CPU start/stop, reset vector programming, and status queries.
- Important symbols: command enum `SCMI_IMX_CPU_*`, `struct scmi_imx_cpu_info`, reset-vector flags, `scmi_imx_cpu_validate_cpuid()`, protocol ops `scmi_imx_cpu_proto_ops`, and init-time attribute probing/logging.
- Dependencies/integration/risk/study notes: integrates as vendor-specific protocol module using generic xfer ops. Risks include likely incorrect use of `le32_encode_bits(1, CPU_VEC_FLAGS_START/BOOT/RESUME)` on single-bit constants that already represent masks, `SCMI_IMX_CPU_INFO_GET` requesting `rx_size=0` despite reading `t->rx.buf`, and `SCMI_IMX_CPU_ATTRIBUTES` also using `rx_size=0` before parsing a response.

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-lmm.c`
- Purpose: NXP Logical Machine Management protocol for boot/power-on, shutdown, reset vector setup, and LM metadata.
- Important symbols: `SCMI_IMX_LMM_*` command enum, `struct scmi_imx_lmm_priv`, max count guards `SCMI_IMX_LMM_NR_MAX`, validation helper, ops in `scmi_imx_lmm_proto_ops`, and attribute/init flow.
- Dependencies/integration/risk/study notes: vendor protocol module with no event table here despite `SCMI_IMX_LMM_NOTIFY` existing in the command enum. Risks include `scmi_imx_lmm_attributes()` using `rx_size=0` but reading response fields, and `strscpy(info->name, out->name)` omitting an explicit destination size in visible code.

## `sources/bpf-next/drivers/firmware/arm_scmi/vendors/imx/imx-sm-misc.c`
- Purpose: NXP MISC vendor protocol for control get/set, control notifications, build/board/config info discovery, and iterative syslog retrieval.
- Important symbols: control ID partitioning (`BRD_CTRL_START_ID`), protocol attributes extractors, event/report structs, `scmi_imx_misc_ctrl_get()/set()`, `scmi_imx_misc_syslog_get()` iterator hooks, and `scmi_imx_misc_protocol_events`.
- Dependencies/integration/risk/study notes: depends on `get_max_msg_size()` helper to bound variable-length control payloads and on iterator helpers for syslog pagination. Risks include validation edge cases around `ctrl_id > mi->nr_dev_ctrl` instead of `>=`, notification enable path returning success without sending enable requests, and several info-discovery commands being optional (`-EOPNOTSUPP` tolerated).

## `sources/bpf-next/drivers/firmware/arm_scmi/voltage.c`
- Purpose: SCMI Voltage protocol implementation covering domain discovery, discrete/segmented level description, config get/set, and level get/set with optional async completion.
- Important symbols: domain/level bit masks, wire structs, `struct voltage_info`, iterator-based `scmi_voltage_levels_get()`, descriptor enumeration in `scmi_voltage_descriptors_get()`, and public ops `voltage_proto_ops`.
- Dependencies/integration/risk/study notes: depends on `iter_response_*` helpers, extended-name retrieval for protocol v2+, and `do_xfer_with_response()` when a domain supports async level set. Risks include domains being silently skipped on communication error during descriptor walk, signed voltage levels stored in `u32 levels_uv`, and negative-voltage detection relying on casting response words to `s32`.
