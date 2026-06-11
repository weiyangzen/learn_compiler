## `sources/bpf-next/drivers/hv/channel_mgmt.c`
- Purpose: core VMBus channel lifecycle manager for offer, rescind, open-result dispatch, unload, and driver/device binding; also exports the static `vmbus_devs[]` GUID-to-device table and `vmbus_prep_negotiate_resp()` helper used by multiple Hyper-V services.
- Key symbols/config: `vmbus_devs[]` and `vmbus_unsupported_devs[]`; `hv_get_dev_type()`, `vmbus_process_offer()`, `vmbus_add_channel_work()`, `hv_process_channel_removal()`, `init_vp_index()`; `channel_message_table[]` maps protocol message types to handlers; isolation/confidential checks in `vmbus_is_valid_offer()` and `vmbus_onoffer()`.
- Dependencies/integration/risk/study notes: tightly coupled to `vmbus_connection`, `hv_context.hv_numa_map`, workqueues, tasklets, and device-core helpers from `hyperv_vmbus.h`; concurrency is the main risk area, especially offer vs rescind ordering, hibernation resume relid remap, `probe_done`/`offer_in_progress` waits, and CPU-affinity assignment for perf channels.

## `sources/bpf-next/drivers/hv/connection.c`
- Purpose: owns global VMBus connection setup/teardown, protocol version negotiation, message-page and monitor-page allocation, relid lookup, event callback dispatch, and generic `vmbus_post_msg()` transport retries.
- Key symbols/config: global `vmbus_connection`; ordered `vmbus_versions[]`; module param `max_version`; `vmbus_negotiate_version()`, `vmbus_connect()`, `vmbus_disconnect()`, `relid2channel()`, `vmbus_on_event()`, `vmbus_set_event()`.
- Dependencies/integration/risk/study notes: depends on `hv_post_message()`, per-CPU Hyper-V context, `set_memory_decrypted/encrypted()`, and channel workqueues created here then used by `channel_mgmt.c`; failure handling intentionally leaks pages if encryption state is unknown, and connect/disconnect semantics depend on protocol-version-specific message connection IDs and confidential-VM behavior.

## `sources/bpf-next/drivers/hv/hv.c`
- Purpose: low-level Hyper-V runtime support for posting hypervisor messages and managing SynIC per-CPU pages, interrupts, and CPU-offline cleanup for VMBus.
- Key symbols/config: singleton `hv_context`; `hv_post_message()` hypercall wrapper; page helpers `hv_alloc_page()`/`hv_free_page()`; SynIC lifecycle `hv_synic_alloc()`, `hv_synic_init()`, `hv_synic_cleanup()`, and hypervisor/paravisor split helpers; CPU retargeting in `hv_pick_new_cpu()`.
- Dependencies/integration/risk/study notes: integrates with `connection.c`/`channel_mgmt.c` through message posting, NUMA CPU maps, and `vmbus_channel_set_cpu()`; confidential-VM and paravisor branches materially change page allocation/mapping paths; CPU offline can fail if channels cannot be rebound or pending SynIC event bits do not drain.

## `sources/bpf-next/drivers/hv/hv_balloon.c`
- Purpose: Hyper-V Dynamic Memory driver implementing protocol negotiation, balloon up/down, memory hot-add, cold-page reporting, status reporting, suspend/resume, and debugfs stats for the `HV_DM` device.
- Key symbols/config: protocol structs/enums (`dm_*`), singleton `dm_device`, work items `balloon_wrk`/`ha_wrk`, module params `hot_add` and `pressure_report_delay`, `ha_pages_in_chunk`, `post_status()`, `balloon_up()`, `balloon_down()`, `hot_add_req()`, `balloon_connect_vsp()`, page-reporting hook `hv_free_page_report()`.
- Dependencies/integration/risk/study notes: depends on VMBus packet I/O, memory hotplug APIs, memory notifiers, page reporting, and optional `CONFIG_MEMORY_HOTPLUG`/`CONFIG_DEBUG_FS`; most risk sits in the global state machine, host-driven async work, page onlining/offlining accounting, and partial hot-add coverage tracking via `hv_hotadd_state` plus gap lists.

## `sources/bpf-next/drivers/hv/hv_common.c`
- Purpose: architecture-neutral Hyper-V support built into the kernel image: global partition state, panic/crash reporting, per-CPU hypercall buffers, extended capability query, RNG seeding from ACPI `OEM0`, and default weak hooks for arch-specific or confidential-VM behavior.
- Key symbols/config: globals `hv_current_partition_id`, `hv_curr_partition_type`, `ms_hyperv`, `hv_vp_index`, `hyperv_pcpu_input_arg/output_arg`; sysctl `kernel/hyperv_record_panic_msg`; init/cleanup `hv_common_init()`, `hv_common_free()`, `hv_common_cpu_init()`, `hv_common_cpu_die()`; `hv_query_ext_cap()`, `hv_identify_partition_type()`, `hv_result_to_errno()/to_string()`.
- Dependencies/integration/risk/study notes: bridges arch code and drivers/hv users via exported globals and weak functions; panic-path behavior is nuanced because kmsg dumping and crash MSRs are conditionally combined; CPU init must manage decrypted hypercall pages carefully in isolated VMs, and the extended-capability cache is intentionally static and one-shot.

## `sources/bpf-next/drivers/hv/hv_debugfs.c`
- Purpose: debugfs-only fuzz/testing controls for Hyper-V devices, exposing per-device toggles and artificial microsecond delays on interrupt/message handling.
- Key symbols/config: root dentry `hv_debug_root`; `hv_debug_add_dev_dir()`, `hv_debug_rm_dev_dir()`, `hv_debug_init()`, `hv_debug_delay_test()`; file names `fuzz_test_state`, `fuzz_test_buffer_interrupt_delay`, `fuzz_test_message_delay`.
- Dependencies/integration/risk/study notes: operates on `struct hv_device` / `struct vmbus_channel` fields defined elsewhere and is consumed from normal event/message paths; risk is deliberate latency injection rather than correctness logic, and delay limits are capped at `1000` to bound disruption.

## `sources/bpf-next/drivers/hv/hv_kvp.c`
- Purpose: Key-Value Pair integration service driver that receives host KVP requests over VMBus, translates data/encodings, forwards requests to a userspace daemon via `hvutil_transport`, and returns responses to the host.
- Key symbols/config: version arrays `kvp_versions[]` and `fw_versions[]`; global serialized `kvp_transaction`; daemon registration state `dm_reg_value`; work items `kvp_timeout_work`, `kvp_host_handshake_work`, `kvp_sendkey_work`; conversion helpers `process_ib_ipinfo()`/`process_ob_ipinfo()`.
- Dependencies/integration/risk/study notes: tightly coupled to `hv_util.c` service wiring and `hv_utils_transport.*`; protocol correctness relies on the host’s single-outstanding-transaction model and this driver’s serialized state machine, so timeout/reset paths and utf16/utf8 conversions are the main study points.

## `sources/bpf-next/drivers/hv/hv_proc.c`
- Purpose: Hyper-V processor/partition management helpers for depositing memory, adding logical processors, creating VPs, notifying partition events, and probing LP existence through hypercalls.
- Key symbols/config: `HV_DEPOSIT_MAX`; `hv_call_deposit_pages()`, `hv_deposit_memory_node()`, `hv_result_needs_memory()`, `hv_call_add_logical_proc()`, `hv_call_create_vp()`, `hv_call_notify_all_processors_started()`, `hv_lp_exists()`.
- Dependencies/integration/risk/study notes: depends on `hyperv_pcpu_input_arg/output_arg`, page allocation/splitting, and Hyper-V status decoding from `hv_common.c`; notable risk is retry-on-insufficient-memory behavior that allocates/deposits additional pages, with IRQs disabled around actual hypercalls but not around memory allocation.

## `sources/bpf-next/drivers/hv/hv_snapshot.c`
- Purpose: VSS/backup integration service that negotiates IC versions, accepts snapshot/freeze/thaw/hot-backup requests from the host, forwards actionable operations to userspace, and replies when complete.
- Key symbols/config: version constants `VSS_VERSION`, `vss_versions[]`, `fw_versions[]`; single serialized `vss_transaction`; `vss_timeout_work`, `vss_handle_request_work`; `vss_send_op()`, `vss_respond_to_host()`, `hv_vss_onchannelcallback()`.
- Dependencies/integration/risk/study notes: uses the same `hvutil_transport` model as KVP but with a longer `VSS_FREEZE_TIMEOUT`; suspend handling is notable because `hv_vss_pre_suspend()` fabricates a THAW to userspace and forcibly resets state, so transaction ordering around suspend/resume is the main risk surface.

## `sources/bpf-next/drivers/hv/hv_trace.c`
- Purpose: tracepoint instantiation unit for Hyper-V/VMBus tracing.
- Key symbols/config: only includes `hyperv_vmbus.h`, defines `CREATE_TRACE_POINTS`, and includes `hv_trace.h`.
- Dependencies/integration/risk/study notes: build-time companion to `hv_trace.h`; no runtime logic beyond generating tracepoint definitions.

## `sources/bpf-next/drivers/hv/hv_trace.h`
- Purpose: tracepoint schema for VMBus protocol traffic and channel events, covering offers, rescinds, open/GPADL/version/modify responses, outbound requests, and channel scheduling/event notifications.
- Key symbols/config: event classes `vmbus_hdr_msg` and `vmbus_channel`; concrete events such as `vmbus_onoffer`, `vmbus_onopen_result`, `vmbus_negotiate_version`, `vmbus_send_modifychannel`, `vmbus_on_event`; uses `export_guid()` and prints relids, GUIDs, status codes, target VPs, etc.
- Dependencies/integration/risk/study notes: consumed throughout the Hyper-V VMBus code via `trace_*` calls; useful study anchor for runtime observability because it mirrors the protocol/control flow visible in `channel_mgmt.c` and `connection.c`.

## `sources/bpf-next/drivers/hv/hv_trace_balloon.h`
- Purpose: tracepoint schema specific to balloon-driver memory pressure/status reporting.
- Key symbols/config: single `TRACE_EVENT(balloon_status)` recording available/committed memory, `vm_memory_committed`, and pages ballooned/added/onlined.
- Dependencies/integration/risk/study notes: emitted from `post_status()` in `hv_balloon.c`; useful for validating balloon accounting and host-pressure reporting without adding separate instrumentation.

## `sources/bpf-next/drivers/hv/hv_util.c`
- Purpose: umbrella Hyper-V utility driver that binds multiple VMBus IC services: shutdown/restart/hibernate, time sync, heartbeat, KVP, and VSS, and also exposes a PTP clock backed by host time samples.
- Key symbols/config: per-service `hv_util_service` descriptors (`util_shutdown`, `util_timesynch`, `util_heartbeat`, `util_kvp`, `util_vss`); version arrays for shutdown/timesync/heartbeat; module param `timesync_implicit`; `util_probe()/remove()/suspend()/resume()`; service callbacks `shutdown_onchannelcallback()`, `timesync_onchannelcallback()`, `heartbeat_onchannelcallback()`.
- Dependencies/integration/risk/study notes: integrates subservice files (`hv_kvp.c`, `hv_snapshot.c`) and common helpers like `vmbus_prep_negotiate_resp()`; time sync is the most subtle path because host samples update wall clock and PTP state, with optional implicit sync when the guest lags.

## `sources/bpf-next/drivers/hv/hv_utils_transport.c`
- Purpose: kernel/userspace transport abstraction used by Hyper-V util services, supporting both misc char-device and connector/netlink delivery modes with reset/destroy semantics.
- Key symbols/config: global `hvt_list`; transport lifecycle `hvutil_transport_init()`, `hvutil_transport_send()`, `hvutil_transport_destroy()`; file ops `hvt_op_read/write/poll/open/release`; mode machine `HVUTIL_TRANSPORT_INIT/NETLINK/CHARDEV/DESTROY`.
- Dependencies/integration/risk/study notes: shared by KVP and VSS; only one outbound message buffer (`outmsg`) can be outstanding in char-device mode, and destroy/open/release interactions are synchronized with mutexes and a completion, making mode transitions and reset handling the key areas to study.

## `sources/bpf-next/drivers/hv/hv_utils_transport.h`
- Purpose: public interface and state definition for the util transport layer.
- Key symbols/config: `enum hvutil_transport_mode`; `struct hvutil_transport` fields for file ops, misc device, connector IDs, callbacks, message buffer, waitqueue, mutex, and release completion; prototypes for init/send/destroy.
- Dependencies/integration/risk/study notes: this header defines the concurrency model consumed by `hv_kvp.c`, `hv_snapshot.c`, and `hv_utils_transport.c`; the struct layout shows the transport is stateful and single-message-buffered rather than a queued multi-request channel.
