## `sources/bpf-next/include/target/iscsi/iscsi_target_core.h`
- Purpose: primary iSCSI target-core interface header. It fixes protocol defaults/sanity bounds, declares session/connection/command state machines, and defines the core in-memory objects that bridge iSCSI transport handling to generic target-core via embedded `struct se_cmd`.
- Important symbols/configuration: many protocol defaults such as `ISCSIT_VERSION`, timeout constants, `TA_*` / `NA_*` attribute defaults, and enum tables for connection/session/portal/command states. `session_get_next_ttt()` is the main inline helper, handing out non-`0xFFFFFFFF` transfer tags under `ttt_lock`.
- Key data structures: `iscsit_cmd` is the central per-command object with iSCSI sequencing counters, timers, queue refs, scatter-gather state, embedded `se_cmd`, and recovery metadata. `iscsit_conn` owns socket/thread/timer/login state and command queues. `iscsit_session` tracks CmdSN windowing, connection recovery lists, statistics counters, and target-core session linkage. `iscsi_portal_group`, `iscsi_tiqn`, `iscsi_np`, and ACL/auth structs model configfs-visible fabric objects.
- Dependencies/integration: depends on kernel socket/scheduler/list/timer primitives, SCSI iSCSI protocol types like `itt_t`, and generic target-core definitions from `target_core_base.h`. It includes `iscsi_target_stat.h`, so statistics groups are structurally part of node and target objects. External declarations show integration with transport-specific lookup and CPU-affinity logic.
- Risks/study notes: this is concurrency-heavy API surface with many locks, atomics, completions, timer flags, and cacheline alignment markers. State is split across multiple enums and flags, so recovery/logout/login paths likely depend on exact transitions. Note the typo-like macro `NA_DATAOUT_TIMEOUT_MIX` and comments that encode behavioral policy; these defaults matter when reading configfs code and login negotiation.

## `sources/bpf-next/include/target/iscsi/iscsi_target_stat.h`
- Purpose: statistics-facing companion header for iSCSI target objects, especially configfs-exported session/login/logout/error counters.
- Important symbols/configuration: extern `config_item_type` declarations define default configfs groups for WWN/session stats. Error/login failure codes such as `ISCSI_SESS_ERR_DIGEST` and `ISCSI_LOGIN_FAIL_AUTHENTICATE` are the public taxonomy for stats updates.
- Key data structures: `iscsi_sess_err_stats`, `iscsi_login_stats`, and `iscsi_logout_stats` all embed spinlocks around mutable counters and “last failure” fields. Login stats also preserve initiator socket address/family and initiator name.
- Dependencies/integration: relies on `ISCSI_IQN_LEN` from the core header inclusion chain; intended to be embedded into `iscsi_tiqn` and exposed through configfs/stat code referenced by the extern `config_item_type`s.
- Risks/study notes: stats structures are cacheline aligned and lock-protected, implying frequent update paths. “Last failure” fields capture significant debugging context but also create races if read without locking in implementation code.

## `sources/bpf-next/include/target/iscsi/iscsi_transport.h`
- Purpose: transport abstraction layer for iSCSI fabrics. It defines the vtable that concrete transports register and the cross-file function declarations used by transport and protocol code.
- Important symbols/configuration: `struct iscsit_transport` contains hooks for NP setup/accept/free, login RX/TX, immediate/response queues, Data-Out/Data-In/status handling, PDU transmit, unmap, parameter validation, R2T tag assignment, and supported protection ops. `iscsit_priv_cmd()` exposes transport-private tail storage placed after `struct iscsit_cmd`.
- Dependencies/integration: directly includes `iscsi_target_core.h`, so transports operate on `iscsit_cmd`, `iscsit_conn`, `iscsi_np`, `iscsi_login`, and `iscsi_r2t`. It also binds to generic target-core protection via `enum target_prot_op`.
- Integration role: exported functions show module boundaries: transport registration in `iscsi_target_transport.c`, protocol/command handling in `iscsi_target.c`, ERL0/ERL1 helpers, utility allocation/release helpers, negotiation, login, and parameter parsing.
- Risks/study notes: transport drivers must implement a broad contract correctly; ownership and completion semantics are spread across queue, xmit, and free hooks. `priv_size` plus `iscsit_priv_cmd()` means ABI/layout assumptions matter when allocating command objects.

## `sources/bpf-next/include/target/target_core_backend.h`
- Purpose: backend-device contract for target-core. It describes how storage backends attach HBAs, allocate/configure devices, parse/execute SCSI commands, expose configfs attributes, and report device capabilities.
- Important symbols/configuration: `TRANSPORT_FLAG_PASSTHROUGH*` declare backend behavior classes. `struct target_backend_ops` is the main vtable with lifecycle, configfs, command parsing, geometry/capability, protection-information, and attribute group hooks. `struct exec_cmd_ops` narrows execution callbacks used by SBC parsing.
- Dependencies/integration: builds on `target_core_base.h` for `se_device`, `se_cmd`, `sense_reason_t`, PR/TMR enums, and T10 structures. Helper declarations like `spc_parse_cdb()`, `sbc_parse_cdb()`, and `transport_generic_map_mem_to_cmd()` are reusable core services for backend implementations.
- Integration role: backends register through `transport_backend_register()`, then target-core uses their ops to configure devices and drive command execution/completion paths.
- Risks/study notes: the interface mixes configfs administration, inquiry/VPD emulation, and data path execution, so backend implementations must preserve cross-field consistency. Protection-information callbacks (`init_prot`, `format_prot`, `free_prot`) and passthrough flags are especially sensitive because they change command handling semantics.

## `sources/bpf-next/include/target/target_core_base.h`
- Purpose: foundational target-core object model and constants. It defines generic SCSI target command/session/device/HBA/LUN/ACL state, sense taxonomies, protection enums, persistent reservation state, ALUA state, and many inline helpers.
- Important symbols/configuration: large set of protocol constants (`TRANSPORT_SENSE_BUFFER`, inquiry/VPD sizes, device attribute defaults `DA_*`). Core enums include `transport_state_table`, `se_cmd_flags_table`, `tcm_sense_reason_table`, task management request/response enums, and protection operation/type enums.
- Key data structures: `se_cmd` is the generic command object with execution/completion callbacks, SG/protection mappings, command state, sense state, and per-command work/kref fields. `se_session`, `se_node_acl`, `se_portal_group`, `se_lun`, `se_device`, and `se_hba` form the target-core hierarchy. T10 structures (`t10_alua*`, `t10_vpd`, `t10_wwn`, `t10_pr_registration`, `t10_reservation`) encode standards-level metadata and reservation state.
- Dependencies/integration: depends on configfs, DMA direction, refcounting, semaphores, completions, per-cpu refs, and sbitmap tags. It is the substrate consumed by iSCSI core headers and by backend/fabric ops headers in this work item.
- Risks/study notes: this header encodes a lot of implicit invariants. `se_cmd` alone mixes frontend fabric state, backend execution state, reservation/protection state, and memory mapping state, so lifecycle bugs are plausible. Inline helpers like `target_free_tag()` and atomic barrier wrappers show that ordering is important, not just raw refcounts.

## `sources/bpf-next/include/target/target_core_fabric.h`
- Purpose: fabric-driver contract for target-core. It describes how front-end protocols such as iSCSI integrate with configfs, sessions, command submission/completion, and ACL/TPG management.
- Important symbols/configuration: `struct target_core_fabric_ops` is the main fabric vtable. It covers identity (`fabric_alias`, `fabric_name`), configfs object factories, demo/protection policy queries, session lifecycle, queueing/completion hooks, and feature flags like `write_pending_must_be_called`, `direct_compl_supp`, and `direct_submit_supp`.
- Dependencies/integration: depends on `target_core_base.h` for all generic target objects and enums. Exported helpers handle session allocation/registration, command initialization/submission, TMR setup, ACL lookup, LUN mapping, and SG allocation.
- Integration role: fabrics register with `target_register_template()`, instantiate WWNs/TPGs/NPs/ACLs via configfs, then submit `se_cmd`s into target-core with `target_submit*()` helpers. `target_reverse_dma_direction()` is an important semantic adapter between target-core’s data-direction convention and DMA-mapping expectations.
- Risks/study notes: the vtable spans control plane and data plane, so fabric bugs can surface as configfs errors, wrong ACL exposure, or I/O corruption. The comments around `max_data_sg_nents`, direct completion, and write-pending behavior are essential because they alter core scheduling assumptions.

## `sources/bpf-next/include/trace/bpf_probe.h`
- Purpose: tracepoint-to-BPF glue generated during tracepoint definition when `CONFIG_BPF_EVENTS` is enabled. It creates BPF raw tracepoint callback wrappers and compile-time type/layout checks.
- Important symbols/configuration: `__CAST_TO_U64` and `CAST_TO_U64(...)` normalize tracepoint arguments into `u64` slots for `bpf_trace_runN`. `__BPF_DECLARE_TRACE` and `__BPF_DECLARE_TRACE_SYSCALL` generate wrapper callbacks; the syscall form adds `might_fault()`. `__DEFINE_EVENT` and `DEFINE_EVENT_WRITABLE` build `bpf_raw_event_map` entries in `__bpf_raw_tp_map`.
- Dependencies/integration: depends on tracepoint macro environment, `linux/args.h`, and generated `stage6_event_callback.h`. It is included from `define_trace.h` after tracepoint headers are reread, so it participates in the trace-event codegen pipeline.
- Risks/study notes: hard limit of 12 arguments is explicit. Writable tracepoints get a `BUILD_BUG_ON_ZERO` size check against the first argument type, so ABI drift in tracepoint prototypes is intentionally made compile-fatal. Small-struct casting via `memcpy` is subtle and worth checking when tracing non-scalar arguments.

## `sources/bpf-next/include/trace/define_custom_trace.h`
- Purpose: alternate tracepoint codegen wrapper for “custom trace events” gated by `CREATE_CUSTOM_TRACE_EVENTS`.
- Important symbols/configuration: it neutralizes `TRACE_CUSTOM_EVENT` and `DEFINE_CUSTOM_EVENT`, derives `TRACE_INCLUDE_FILE` / `TRACE_INCLUDE_PATH`, forces `TRACE_CUSTOM_MULTI_READ`, rereads the trace header, and conditionally includes `<trace/trace_custom_events.h>` when `TRACEPOINTS_ENABLED`.
- Dependencies/integration: relies on the same include-path convention as normal trace generation but targets custom event macros instead of `TRACE_EVENT`. The final `CREATE_CUSTOM_TRACE_POINTS` define signals that more trace files may still be processed.
- Risks/study notes: this is pure macro plumbing; correctness depends on the including trace header setting the expected macros. Header recursion control and cleanup macros are the main things to verify if custom trace definitions misbehave.

## `sources/bpf-next/include/trace/define_remote_events.h`
- Purpose: macro framework for declaring “remote events” with both printable handlers and metadata tables describing fields/format strings.
- Important symbols/configuration: `REMOTE_EVENT_INCLUDE()` locates the remote event definition file. `remote_printk` multiplexes formatting helpers by arg count. The first `REMOTE_EVENT` pass emits `remote_event_print_*()` functions; the second emits `trace_event_fields[]`, printable format strings, and `struct remote_event` instances placed in an optional section.
- Dependencies/integration: depends on `trace_events.h`, `trace_remote_event.h`, `trace_seq.h`, and a consumer-supplied `REMOTE_EVENT_INCLUDE_FILE`. Uses `re_field()` macros in the included file to describe exported field metadata.
- Risks/study notes: this is two-pass macro metaprogramming, so included files must be written to both passes’ expectations. `REMOTE_EVENT_SECTION` affects linker placement, which matters for discovery/registration of generated remote events.

## `sources/bpf-next/include/trace/define_trace.h`
- Purpose: standard Linux tracepoint instantiation wrapper. When `CREATE_TRACE_POINTS` is defined in one TU, this header turns declarative `TRACE_EVENT` macros into actual `DEFINE_TRACE*` instances and associated helpers.
- Important symbols/configuration: it remaps `TRACE_EVENT`, `DEFINE_EVENT`, `DECLARE_TRACE`, syscall/event variants, and optional Rust trace helper generation. It computes `TRACE_INCLUDE_FILE` / `TRACE_INCLUDE_PATH`, rereads the event header with `TRACE_HEADER_MULTI_READ`, then includes `<trace/trace_events.h>`, `<trace/perf.h>`, and `<trace/bpf_probe.h>` under `TRACEPOINTS_ENABLED`.
- Dependencies/integration: central part of the kernel trace event build pipeline; all event headers in this manifest end with `#include <trace/define_trace.h>`.
- Risks/study notes: ordering is critical. Event headers must keep declarations inside include guards and the final include outside them. The header also temporarily redefines macros and later cleans them up, so mismatched custom macro state can cause opaque build failures.

## `sources/bpf-next/include/trace/events/9p.h`
- Purpose: tracepoint definitions for the 9P client protocol, covering request/response flow, protocol dumps, and fid reference tracking.
- Important symbols/configuration: macro tables `P9_MSG_T` and `P9_FID_REFTYPE` define exported enums and printable symbolic mappings. Tracepoints are `9p_client_req`, `9p_client_res`, `9p_protocol_dump`, and `9p_fid_ref`. `P9_PROTO_DUMP_SZ` caps dumped payload bytes at 32.
- Dependencies/integration: depends on `linux/tracepoint.h` and 9P types such as `struct p9_client`, `struct p9_fcall`, and `struct p9_fid`. Final inclusion of `define_trace.h` instantiates the tracepoints in one compilation unit.
- Integration role: request/response events log client pointer, message type, tag, and error. Protocol dump snapshots raw `pdu->sdata`. Fid ref tracing logs `fid->fid` plus `refcount_read(&fid->count)`.
- Risks/study notes: tracepoint names beginning with a digit are unusual but valid as macro arguments/stringified names. Protocol dump length is bounded, but copied directly from live PDU data, so it is useful for wire debugging rather than full-message reconstruction.

## `sources/bpf-next/include/trace/events/afs.h`
- Purpose: extensive AFS/YFS tracepoint suite for RPC lifecycle, directory edits, callback handling, server/cell/volume refs, probe rotation, file locking, and protocol errors.
- Important symbols/configuration: a large number of enums and symbolic maps are declared in macro lists, then exported with `TRACE_DEFINE_ENUM`. Tracepoints span call receive/send/state, FS/VL call creation helpers, directory validation/editing, callback/vnode invalidation, I/O and protocol errors, flock operations/events, server/volume/cell/alist/estate refs, FS/VL probes, and server rotation.
- Dependencies/integration: depends on `linux/tracepoint.h` plus many AFS/RxRPC domain structs referenced in prototypes and `TP_fast_assign` blocks. This header is primarily observability surface for AFS internals rather than an API boundary.
- Integration role: the tracepoints encode rich domain identifiers such as `debug_id`, `afs_fid`, `sockaddr_rxrpc`, and operation IDs, often with symbolic rendering split between AFS and YFS op spaces.
- Risks/study notes: very dense macro content; compile errors are likely if any referenced enum or struct field changes. String copies are often truncated to 23 chars into fixed arrays. Because many traces access nested live state (`op->fetch.subreq`, `call->peer`, etc.), lifetime assumptions in call sites matter.

## `sources/bpf-next/include/trace/events/alarmtimer.h`
- Purpose: tracepoints for alarmtimer activity, especially suspend alarm selection and generic alarm start/cancel/fire events.
- Important symbols/configuration: exports alarm type enums and `show_alarm_type()` formatter. `alarmtimer_suspend` exists only under `CONFIG_RTC_CLASS`. `DECLARE_EVENT_CLASS(alarm_class)` is reused by `alarmtimer_fired`, `alarmtimer_start`, and `alarmtimer_cancel`.
- Dependencies/integration: depends on `linux/alarmtimer.h`, `linux/rtc.h`, and `linux/tracepoint.h`. Trace data is pulled from `struct alarm` and its timer node expiration fields.
- Risks/study notes: the alarm type print helper treats types as bit flags by shifting `1 << type`; that matches the formatter API but is easy to misread. Suspend tracing is conditionally compiled, so consumers cannot assume event presence across configs.

## `sources/bpf-next/include/trace/events/amdxdna.h`
- Purpose: tracepoints for AMD XDNA driver debugging, job scheduling, mailbox traffic, and IRQ handling.
- Important symbols/configuration: `amdxdna_debug_point` logs a named numeric checkpoint and string. `xdna_job` logs scheduler fence context/seqno plus a driver sequence. `xdna_mbox_msg` is a reusable event class instantiated for `mbox_set_tail` and `mbox_set_head`. `mbox_irq_handle` logs mailbox IRQ handling.
- Dependencies/integration: depends on `drm/gpu_scheduler.h` and `linux/tracepoint.h`. It uses `drm_sched_job->s_fence->finished` fields, so it is tied to DRM scheduler fence layout.
- Risks/study notes: these are lightweight driver-centric traces but read nested fence pointers directly; nullability/lifetime must be guaranteed by call sites. Format strings mix `%llu` and `%lld` for sequence values, so signedness should be checked if those types change.

## `sources/bpf-next/include/trace/events/asoc.h`
- Purpose: tracepoints for ALSA SoC DAPM power sequencing and jack reporting.
- Important symbols/configuration: event classes cover DAPM context (`snd_soc_dapm`), card-level start/done (`snd_soc_dapm_basic`), widget-level power/events (`snd_soc_dapm_widget`), path walking (`snd_soc_dapm_path`), connection count (`snd_soc_dapm_connected`), and jack IRQ/report/notify. `DAPM_ARROW()` and `DAPM_DIRECT` drive path formatting.
- Dependencies/integration: depends on `linux/ktime.h`, `linux/tracepoint.h`, and sound subsystem headers for jack/PCM/DAPM types. Uses helpers like `snd_soc_dapm_to_card()` and `snd_pcm_direction_name()`.
- Risks/study notes: several traces stringify component/card/widget names, which makes them high value for topology debugging. `snd_soc_dapm_path` stores pointers cast to `int`, which is only for truthiness/display but is a type-width smell on 64-bit systems.

## `sources/bpf-next/include/trace/events/avc.h`
- Purpose: single SELinux audit tracepoint for audited AVC decisions.
- Important symbols/configuration: `selinux_audited` records requested/denied/audited masks, result code, and source/target contexts plus target class as strings.
- Dependencies/integration: depends on `linux/tracepoint.h` and `struct selinux_audit_data` supplied by SELinux code. It is a narrow observability hook rather than a generic event class framework.
- Risks/study notes: trace payload includes security context strings, so it is sensitive from a diagnostics/privacy perspective. Straightforward header otherwise.

## `sources/bpf-next/include/trace/events/bcache.h`
- Purpose: tracepoints for bcache request flow, journaling, btree operations, GC, allocation, invalidation, and writeback.
- Important symbols/configuration: reusable event classes for requests, bios, keys (`struct bkey`), btree nodes, and cache sets support a broad set of concrete events such as `bcache_request_start/end`, `bcache_read`, `bcache_write`, journal events, btree read/write/split/root updates, allocator events, and writeback collisions. Printed fields prominently use `KEY_*` macros and bucket computations like `PTR_BUCKET_NR`.
- Dependencies/integration: depends on `linux/tracepoint.h` and bcache-internal structs/macros (`struct bcache_device`, `struct cache_set`, `struct btree`, `struct cache`, `KEY_INODE`, `GC_SECTORS_USED`, etc.), so it is tightly coupled to implementation internals.
- Risks/study notes: some field naming is potentially misleading, e.g. `orig_sector` in `bcache_request` is declared as `dev_t` but assigned a sector expression. Many traces assume internal macro semantics and struct layout stability; they are useful for studying cache lifecycle and GC behavior.

## `sources/bpf-next/include/trace/events/block.h`
- Purpose: the main block-layer tracepoint header, covering buffer-head activity, request/bio queueing/completion/merging/remapping, plugging, splitting, zone operations, and zoned write plugging.
- Important symbols/configuration: reusable classes `block_buffer`, `block_rq_completion`, `block_rq`, `block_bio`, `block_unplug`, and `block_zwplug` drive a large standard event set. Helpers include `RWBS_LEN` and `IOPRIO_CLASS_STRINGS`. Many print formats use `blk_fill_rwbs()` plus I/O priority decomposition.
- Dependencies/integration: depends on block-layer headers (`blktrace_api.h`, `blkdev.h`, `buffer_head.h`) and task current-comm capture. Event presence partly depends on config such as `CONFIG_BUFFER_HEAD`.
- Integration role: these tracepoints are foundational observability ABI for block I/O, exposing request sectors, sizes, remaps, completion statuses, and zone-specific activity.
- Risks/study notes: this is effectively tracing ABI surface, so field shape stability matters. Some events intentionally use placeholder dynamic `cmd` arrays of size 1 and set them empty, showing compatibility with older blktrace-style formatting without carrying full command payloads.

## `sources/bpf-next/include/trace/events/bpf_test_run.h`
- Purpose: tracepoints for BPF self-test / test-run infrastructure, including a trigger tracepoint and a finish event that can optionally be writable.
- Important symbols/configuration: `bpf_trigger_tp` logs a nonce. `bpf_test_finish` is declared as an event class over `int *err`; `BPF_TEST_RUN_DEFINE_EVENT` maps to `DEFINE_EVENT_WRITABLE` when available, otherwise plain `DEFINE_EVENT`, and uses `sizeof(int)` as writable payload size.
- Dependencies/integration: depends on `linux/tracepoint.h` and `define_trace.h`. It is specifically designed to interact with the writable-tracepoint support paths in `bpf_probe.h`.
- Risks/study notes: the event prototype takes a pointer but stores dereferenced `*err`, so the actual writable-buffer contract depends on trace infrastructure matching that first-argument layout. This header is a good study companion to `bpf_probe.h`.

## `sources/bpf-next/include/trace/events/bridge.h`
- Purpose: bridge-layer tracepoints for FDB and MDB events.
- Important symbols/configuration: events include `br_fdb_add`, `br_fdb_external_learn_add`, `fdb_delete`, `br_fdb_update`, and `br_mdb_full`. They capture bridge device/port names, MAC addresses, VLAN IDs, netlink flags, and multicast group/source addressing.
- Dependencies/integration: depends on `linux/netdevice.h`, `linux/tracepoint.h`, and directly includes bridge-private internals via `../../../net/bridge/br_private.h`, so it is tightly coupled to in-tree bridge implementation structures like `net_bridge`, `net_bridge_port`, `net_bridge_fdb_entry`, and `br_ip`.
- Integration role: FDB traces focus on learn/add/update/delete flows; `br_mdb_full` serializes either MAC, IPv4-mapped, or IPv6 multicast identifiers depending on `group->proto`.
- Risks/study notes: IPv6 handling is inside `#if IS_ENABLED(CONFIG_IPV6)`, so the `else` branch is config-sensitive. `br_mdb_full` overloads output fields by address family, which is compact but requires readers to interpret `af` correctly.
