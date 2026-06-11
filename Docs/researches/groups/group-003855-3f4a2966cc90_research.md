## `sources/bpf-next/include/trace/events/btrfs.h`
- Purpose: very large Btrfs tracepoint definition header covering transactions, inode lifecycle, extent maps, file extents, ordered extents, writeback, sync, block groups, delayed refs, chunk allocation, COW, space reservation/flush, free-extent search, extent-state lifetime, workqueues, qgroups, prelim refs, extent I/O trees, space-info accounting, tree locks, RAID56 I/O, and extent-map shrinker activity.
- Important symbols/configuration: `show_*` formatter macros convert Btrfs enums/flags to stable strings; `FLUSH_ACTIONS`, `FI_TYPES`, `QGROUP_RSV_TYPES`, `IO_TREE_OWNER`, `FLUSH_STATES` are exported with `TRACE_DEFINE_ENUM()` before being remapped to printable tables; `TP_STRUCT__entry_btrfs`, `TP_fast_assign_btrfs`, and `TP_printk_btrfs` standardize an FSID prefix on most events.
- Dependencies: includes `linux/writeback.h`, `linux/tracepoint.h`, `trace/events/mmflags.h`; relies heavily on Btrfs internal helpers/macros (`btrfs_root_id`, `btrfs_ino`, `BTRFS_I`, `btrfs_file_extent_*`, `btrfs_header_*`, block-rsv counters, shrinker state).
- Integration role: this is tracing ABI surface for Btrfs. Reusable event classes (`btrfs__inode`, `btrfs__ordered_extent`, `btrfs__work`, `btrfs__block_group`, etc.) minimize duplication while keeping field layouts stable for perf/ftrace/BPF consumers.
- Risks: tracepoint fields expose many internal structure details; changes to enum values, flag names, or field widths are ABI-sensitive. Some events intentionally avoid dereferencing freed objects (`btrfs__work__done`). There are a few conditional/null-safe patterns (`TRACE_EVENT_CONDITION`, zeroed FSID, nullable roots/inodes) that matter when reading traces.
- Study notes: good entry points are the common wrappers/macros first, then event clusters by subsystem. The file also shows common kernel tracing patterns: enum export pass, event classes, dynamic strings, and “print only” symbolic decoding.

## `sources/bpf-next/include/trace/events/cachefiles.h`
- Purpose: tracepoint catalog for CacheFiles object lifecycle, lookup/create/remove operations, coherency checks, read preparation, I/O, truncation, error paths, and on-demand cache protocol messages.
- Important symbols/configuration: multiple local enums (`cachefiles_obj_ref_trace`, `fscache_why_object_killed`, `cachefiles_coherency_trace`, `cachefiles_trunc_trace`, `cachefiles_prepare_read_trace`, `cachefiles_error_trace`) are defined once and exported with `TRACE_DEFINE_ENUM`; mapping macros like `cachefiles_obj_ref_traces` and `cachefiles_error_traces` provide readable output.
- Dependencies: includes only `linux/tracepoint.h`, but trace bodies depend on CacheFiles/FSCACHE types and helpers such as `struct cachefiles_object`, `struct cachefiles_msg`, `enum netfs_io_source`, `netfs_sreq_sources`, dentry/inode helpers, and endian conversion for inline aux data.
- Integration role: exposes CacheFiles state transitions and failures in a format suitable for correlating cache object IDs, backing inode numbers, and userland on-demand operations.
- Risks: many events dereference nested members (`obj->cookie->inline_aux`, `volume->vcookie`, `msg/load` structs) and assume valid call-site discipline. Object pointers may be nullable in some events and are explicitly guarded; readers should not assume all IDs are present.
- Study notes: the file is organized by trace domain: refcounting, VFS object operations, coherency, read path, error reporting, then on-demand protocol. The short symbolic strings are intentionally compact for live trace readability.

## `sources/bpf-next/include/trace/events/capability.h`
- Purpose: defines a single `cap_capable` tracepoint for capability checks in `commoncap.c`.
- Important symbols/configuration: fields capture `cred`, `target_ns`, `capable_ns`, capability number, and return code; `capable_ns` is explicitly nulled unless the check succeeded (`ret == 0`).
- Dependencies: `linux/cred.h`, `linux/tracepoint.h`, `linux/user_namespace.h`.
- Integration role: provides a stable hook for observing capability decisions across user namespaces without embedding policy logic in tracers.
- Risks: output is pointer-heavy and intentionally low-level; consumers must interpret namespace pointers and numeric capability IDs elsewhere. The success-only `capable_ns` assignment changes semantics of the raw argument.
- Study notes: this is a minimal example of a tracepoint used as a security/audit observation hook rather than a broad subsystem telemetry surface.

## `sources/bpf-next/include/trace/events/ceph.h`
- Purpose: Ceph filesystem tracepoints for MDS client request submission/suspend/resume/send/complete and cap handling.
- Important symbols/configuration: `ceph_mdsc_suspend_reason` enum is generated from the `ceph_mdsc_suspend_reasons` macro, exported with `TRACE_DEFINE_ENUM`, then remapped for printing; request events consistently log request TID/op, with optional inode-derived `ino/snap`.
- Dependencies: `linux/tracepoint.h`; trace bodies rely on Ceph types/helpers such as `struct ceph_mds_request`, `struct ceph_mds_session`, `ceph_mds_op_name()`, `ceph_cap_op_name()`, `ceph_ino()`, `ceph_snap()`.
- Integration role: instruments the MDS request state machine and capability message handling, which are critical for diagnosing latency, suspension reasons, and per-MDS routing.
- Risks: the include guard helper macro name is `__NETFS_DECLARE_TRACE_ENUMS_ONCE_ONLY`, which is notable because it is broader than Ceph-specific naming. Consumers should also note that `mds` is `-1` when no session is available.
- Study notes: the file is intentionally small and request-centric; latency is captured as `r_end_latency - r_start_latency`, so callers must maintain those timestamps correctly.

## `sources/bpf-next/include/trace/events/cgroup.h`
- Purpose: tracepoints for cgroup root lifecycle, cgroup create/remove/rename/freeze, task migration, cgroup notifications, and rstat lock activity.
- Important symbols/configuration: reusable event classes `cgroup_root`, `cgroup`, `cgroup_migrate`, `cgroup_event`, and `cgroup_rstat` normalize output around hierarchy ID, cgroup ID, level, and path.
- Dependencies: `linux/cgroup.h`, `linux/tracepoint.h`.
- Integration role: provides structural and control-plane visibility into cgroup hierarchy changes and accounting lock contention, rather than resource-usage stats themselves.
- Risks: `threadgroup` is accepted by migration events but not recorded, so trace consumers cannot distinguish threadgroup semantics from these records alone. Path strings are caller-provided, so interpretation depends on call-site correctness.
- Study notes: useful for studying how kernel trace events reuse event classes to keep a consistent schema across several lifecycle operations.

## `sources/bpf-next/include/trace/events/clk.h`
- Purpose: tracepoints for common clock framework operations: enable/disable, prepare/unprepare, rate changes, rate ranges, parent switching, phase changes, duty cycle changes, and rate-request negotiation.
- Important symbols/configuration: event classes are grouped by payload shape: `clk`, `clk_rate`, `clk_rate_range`, `clk_parent`, `clk_phase`, `clk_duty_cycle`, and `clk_rate_request`.
- Dependencies: `linux/tracepoint.h`; relies on clock core structures and helpers like `clk_hw_get_name()`.
- Integration role: exposes clock topology and configuration changes in a compact, string-based form centered on `core->name` and parent names.
- Risks: traces are name-based rather than pointer-based, so duplicate clock names would reduce uniqueness. `clk_rate_request` tolerates null `core`/`best_parent_hw` by printing `"none"`.
- Study notes: good illustration of how a subsystem with many similar operations can factor tracing into several small, composable event classes.

## `sources/bpf-next/include/trace/events/cma.h`
- Purpose: tracepoints for CMA allocation lifecycle: release, allocation start, allocation finish, and busy-retry.
- Important symbols/configuration: all events key on CMA region `name`, PFN/page, allocation count, and alignment; `cma_alloc_start` additionally logs requested, available, and total counts.
- Dependencies: `linux/types.h`, `linux/tracepoint.h`.
- Integration role: gives a lightweight view into contiguous-memory pressure and allocation outcomes for CMA users.
- Risks: events expose both PFN and `struct page *`; pointer values are useful for correlation but not stable identities across runs. No enum/string conversion is needed, so traces are straightforward numeric state dumps.
- Study notes: this file is a minimal subsystem-specific tracing surface with no event classes, useful as a contrast to larger trace headers.

## `sources/bpf-next/include/trace/events/compaction.h`
- Purpose: tracepoints for memory compaction scanning, migration, begin/end, suitability/defer decisions, and `kcompactd` wake/sleep behavior.
- Important symbols/configuration: `mm_compaction_isolate_template`, `mm_compaction_suitable_template`, `mm_compaction_defer_template`, and `kcompactd_wake_template` factor shared field layouts; `COMPACTION_STATUS`, `ZONE_TYPE`, and `show_gfp_flags()` come from included MM tracing helpers.
- Dependencies: `linux/types.h`, `linux/list.h`, `linux/tracepoint.h`, `trace/events/mmflags.h`; much of the file is gated by `#ifdef CONFIG_COMPACTION`.
- Integration role: exposes compaction control-flow decisions and scan progress, which matters for diagnosing high-order allocation failures and background compaction behavior.
- Risks: event availability depends on `CONFIG_COMPACTION`; field names like `classzone_idx` are preserved in output for ABI reasons even though the source comment says the internal name changed.
- Study notes: the comments explicitly show ABI preservation concerns. This file is useful for studying how tracepoints survive internal renames without breaking userspace.

## `sources/bpf-next/include/trace/events/context_tracking.h`
- Purpose: two trace events, `user_enter` and `user_exit`, for kernel/userspace context tracking transitions.
- Important symbols/configuration: both reuse the trivial `context_tracking_user` event class with a dummy integer because the trace framework requires arguments/fields.
- Dependencies: `linux/tracepoint.h`.
- Integration role: marks boundary transitions around syscalls/exceptions; payload is intentionally empty because timing/order is the interesting signal.
- Risks: the dummy field has no semantic value. Consumers should treat the event name itself as the signal.
- Study notes: a good example of tracepoints used purely as markers.

## `sources/bpf-next/include/trace/events/coredump.h`
- Purpose: single `coredump` tracepoint emitted when a coredump attempt starts.
- Important symbols/configuration: captures triggering signal and `current->comm` into a fixed `TASK_COMM_LEN` array.
- Dependencies: `linux/sched.h`, `linux/tracepoint.h`.
- Integration role: provides a stable observation point at coredump start for monitoring/forensics tools.
- Risks: only signal and task name are logged; no PID, executable path, or outcome is included here. The comment describes interface stability, so field changes would be ABI-sensitive.
- Study notes: the header is intentionally narrow and documentation-heavy, signaling that the tracepoint is meant as a public monitoring hook.

## `sources/bpf-next/include/trace/events/cpuhp.h`
- Purpose: tracepoints for CPU hotplug step entry/exit, including multi-instance callbacks.
- Important symbols/configuration: `cpuhp_enter`, `cpuhp_multi_enter`, and `cpuhp_exit` log CPU, target/state, step index, callback function pointer, and return code where applicable.
- Dependencies: `linux/tracepoint.h`.
- Integration role: instruments CPU hotplug state-machine execution, especially callback dispatch ordering.
- Risks: `cpuhp_multi_enter` accepts a `node` argument but does not record it, so per-node callback identity is lost in the trace. Function pointers are printed symbolically, which depends on kallsyms availability.
- Study notes: useful for correlating hotplug failures to a specific step and callback.

## `sources/bpf-next/include/trace/events/csd.h`
- Purpose: tracepoints around `smp_call_function*` queueing and execution.
- Important symbols/configuration: `csd_queue_cpu` records target CPU, callsite, callback, and `call_single_data_t`; `csd_function_entry/exit` share the `csd_function` event class for the callback execution phase.
- Dependencies: `linux/tracepoint.h`.
- Integration role: provides visibility into cross-CPU function dispatch and completion correlation via the `csd` pointer.
- Risks: largely pointer/symbol based; practical usefulness depends on symbol resolution and matching queue/entry/exit by `csd`.
- Study notes: the split between queue-time and execution-time events is the main structure to follow.

## `sources/bpf-next/include/trace/events/damon.h`
- Purpose: DAMON/DAMOS tracepoints for scheme statistics, estimated size (`esz`), per-region scheme application, monitor interval tuning, and aggregation output.
- Important symbols/configuration: `damos_before_apply` is conditional and only emits when `do_trace` is true; `damos_stat_after_apply_interval` records detailed counters from `struct damos_stat`.
- Dependencies: `linux/damon.h`, `linux/types.h`, `linux/tracepoint.h`.
- Integration role: exposes DAMON policy evaluation and region activity summaries for memory-monitoring/optimization workflows.
- Risks: `damos_before_apply` converts `nr_accesses_bp` by dividing by `10000`, so the trace exports a derived value, not the raw basis-point field. In `damos_stat_after_apply_interval`, the format string label repeats `sz_tried` where the payload is actually `sz_applied`.
- Study notes: this file mixes raw measurements and presentation-layer derivations; those conversions are important when validating trace output against in-memory structs.

## `sources/bpf-next/include/trace/events/devfreq.h`
- Purpose: tracepoints for devfreq frequency changes and monitor polling snapshots.
- Important symbols/configuration: `devfreq_frequency` logs old/new frequency and computes a percentage load from `busy_time/total_time`; `devfreq_monitor` records current frequency, polling interval, and the same derived load.
- Dependencies: `linux/devfreq.h`, `linux/tracepoint.h`.
- Integration role: provides a simple performance/power telemetry surface for devfreq governors and device drivers.
- Risks: load is derived and saturates to `0` when `total_time == 0`; no raw governor name or decision reason is captured.
- Study notes: both events lean on `dev_name(&devfreq->dev)` as the primary identity, which is typical for device-oriented tracing.

## `sources/bpf-next/include/trace/events/devlink.h`
- Purpose: devlink tracepoints for hardware messages/errors, health reports/state transitions, and trap reports; compiled only when `CONFIG_NET_DEVLINK` is enabled.
- Important symbols/configuration: normal tracepoint definitions live under `IS_ENABLED(CONFIG_NET_DEVLINK)`; otherwise the header provides stub inline trace functions for `trace_devlink_hwmsg()` and `trace_devlink_hwerr()`.
- Dependencies: `linux/device.h`, `net/devlink.h`, `linux/tracepoint.h`.
- Integration role: exposes driver- and device-identified telemetry with bus name, device name, driver name, and message-specific payloads. `devlink_hwmsg` uses a dynamic byte array for hardware message contents.
- Risks: ABI differs by config in the sense that tracing disappears behind stubs when devlink is disabled. `devlink_trap_report` accepts `skb` but does not record packet contents, only metadata and interface name.
- Study notes: the conditional stub pattern is important: call sites can always invoke the trace helpers without extra `#ifdef`s.

## `sources/bpf-next/include/trace/events/dlm.h`
- Purpose: extensive DLM tracepoint surface for lock/unlock operations, AST/BAST callbacks, RCOM/message send/receive, plock operations, and generic send/recv outcomes.
- Important symbols/configuration: many `show_*` macros decode lock flags/modes, DLM status-block flags, message header/version/type, and RCOM types; dynamic arrays are used for resource names and message payload tails (`m_extra`, `rc_buf`).
- Dependencies: `linux/dlm.h`, `linux/dlmconstants.h`, `uapi/linux/dlm_plock.h`, `linux/tracepoint.h`, plus direct inclusion of `fs/dlm/dlm_internal.h`.
- Integration role: this is a protocol- and state-machine-oriented tracing ABI for cluster lock management, exposing both high-level API operations and low-level wire/message content.
- Risks: highly ABI-sensitive because field layouts mirror on-wire DLM structures after endian conversion. Several events copy variable-length buffers based on message header lengths, so correctness depends on validated input sizes at call sites. `dlm_lock_end` rewrites some kernel-lock errors to zero for trace semantics.
- Study notes: the file is best read in layers: lock API traces, callback traces, RCOM traces, generic message traces, then plock/send-recv summaries.

## `sources/bpf-next/include/trace/events/dma.h`
- Purpose: comprehensive tracing for DMA mapping/unmapping, allocation/free, scatter-gather mapping, sync-for-CPU/device operations, and error paths.
- Important symbols/configuration: DMA direction enum values are exported with `TRACE_DEFINE_ENUM`; `decode_dma_data_direction()` and `decode_dma_attrs()` turn direction/attribute bitmasks into strings. Reusable event classes cover map/unmap/alloc/free/sync patterns.
- Dependencies: `linux/tracepoint.h`, `linux/dma-direction.h`, `linux/dma-mapping.h`, `trace/events/mmflags.h`.
- Integration role: gives a generic DMA observability layer across device drivers, centered on device name, DMA/physical addresses, sizes, directions, GFP flags, and DMA attrs.
- Risks: scatter-gather traces can be large; `dma_map_sg` explicitly truncates to `DMA_TRACE_MAX_ENTRIES` and marks the trace as `[TRUNCATED]`. `dma_map_sg_err` prints physical addresses under a `dma_addrs` label, which readers should notice.
- Study notes: this header is a strong example of tracepoints as cross-subsystem infrastructure, not tied to one driver family.

## `sources/bpf-next/include/trace/events/dma_buf.h`
- Purpose: tracepoints for DMA-BUF export/get/put/mmap, attachment/detachment, and fd creation/access.
- Important symbols/configuration: event classes `dma_buf`, `dma_buf_attach_dev`, and `dma_buf_fd` normalize around exporter name, buffer size, inode number, attachment pointer, device name, and fd. `dma_buf_fd` is conditionally emitted only for `fd >= 0`.
- Dependencies: `linux/dma-buf.h`, `linux/tracepoint.h`.
- Integration role: exposes DMA-BUF lifecycle and sharing edges between exporters and devices.
- Risks: identifiers are largely `exp_name` plus inode number; attachment identity is a raw pointer. The `dma_buf_fd` event name is the same as its event class base, which is legal but easy to misread.
- Study notes: the file cleanly separates core object lifecycle from attachment lifecycle and userspace-fd exposure.

## `sources/bpf-next/include/trace/events/dma_fence.h`
- Purpose: tracepoints for DMA fence lifecycle and waiting/signaling.
- Important symbols/configuration: single `dma_fence` event class logs driver name, timeline name, context, and sequence number; reused for emit/init/destroy/enable_signal/signaled/wait_start/wait_end.
- Dependencies: `linux/tracepoint.h`; depends on `struct dma_fence` ops callbacks `get_driver_name()` and `get_timeline_name()`.
- Integration role: provides synchronization telemetry across GPU/media/display subsystems that use DMA fences.
- Risks: the header comment is important: dereferencing fence ops is only safe at call sites that cannot race with signaling/destruction. Trace correctness depends on that discipline.
- Study notes: this is a compact but concurrency-sensitive trace header; the comment effectively defines its preconditions.

## `sources/bpf-next/include/trace/events/erofs.h`
- Purpose: EROFS tracepoints for lookup, inode fill, folio reads, readahead, and map-blocks entry/exit.
- Important symbols/configuration: helper macros `show_dev`, `show_file_type`, `show_map_flags`, and `show_mflags` make compressed EROFS-specific state readable; `erofs_map_blocks_exit` records both logical/physical offsets and mapping-result flags.
- Dependencies: `linux/tracepoint.h`, `linux/fs.h`; relies on EROFS helpers/macros like `EROFS_I`, `erofs_iloc`, `erofs_blknr`, `erofs_blkoff`, and `struct erofs_map_blocks`.
- Integration role: instruments core readonly filesystem lookup/read/mapping paths, especially block mapping translation.
- Risks: `show_file_type()` only distinguishes `0`/`1` as `"FILE"`/`"DIR"` based on `S_ISDIR`, so it is intentionally lossy. Formatting uses device major/minor and nid heavily, which are the main stable identities here.
- Study notes: `map_blocks` entry/exit are the most information-dense events and likely the primary ones for tracing data layout issues.

## `sources/bpf-next/include/trace/events/error_report.h`
- Purpose: tracepoint support for standardized end-of-error-report notifications from kernel debugging/error detectors.
- Important symbols/configuration: `enum error_detector` currently includes KFENCE, KASAN, and WARN; the enum list is exported and remapped via the `error_detector_list` macro. The only event here is `error_report_end`.
- Dependencies: `linux/tracepoint.h`.
- Integration role: offers a subsystem-neutral hook fired after an error report is printed, keyed by detector type and a pseudo-unique `id`.
- Risks: the `id` meaning is detector-specific by design, so cross-detector consumers cannot treat it as a uniform identifier. The “Always end the list with an `EMe`” comment signals macro-maintenance sensitivity.
- Study notes: this file is intentionally tiny and acts as shared infrastructure for multiple bug-reporting systems.

## `sources/bpf-next/include/trace/events/exceptions.h`
- Purpose: tracepoints for user and kernel page faults.
- Important symbols/configuration: event class `exceptions` records fault address, instruction pointer from `instruction_pointer(regs)`, and raw error code; instantiated as `page_fault_user` and `page_fault_kernel`.
- Dependencies: `linux/tracepoint.h`.
- Integration role: provides a minimal exception trace ABI focused on page-fault classification by context plus fault/IP correlation.
- Risks: `TP_printk` uses `%ps` for both address and IP, so symbolized output is best-effort and may be less useful for non-symbol addresses. The include guard name still references page faults (`_TRACE_PAGE_FAULT_H`) rather than `exceptions`.
- Study notes: very small header; the main semantic distinction is the event name, not differing payload shape.
