## `sources/bpf-next/include/trace/events/tcp.h`
- Purpose: declares the TCP tracepoint set, covering retransmits, resets, socket lifecycle, receive-buffer growth, SYNACK retransmit, sendmsg batching, probes, checksum failures, congestion state, hash/authentication failures, and TCP-AO diagnostics.
- Important symbols/config: heavy use of `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT`; address capture is centralized through `TP_STORE_ADDRS`, `TP_STORE_ADDR_PORTS`, and `TP_STORE_ADDR_PORTS_SKB`; `DEFINE_RST_REASON` exports `sk_rst_reason` values for user-space decoders; `CONFIG_TCP_AO` gates AO-specific events.
- Dependencies/integration: depends on core TCP/IPv4/IPv6 socket structs and `trace/events/net_probe_common.h`; emitted data is tuned for ftrace/perf/BPF consumers with both printable strings and filterable scalar fields.
- Risks/study notes: many events assume valid `sk`/`skb` layout and sometimes nullable inputs (`tcp_send_reset`); address-family handling is mixed IPv4/IPv6 and worth checking via the helper macros rather than per-event code; this file is a good map of which TCP internals the kernel considers operationally observable.

## `sources/bpf-next/include/trace/events/tegra_apb_dma.h`
- Purpose: exposes Tegra APB DMA tracepoints for transaction status, completion callbacks, and ISR entry.
- Important symbols/config: `tegra_dma_tx_status`, `tegra_dma_complete_cb`, `tegra_dma_isr`; channel name is stored with `__string(chan, dev_name(&dc->dev->device))`; residue uses `-1` as a sentinel when `state` is absent.
- Dependencies/integration: tied to `dmaengine` types and device-model naming; intended for debugging the Tegra DMA driver’s runtime behavior.
- Risks/study notes: the ISR print format includes a newline in `TP_printk`, which is atypical but harmless in generated format strings; callback `ptr` is opaque and only useful for correlation, not decoding.

## `sources/bpf-next/include/trace/events/thp.h`
- Purpose: tracepoints for transparent huge page / hugepage table manipulation and migration PMD install/removal.
- Important symbols/config: PPC64 Book3S-specific `hugepage_set*` and `hugepage_update*` classes are gated by `CONFIG_PPC_BOOK3S_64`; `migration_pmd` class underlies `set_migration_pmd` and `remove_migration_pmd`.
- Dependencies/integration: uses only simple scalar address/PTE/PMD/PUD values, so it is architecture-sensitive but trace-framework-light.
- Risks/study notes: architecture gating matters here; outside PPC64 the hugepage set/update events do not exist, so tooling must not assume a uniform event set.

## `sources/bpf-next/include/trace/events/timer.h`
- Purpose: defines the main kernel timer and hrtimer observability surface, plus itimer and tick-stop diagnostics.
- Important symbols/config: `timer_class`/`hrtimer_class` reduce duplication; helper printers `decode_timer_flags`, `decode_clockid`, `decode_hrtimer_mode`, and `show_tick_dep_name` make enum/flag ABI visible; `CONFIG_NO_HZ_COMMON` enables tick dependency events.
- Dependencies/integration: depends on `struct timer_list`, `struct hrtimer`, `itimerspec64`, PID helpers, and NO_HZ internals; these events are central for latency analysis and timer lifecycle tracing.
- Risks/study notes: comments explicitly warn not to dereference timer pointers in `timer_expire_exit`; several prints expose raw function pointers `%ps`, so symbolized traces depend on kallsyms/debug info.

## `sources/bpf-next/include/trace/events/timer_migration.h`
- Purpose: tracepoints for the timer migration hierarchy, showing group construction, CPU/group activation, idle transitions, and remote handling.
- Important symbols/config: events revolve around `struct tmigr_group`, `struct tmigr_cpu`, and `union tmigr_state`; event classes `tmigr_group_and_cpu`, `tmigr_cpugroup`, and `tmigr_idle` capture repeated layouts.
- Dependencies/integration: tightly coupled to timer migration internals, including level/NUMA topology, child masks, wakeup/nextevt state, and parent links.
- Risks/study notes: many fields dereference nested pointers (`child->parent`, `tmc->tmgroup`), so producers assume initialized topology; useful as a structural model of the timer-migration tree even without implementation files.

## `sources/bpf-next/include/trace/events/timestamp.h`
- Purpose: traces inode ctime mutation paths, nanosecond exchange behavior, and combined ctime/mtime fill operations.
- Important symbols/config: `ctime` event class underlies `inode_set_ctime_to_ts` and `ctime_xchg_skip`; `ctime_ns_xchg` decodes `I_CTIME_QUERIED` through `CTIME_QUERIED_FLAGS`.
- Dependencies/integration: depends on inode/superblock identity fields and `timespec64`; aimed at filesystem timestamp correctness/debugging.
- Risks/study notes: printed inode identity includes major/minor/inode/generation, which is stable for correlation; ctime flag packing in `ctime_ns_xchg` is subtle and worth reading as a storage/encoding hint.

## `sources/bpf-next/include/trace/events/tlb.h`
- Purpose: single tracepoint for TLB flush events with a normalized flush reason taxonomy.
- Important symbols/config: `TLB_FLUSH_REASON` macro list is used twice, first for `TRACE_DEFINE_ENUM`, then for printable symbol mapping; event payload is just `reason` plus `pages`.
- Dependencies/integration: low-level MM/arch code can emit one standardized event while user space gets symbolic reason names.
- Risks/study notes: the reason enum list forms part of the trace ABI; adding/reordering reasons affects tooling expectations.

## `sources/bpf-next/include/trace/events/tsm_mr.h`
- Purpose: traces Trusted Security Module measurement-register reads, refreshes, and writes.
- Important symbols/config: uses `__string` for measurement register name and hash algorithm label, and `__dynamic_array` for measurement bytes; `TSM_MR_F_NOHASH` switches printed label from algorithm name to literal `"data"`.
- Dependencies/integration: depends on `struct tsm_measurement_register` and `hash_algo_name[]`; designed for inspection of measured data flows rather than performance metrics.
- Risks/study notes: measurement bytes are copied in full into trace buffers, so event size scales with `mr_size`; that is useful diagnostically but can be expensive and sensitive.

## `sources/bpf-next/include/trace/events/udp.h`
- Purpose: defines a UDP tracepoint for `udp_fail_queue_rcv_skb` failures.
- Important symbols/config: captures return code, 4-tuple, and address family; address/port formatting is delegated to `net_probe_common.h` helpers.
- Dependencies/integration: depends on `udp_hdr(skb)` and socket family fields; optimized for error-path observability rather than general UDP tracing.
- Risks/study notes: it assumes `skb` carries a parseable UDP header; because only one event exists here, broader UDP tracing must be elsewhere.

## `sources/bpf-next/include/trace/events/v4l2.h`
- Purpose: tracepoints for V4L2 buffer queue/dequeue activity at both V4L2 API and vb2-v4l2 wrapper layers.
- Important symbols/config: exports many V4L2 enums to userspace via `TRACE_DEFINE_ENUM`; `show_type`, `show_field`, `show_flags`, and timecode helpers normalize rich buffer metadata; event classes `v4l2_event_class` and `vb2_v4l2_event_class` back multiple queueing events.
- Dependencies/integration: depends on `struct v4l2_buffer`, `struct vb2_buffer`, `struct vb2_queue`, and vb2-v4l2 conversion helpers; integrates video API state with tracefs/perf consumers.
- Risks/study notes: `minor` can be `-1` when `q->owner` is absent; only metadata is traced, not payloads, so these events are best for sequencing/state debugging.

## `sources/bpf-next/include/trace/events/vb2.h`
- Purpose: generic videobuf2 tracepoints for queueing/dequeueing/completion.
- Important symbols/config: `vb2_event_class` captures queue owner, queue depth, driver-owned count, buffer index/type, first-plane `bytesused`, and timestamp.
- Dependencies/integration: depends on `videobuf2-core`; complements `v4l2.h` by tracing lower-level buffer-core state.
- Risks/study notes: `bytesused` is taken only from `vb->planes[0]`, so multi-plane interpretation is partial.

## `sources/bpf-next/include/trace/events/vmalloc.h`
- Purpose: debug tracepoints around vmap allocation, lazy purge, and no-flush free paths.
- Important symbols/config: `alloc_vmap_area`, `purge_vmap_area_lazy`, and `free_vmap_area_noflush` expose address/range/count bookkeeping.
- Dependencies/integration: MM/vmalloc code can emit these to explain allocator behavior and lazy flushing thresholds.
- Risks/study notes: prints expose raw virtual addresses and lazy counters; useful for allocator pathology analysis, not for stable ABI beyond field names.

## `sources/bpf-next/include/trace/events/vmscan.h`
- Purpose: large reclaim/vmscan tracepoint set covering kswapd, direct reclaim, slab shrinkers, LRU isolation/shrinking, writeback under reclaim, throttling, and hopeless-kswapd state.
- Important symbols/config: helper flag printers `show_reclaim_flags` and `show_throttle_flags`; `TRACE_DEFINE_ENUM` exposes `KSWAPD_CLEAR_HOPELESS_*`; direct-reclaim begin/end event classes are reused across memcg variants under `CONFIG_MEMCG`.
- Dependencies/integration: depends on MM, memcg, shrinker, GFP flag printers, reclaim stats, and LRU naming macros; this is one of the main observability contracts for memory pressure behavior.
- Risks/study notes: several events print `__entry->ent.pid` and IRQ context flags, so understanding generated trace-entry layout matters; `classzone` naming is intentionally preserved for ABI compatibility even though the field is `highest_zoneidx`.

## `sources/bpf-next/include/trace/events/vsock_virtio_transport_common.h`
- Purpose: traces virtio-vsock packet allocation and receive paths.
- Important symbols/config: exports vsock `type` and `op` enums with `TRACE_DEFINE_ENUM`; `virtio_transport_alloc_pkt` additionally reports zerocopy status; `TRACE_INCLUDE_FILE` is explicitly overridden for nonstandard header naming.
- Dependencies/integration: designed for virtio-vsock transport implementations and user-space trace decoders that need symbolic packet metadata.
- Risks/study notes: unlike many network traces, payload data is not captured; only header/control-plane fields are visible.

## `sources/bpf-next/include/trace/events/watchdog.h`
- Purpose: traces watchdog device start/ping/stop and timeout changes.
- Important symbols/config: `watchdog_template` underlies the basic lifecycle events; payload is minimal: watchdog id plus error, with timeout for `watchdog_set_timeout`.
- Dependencies/integration: depends on `struct watchdog_device`; suited to driver-level watchdog operation auditing.
- Risks/study notes: traces only API result state, not hardware status; `err` is the main diagnostic field.

## `sources/bpf-next/include/trace/events/wbt.h`
- Purpose: writeback-throttling tracepoints for blk-wbt statistics, latency thresholds, scaling steps, and timer state.
- Important symbols/config: device name is copied from `bdi_dev_name`; `wbt_stat` interprets `stat[0]` as read and `stat[1]` as write; latency/window values are normalized to microseconds via `div_u64(..., 1000)`.
- Dependencies/integration: tied to block writeback throttling internals in `blk-wbt.h` and backing-dev naming.
- Risks/study notes: the `rtime`/`wtime` fields are declared but never assigned or printed in the visible code, suggesting either vestigial layout or omitted usage.

## `sources/bpf-next/include/trace/events/workqueue.h`
- Purpose: lifecycle tracing for workqueue queueing, activation, and execution.
- Important symbols/config: `workqueue_queue_work` records both requested CPU and actual pool CPU plus workqueue name; execute start/end expose `%ps` function symbols.
- Dependencies/integration: depends on `struct pool_workqueue` and `struct work_struct`; core to tracing deferred-work flow and CPU placement.
- Risks/study notes: only function pointers and queue metadata are captured, not duration directly; duration must be inferred from start/end pairs.

## `sources/bpf-next/include/trace/events/writeback.h`
- Purpose: comprehensive writeback tracepoint set covering dirtying, inode/folio transitions, cgroup writeback routing, writeback work items, throttling, and dirty-state accounting.
- Important symbols/config: `show_inode_state` and `WB_WORK_REASON` expose large flag/enum surfaces; many reusable event classes (`writeback_folio_template`, `writeback_dirty_inode_template`, `writeback_work_class`, `wbc_class`, etc.); helper functions `__trace_wb_assign_cgroup` and `__trace_wbc_assign_cgroup` are compiled only when tracepoints are created and vary with `CONFIG_CGROUP_WRITEBACK`.
- Dependencies/integration: depends on backing-dev, folio/inode/writeback-control structs, global dirty accounting, and cgroup internals; this header is a primary ABI for writeback analysis.
- Risks/study notes: cgroup-related fields collapse to `1` when cgroup writeback is disabled, so tooling must treat them as configuration-dependent; event count and scope are large enough that selective enabling matters.

## `sources/bpf-next/include/trace/events/xdp.h`
- Purpose: traces XDP exceptions, TX, redirects, cpumap/devmap activity, memory allocator connect/disconnect, and XDP link attach failures.
- Important symbols/config: macro-generated enum exports for XDP actions and XDP memory types; `xdp_redirect_template` handles both devmap-style redirects and plain ifindex redirects via the `BPF_MAP_TYPE_UNSPEC && map_id == INT_MAX` convention; `CONFIG_BPF_SYSCALL` gates cpumap/devmap events.
- Dependencies/integration: depends on netdevice, BPF prog/map metadata, XDP RXQ and allocator structs, and `xdp_priv.h`; these events bridge networking and BPF observability.
- Risks/study notes: redirect target interpretation is conditional and subtle; plain redirect wrappers (`_trace_xdp_redirect*`) are part of the contract other code will use.

## `sources/bpf-next/include/trace/events/xen.h`
- Purpose: extensive Xen tracepoint set for multicall batching, MMU operations, TLB flushes, page-table page lifecycle, and CPU descriptor-table updates.
- Important symbols/config: several event classes/macros reduce duplication (`xen_mc__batch`, `xen_mmu__set_pte`, `xen_mmu_ptep_modify_prot`, `xen_mmu_pgd`); `TRACE_DEFINE_SIZEOF` exports architecture-sized types like `ulong`, `pteval_t`, `pmdval_t`, `pudval_t`, `p4dval_t`; `CONFIG_X86_PAE` and `CONFIG_PGTABLE_LEVELS` gate parts of the MMU event set.
- Dependencies/integration: tightly bound to Xen/x86 page-table and hypercall internals via `<asm/xen/...>` headers; provides low-level ABI for Xen debugging tools.
- Risks/study notes: many events print raw hardware/MMU values, sometimes both native-decoded and raw forms; architecture/config variance is significant.

## `sources/bpf-next/include/trace/misc/fs.h`
- Purpose: helper macros for filesystem tracepoints to print common enums and flag sets consistently.
- Important symbols/config: provides symbolic printers for dirent types, open flags, `fmode`, `fcntl` commands/lock types, lookup flags, inode attribute-valid bits, and `statx` masks; `CONFIG_64BIT` changes the `fcntl` command table.
- Dependencies/integration: intended for inclusion by other trace headers, not standalone tracepoint definition.
- Risks/study notes: since these are macro helpers, ABI stability comes from the consuming tracepoints’ printed formats and the underlying constant values.

## `sources/bpf-next/include/trace/misc/nfs.h`
- Purpose: shared symbolic printers and enum exports for NFS/NFSv4 tracepoints.
- Important symbols/config: massive `TRACE_DEFINE_ENUM` coverage for NFSv3/v4 status codes, stability levels, pnfs iomodes, callback ops, and session-status flags; helper macros `show_nfs_status`, `show_nfs4_status`, etc. centralize decoding.
- Dependencies/integration: used by NFS/SunRPC trace events to keep user-space decoders in sync with protocol/status namespaces.
- Risks/study notes: this file is mostly trace ABI vocabulary; because it mixes Linux errno values with protocol-specific codes, consumers must use the right printer for the event family.

## `sources/bpf-next/include/trace/misc/rdma.h`
- Purpose: shared symbolic printers for RDMA verbs, CM, and completion-status tracepoints.
- Important symbols/config: macro lists export enums for `ib_event_type`, `ib_wc_status`, `ib_cm_event_type`, and `rdma_cm_event_type`; corresponding `rdma_show_*` helpers generate symbolic output tables.
- Dependencies/integration: intended as a shared include for RDMA trace event headers.
- Risks/study notes: these lists shadow upstream enum namespaces; any mismatch with verb-layer headers would directly affect trace decoding.

## `sources/bpf-next/include/trace/misc/sunrpc.h`
- Purpose: tiny shared header defining trace-format specifiers for SunRPC task/client identifiers.
- Important symbols/config: `SUNRPC_TRACE_PID_SPECIFIER`, `SUNRPC_TRACE_CLID_SPECIFIER`, and combined `SUNRPC_TRACE_TASK_SPECIFIER`.
- Dependencies/integration: helper-only include for SunRPC trace headers.
- Risks/study notes: no tracepoints here; value is in consistent formatting conventions.

## `sources/bpf-next/include/trace/perf.h`
- Purpose: adapts generated trace-event classes into perf-event probe callbacks when `CONFIG_PERF_EVENTS` is enabled.
- Important symbols/config: overrides `DECLARE_EVENT_CLASS`/`DECLARE_EVENT_SYSCALL_CLASS` to emit `do_perf_trace_*` and `perf_trace_*`; honors `__perf_count()` and `__perf_task()` side effects; allocates perf buffers with `perf_trace_buf_alloc()` and submits via `perf_trace_run_bpf_submit()`.
- Dependencies/integration: includes stage-6 callback helpers and then re-includes the trace header through `TRACE_INCLUDE`; bridges tracepoints to perf and BPF attachment paths.
- Risks/study notes: preemption handling differs for syscall vs non-syscall classes (`might_fault()` on syscall path); this file is meta-programming glue, so reading it alongside `trace_events.h` is key.

## `sources/bpf-next/include/trace/stages/init.h`
- Purpose: initializes per-trace-system metadata used by later generation stages.
- Important symbols/config: creates `TRACE_SYSTEM_STRING`; redefines `TRACE_DEFINE_ENUM` and `TRACE_DEFINE_SIZEOF` to emit `trace_eval_map` entries both in initdata and `_ftrace_eval_map`.
- Dependencies/integration: foundational stage included by `trace_events.h` and `trace_custom_events.h`; exports enum/sizeof mappings to user-space tooling.
- Risks/study notes: the generated symbol names incorporate `TRACE_SYSTEM`; collisions matter if systems are misdeclared.

## `sources/bpf-next/include/trace/stages/stage1_struct_define.h`
- Purpose: stage 1 macro expansion for generating raw event struct layouts.
- Important symbols/config: maps `__field`, `__array`, `__dynamic_array`, `__string`, `__sockaddr`, and relative variants to actual C struct members; `TP_STRUCT__entry(args...)` becomes a literal member list.
- Dependencies/integration: first pass over event headers in the trace generation pipeline.
- Risks/study notes: dynamic/relative arrays become `u32` locators here, not real buffers; understanding that is necessary to read later stages.

## `sources/bpf-next/include/trace/stages/stage2_data_offsets.h`
- Purpose: stage 2 creates per-event offset-calculation structs for dynamic fields.
- Important symbols/config: ordinary fixed fields vanish; dynamic fields expand to `u32 item; const void *item_ptr_`; `TRACE_DEFINE_ENUM` and `TRACE_DEFINE_SIZEOF` are no-ops at this stage.
- Dependencies/integration: used by offset calculator generation in `trace_events.h` and custom-event generation.
- Risks/study notes: only dynamic/relative fields survive this pass, which explains why later assignment code relies on `__data_offsets`.

## `sources/bpf-next/include/trace/stages/stage3_trace_output.h`
- Purpose: stage 3 defines printing-time accessors and symbolic/flag rendering helpers for trace output code generation.
- Important symbols/config: `__get_dynamic_array`, `__get_str`, relative-field getters, `__print_flags`, `__print_symbolic`, hex/array printers, and IRQ-context macros are all defined here; `TP_printk` appends a newline.
- Dependencies/integration: consumed by generated raw output functions and by stage 6 for some reused helpers.
- Risks/study notes: these macros target trace-seq builders (`p`, `iter`), not runtime event production; they define the textual ABI seen in `trace_pipe` and format files.

## `sources/bpf-next/include/trace/stages/stage4_event_fields.h`
- Purpose: stage 4 emits `trace_event_fields` descriptors for format metadata and filtering.
- Important symbols/config: field macros expand to initializer records with type/name/size/alignment/sign/filter-type; dynamic and relative arrays are exposed as `__data_loc` / `__rel_loc` pseudo-fields.
- Dependencies/integration: drives `/sys/kernel/tracing/events/.../format` content and filter parser behavior.
- Risks/study notes: `is_signed_type()` decisions become part of filter semantics, so type choices in trace headers matter beyond printing.

## `sources/bpf-next/include/trace/stages/stage5_get_offsets.h`
- Purpose: stage 5 computes per-event dynamic-data sizes and offsets.
- Important symbols/config: `__dynamic_array`/`__rel_dynamic_array` update `__data_size` and encode offset+length into 32-bit loc fields; `__string_src()` normalizes null strings to `EVENT_NULL_STR`; fixed fields are compile-time checked against accidental array syntax.
- Dependencies/integration: used in generated `trace_event_get_offsets_*` helpers before buffer reservation.
- Risks/study notes: length is stored in the upper 16 bits, so dynamic field sizes are bounded by that encoding; the fake `struct _test_no_array_*` trick is a deliberate API misuse detector.

## `sources/bpf-next/include/trace/stages/stage6_event_callback.h`
- Purpose: stage 6 defines runtime assignment helpers for populating reserved trace/perf buffers.
- Important symbols/config: loc fields are copied from `__data_offsets`; `__assign_str`, `__assign_bitmask`, `__assign_sockaddr`, and relative variants copy payload data into reserved space; `TP_fast_assign(args...)` becomes raw statements.
- Dependencies/integration: shared by normal trace-event callbacks, perf callbacks, and custom-event callbacks.
- Risks/study notes: this is the stage where null-string fallback and copy sizes actually matter; misuse here directly corrupts event payload layout.

## `sources/bpf-next/include/trace/stages/stage7_class_define.h`
- Purpose: final stage for producing human-readable print format strings for userspace.
- Important symbols/config: swaps `__entry` to `REC`, hardcodes IRQ flag masks, and turns `TP_printk` into a literal stringized print format.
- Dependencies/integration: feeds the `print_fmt` stored in trace event descriptors and exposed to tools.
- Risks/study notes: comments explicitly say this code is not executed in-kernel; it defines parser-facing metadata, not runtime behavior.

## `sources/bpf-next/include/trace/syscall.h`
- Purpose: common syscall-tracing metadata definitions and syscall tracepoint task-state propagation helper.
- Important symbols/config: `struct syscall_metadata` captures syscall name/number, arg descriptors, user-read semantics, and associated enter/exit events; `syscall_tracepoint_update()` mirrors `SYSCALL_TRACEPOINT` task work when syscall tracepoints are supported.
- Dependencies/integration: depends on tracepoint, unistd, trace-events, thread-info, and arch ptrace definitions; central to generated syscall enter/exit event plumbing.
- Risks/study notes: `user_arg_is_str`, `user_arg_size`, and `user_mask` indicate special userspace memory handling and are the key fields for ABI-sensitive syscall argument decoding.

## `sources/bpf-next/include/trace/trace_custom_events.h`
- Purpose: meta-generator for defining custom trace events that attach to existing tracepoints but live under the `custom` trace system.
- Important symbols/config: `TRACE_CUSTOM_EVENT`, `DECLARE_CUSTOM_EVENT_CLASS`, and `DEFINE_CUSTOM_EVENT` mirror the normal trace-event pipeline across stages 1-7; final events set `TRACE_EVENT_FL_CUSTOM` and later switch to `TRACE_EVENT_FL_TRACEPOINT` if a matching tracepoint name is found.
- Dependencies/integration: reuses the same stage headers as standard trace events, but substitutes custom raw structs, classes, and registration behavior.
- Risks/study notes: attachment is name-based in `trace_custom_event_*_update()`, so naming mismatches silently prevent binding.

## `sources/bpf-next/include/trace/trace_events.h`
- Purpose: the main trace-event code-generation pipeline for standard kernel tracepoints.
- Important symbols/config: stages 1-7 are stitched together here; `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, syscall variants, perf hooks, raw output generation, field metadata, offset calculators, runtime reservation/commit callbacks, and final `trace_event_call` objects are all produced from one header inclusion model.
- Dependencies/integration: this is the core DSL implementation behind all `include/trace/events/*.h` files.
- Risks/study notes: many comments document the generated shapes precisely; understanding this file is essential for interpreting every trace header in the manifest.

## `sources/bpf-next/include/uapi/Kbuild`
- Purpose: controls which `linux/` UAPI headers are not exported when architecture-specific `asm/` versions are absent.
- Important symbols/config: conditional `no-export-headers += linux/a.out.h`, `linux/kvm.h`, and `linux/kvm_para.h`, with `kvm_para.h` checking both source and generated arch include trees.
- Dependencies/integration: part of header installation/export logic for userspace kernel headers.
- Risks/study notes: these are packaging rules, not C ABI definitions; they affect what lands in exported header sets.

## `sources/bpf-next/include/uapi/asm-generic/Kbuild`
- Purpose: declares mandatory generic UAPI `asm/` headers for header export/installation.
- Important symbols/config: `mandatory-y += ...` list covers core ABI headers like `fcntl.h`, `ioctl.h`, `signal.h`, `socket.h`, `types.h`, and `unistd.h`.
- Dependencies/integration: used by the kernel header export system, especially for architectures reusing asm-generic UAPI.
- Risks/study notes: missing or misordered entries affect userspace header completeness, not runtime kernel behavior.

## `sources/bpf-next/include/uapi/asm-generic/auxvec.h`
- Purpose: placeholder generic auxvec UAPI header.
- Important symbols/config: intentionally empty except guard/comment, deferring common definitions to `linux/auxvec.h`.
- Dependencies/integration: satisfies architectures that do not need a custom `asm/auxvec.h`.
- Risks/study notes: absence of definitions is the design.

## `sources/bpf-next/include/uapi/asm-generic/bitsperlong.h`
- Purpose: exposes user-visible `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG`.
- Important symbols/config: prefers compiler macros `__CHAR_BIT__` and `__SIZEOF_LONG__`; otherwise defaults `__BITS_PER_LONG` to 32 and documents why 64-bit-capable architectures should override if necessary.
- Dependencies/integration: foundational ABI header included by many asm-generic type definitions.
- Risks/study notes: this header is sensitive for mixed 32/64-bit user ABI; the fallback path is intentionally conservative.

## `sources/bpf-next/include/uapi/asm-generic/bpf_perf_event.h`
- Purpose: exports the kernel `pt_regs` shape to BPF userspace-facing APIs.
- Important symbols/config: typedefs `bpf_user_pt_regs_t` to `struct pt_regs`.
- Dependencies/integration: included by BPF/perf interfaces that need a stable symbolic register-frame type name.
- Risks/study notes: ABI depends on the architecture’s `struct pt_regs` definition reachable through `linux/ptrace.h`.

## `sources/bpf-next/include/uapi/asm-generic/errno-base.h`
- Purpose: defines base POSIX/Linux errno values 1 through 34.
- Important symbols/config: foundational constants such as `EPERM`, `ENOENT`, `EINTR`, `EACCES`, `EINVAL`, `ENOSPC`, `ERANGE`.
- Dependencies/integration: included by generic `errno.h` and widely consumed across user/kernel ABI.
- Risks/study notes: numeric stability is critical; this is pure ABI surface.

## `sources/bpf-next/include/uapi/asm-generic/errno.h`
- Purpose: extends base errno definitions with the broader Linux error namespace.
- Important symbols/config: defines `ENOSYS` with a comment explaining why real syscalls should avoid returning it, aliases like `EWOULDBLOCK`, and many networking/filesystem/security errors up to `EHWPOISON`.
- Dependencies/integration: canonical generic errno ABI for architectures using asm-generic values.
- Risks/study notes: comments around `ENOSYS` are operationally important because they explain semantic expectations, not just numbers.

## `sources/bpf-next/include/uapi/asm-generic/fcntl.h`
- Purpose: generic UAPI definitions for open flags, `fcntl` commands, lock commands, and `struct flock` layouts.
- Important symbols/config: defines `O_*`, `F_*`, `LOCK_*`, `F_OWNER_*`, `struct f_owner_ex`, `struct flock`, `struct flock64`; `O_SYNC` is deliberately composed from `__O_SYNC|O_DSYNC`; `F_GETLK64` block is conditioned on `__BITS_PER_LONG == 32 || defined(__KERNEL__)`.
- Dependencies/integration: core userspace ABI header for file opening and locking semantics.
- Risks/study notes: many macros are guarded with `#ifndef` to allow arch overrides; the `O_TMPFILE` construction deliberately breaks on old kernels rather than silently misbehaving.

## `sources/bpf-next/include/uapi/asm-generic/hugetlb_encode.h`
- Purpose: standardizes hugepage-size encoding in flag bits `[26:31]` for hugetlb-aware syscalls.
- Important symbols/config: `HUGETLB_FLAG_ENCODE_SHIFT`, mask, and predefined encodings from 16KB through 16GB.
- Dependencies/integration: intended to be included by syscall-specific UAPI headers that expose hugepage size flags.
- Risks/study notes: values encode `log2(size)` left-shifted, so they are compact ABI constants rather than direct byte sizes.

## `sources/bpf-next/include/uapi/asm-generic/int-l64.h`
- Purpose: generic fixed-width integer typedefs for ABIs where `long` is 64-bit.
- Important symbols/config: defines `__s8/__u8` through `__s64/__u64` using `long` for 64-bit types.
- Dependencies/integration: included by low-level UAPI type headers on LP64-style architectures.
- Risks/study notes: exact base types matter for layout and printf compatibility in user-kernel shared structs.

## `sources/bpf-next/include/uapi/asm-generic/int-ll64.h`
- Purpose: generic fixed-width integer typedefs for ABIs where `long long` is 64-bit.
- Important symbols/config: uses GNU `__extension__` for `long long` typedefs when available.
- Dependencies/integration: counterpart to `int-l64.h` for ILP32/LL64-style ABIs.
- Risks/study notes: this choice directly affects shared-struct packing across architectures.

## `sources/bpf-next/include/uapi/asm-generic/ioctl.h`
- Purpose: generic ioctl command encoding/decoding ABI.
- Important symbols/config: defines `_IOC_*` bit widths/shifts/masks, `_IO/_IOR/_IOW/_IOWR`, size/type/dir decoders, and `IOC_*` convenience masks; `_IOC_TYPECHECK` uses `sizeof(t)` for userspace builds.
- Dependencies/integration: foundational for essentially all ioctl-number definitions.
- Risks/study notes: comment clarifies that `_IOC_WRITE` means userspace writes and kernel reads, which is easy to invert mentally.

## `sources/bpf-next/include/uapi/asm-generic/ioctls.h`
- Purpose: generic tty/serial ioctl number definitions and related packet-mode flags.
- Important symbols/config: large table of `TC*`, `TIOC*`, `FIO*`; some modern commands use `_IOR/_IOW/_IOWR`; `FIOQSIZE` is guarded for arch conflicts.
- Dependencies/integration: depends on `linux/ioctl.h`; consumed broadly by terminal, pty, and serial userspace.
- Risks/study notes: many values are historical fixed numbers rather than `_IOC()` encodings; comments explicitly call out compatibility constraints.

## `sources/bpf-next/include/uapi/asm-generic/ipcbuf.h`
- Purpose: generic `ipc64_perm` definition shared by SysV IPC ABIs.
- Important symbols/config: struct contains key/uid/gid/mode/seq plus padding and unused fields sized for cross-arch stability.
- Dependencies/integration: reused by message queue, semaphore, and shared-memory UAPI structs.
- Risks/study notes: padding is intentional ABI, not dead space; consumers must not repack it.

## `sources/bpf-next/include/uapi/asm-generic/kvm_para.h`
- Purpose: placeholder file to keep the KVM paravirt header path present.
- Important symbols/config: intentionally contains only a comment.
- Dependencies/integration: satisfies export/build machinery expecting the file.
- Risks/study notes: functional content is absent by design.

## `sources/bpf-next/include/uapi/asm-generic/mman-common.h`
- Purpose: generic memory-management protection/map/advice flag definitions common across architectures.
- Important symbols/config: `PROT_*`, common `MAP_*`, `MLOCK_ONFAULT`, `MS_*`, many `MADV_*`, and protection-key flags; comments reserve arch-specific bits and note compatibility semantics.
- Dependencies/integration: included by asm-generic `mman.h` and userspace programs using `mmap/mprotect/madvise/mlock`.
- Risks/study notes: some flags are legacy or advisory-only; hugepage encoding reservation is delegated to `hugetlb_encode.h`.

## `sources/bpf-next/include/uapi/asm-generic/mman.h`
- Purpose: extends `mman-common.h` with additional mapping/locking flags and shadow-stack setup flags.
- Important symbols/config: `MAP_GROWSDOWN`, `MAP_LOCKED`, `MAP_NORESERVE`, `MCL_*`, `SHADOW_STACK_SET_TOKEN`, `SHADOW_STACK_SET_MARKER`.
- Dependencies/integration: standard UAPI memory-mapping header for asm-generic users.
- Risks/study notes: comments preserve the hugetlb bit reservation contract.

## `sources/bpf-next/include/uapi/asm-generic/msgbuf.h`
- Purpose: generic SysV message-queue descriptor ABI.
- Important symbols/config: `struct msqid64_ds` uses `__BITS_PER_LONG` to choose 64-bit direct time fields vs split low/high fields; includes queue byte/count fields and creator/receiver PIDs.
- Dependencies/integration: relies on `ipc64_perm` and generic posix types.
- Risks/study notes: time-field splitting and endian comments are important for compat code and userspace reconstruction.

## `sources/bpf-next/include/uapi/asm-generic/param.h`
- Purpose: small generic system parameter ABI header.
- Important symbols/config: `__USER_HZ`, `HZ`, `EXEC_PAGESIZE`, `NOGROUP`, `MAXHOSTNAMELEN`.
- Dependencies/integration: used by low-level libc/kernel-header consumers.
- Risks/study notes: values are compatibility-oriented constants, not tunable runtime settings.

## `sources/bpf-next/include/uapi/asm-generic/poll.h`
- Purpose: generic poll/epoll-compatible event bit definitions plus `struct pollfd`.
- Important symbols/config: standard `POLL*` bits, optional guards for arch overrides, and internal-ish flags `POLLFREE`/`POLL_BUSY_LOOP` cast to `__poll_t`.
- Dependencies/integration: UAPI for `poll(2)` consumers and drivers returning poll masks.
- Risks/study notes: not all flags are standardized across Unix variants; the comments say so explicitly.

## `sources/bpf-next/include/uapi/asm-generic/posix_types.h`
- Purpose: base generic kernel/user shared scalar typedefs and foundational POSIX-ish kernel types.
- Important symbols/config: defines `__kernel_*` scalar families, with `__BITS_PER_LONG` determining `size_t/ssize_t/ptrdiff_t`; also defines `__kernel_off_t`, `__kernel_loff_t`, time types, fsid, and UID/GID widths.
- Dependencies/integration: one of the deepest dependency roots in the UAPI header stack.
- Risks/study notes: many later ABI structs rely on these exact typedefs; any architecture override must preserve layout expectations.

## `sources/bpf-next/include/uapi/asm-generic/resource.h`
- Purpose: generic resource-limit identifiers and `RLIM_INFINITY`.
- Important symbols/config: defines `RLIMIT_*` values through `RLIMIT_RTTIME` and `RLIM_NLIMITS`; several mid-range constants are overrideable for arch compatibility.
- Dependencies/integration: used by `getrlimit/setrlimit/prlimit` UAPI.
- Risks/study notes: numbering stability matters; comments note historical arch-order differences.

## `sources/bpf-next/include/uapi/asm-generic/sembuf.h`
- Purpose: generic SysV semaphore-set descriptor ABI.
- Important symbols/config: `struct semid64_ds` with `ipc64_perm`, time fields split by `__BITS_PER_LONG`, `sem_nsems`, and spare fields.
- Dependencies/integration: part of SysV IPC UAPI alongside `ipcbuf.h`.
- Risks/study notes: endian/time reconstruction comments matter for compat handling.

## `sources/bpf-next/include/uapi/asm-generic/setup.h`
- Purpose: generic boot/setup ABI constant for command-line size.
- Important symbols/config: `COMMAND_LINE_SIZE 512`.
- Dependencies/integration: consumed by code sharing boot-parameter interfaces.
- Risks/study notes: trivial header, but the constant is ABI-visible.

## `sources/bpf-next/include/uapi/asm-generic/shmbuf.h`
- Purpose: generic SysV shared-memory descriptor and info ABI.
- Important symbols/config: `struct shmid64_ds` and `struct shminfo64`; uses `__BITS_PER_LONG` to split or inline time fields; includes creator/last-op PIDs and attachment counts.
- Dependencies/integration: relies on `ipc64_perm`, `posix_types`, and generic size types.
- Risks/study notes: like other SysV IPC structs, padding and split fields are deliberate ABI.


