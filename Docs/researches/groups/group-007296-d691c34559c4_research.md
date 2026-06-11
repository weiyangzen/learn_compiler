## `sources/lttng-modules/include/instrumentation/events/btrfs.h`
- Purpose: LTTng tracepoint definitions for Btrfs transaction, inode, extent, ordered extent, writeback, allocation, delayed-ref, chunk, reservation, cluster, and extent-state activity.
- Important symbols/configuration: `TRACE_SYSTEM btrfs`, `BTRFS_UUID_SIZE`, `lttng_fs_info_fsid`, many `LTTNG_LINUX_VERSION_CODE` and distro-range branches, plus event classes such as `btrfs__inode`, `btrfs__ordered_extent`, `btrfs_delayed_tree_ref`, `btrfs_delayed_data_ref`, `btrfs__chunk`, and `btrfs__reserve_extent`.
- Dependencies/integration: Pulls kernel Btrfs internals from `fs/btrfs/*`, `linux/writeback.h`, and LTTng version helpers; the header mirrors upstream Btrfs trace ABI changes by switching prototypes, field names, struct types, and refcount accessors across kernel versions.
- Risks/study notes: This file is compatibility-heavy and ABI-sensitive; the main study target is version drift in function signatures and struct layouts, including `btrfs_block_group` vs `btrfs_block_group_cache`, `page` vs `folio`, `atomic_read` vs `refcount_read`, and a visible copy/paste risk in some older `TP_ARGS(...)` branches for delayed data refs.

## `sources/lttng-modules/include/instrumentation/events/compaction.h`
- Purpose: Exposes compaction tracepoints for isolate and migrate phases in the MM compaction path.
- Important symbols/configuration: `compaction_isolate_template` is reused for migrate/freepage events; `mm_compaction_migratepages` has four incompatible signatures depending on kernel version and vendor backports.
- Dependencies/integration: Uses `struct compact_control` and `struct list_head` only where needed; the `LTTNG_TRACEPOINT_EVENT_CODE_MAP` branch computes failed migrations in probe-side code when old kernels do not pass explicit success counts.
- Risks/study notes: The main risk is semantic mismatch across kernels, because “migrated” and “failed” are reconstructed differently by branch; review this file together with kernel compaction tracepoint prototypes when debugging missing or miscounted fields.

## `sources/lttng-modules/include/instrumentation/events/dma_fence.h`
- Purpose: Defines a compact trace family for DMA fence lifecycle and wait/signal events.
- Important symbols/configuration: Single reusable class `dma_fence_class` emits `driver`, `timeline`, `context`, and `seqno`, with instances for `emit`, `init`, `destroy`, `enable_signal`, `signaled`, `wait_start`, and `wait_end`.
- Dependencies/integration: Relies on `struct dma_fence` and its `ops` callbacks for human-readable names, so probe correctness depends on fence ops being populated and callable at trace time.
- Risks/study notes: Minimal version handling means low maintenance surface, but the trace reads through function pointers (`get_driver_name`, `get_timeline_name`), so study potential lifetime/nullability assumptions in fence implementations.

## `sources/lttng-modules/include/instrumentation/events/ext4.h`
- Purpose: Large tracepoint surface for ext4 inode lifecycle, write paths, delayed allocation, mballoc, extent mapping/removal, journal starts, cache/extents, and fast-commit replay.
- Important symbols/configuration: Local helpers `EXT4_I(inode)` and `TP_MODE_T`; many event classes such as `ext4__write_begin`, `ext4__write_end`, `ext4__folio_op`/`ext4__page_op`, `ext4__mballoc`, `ext4__map_blocks_enter/exit`, `ext4__es_extent`, with many kernel-version branches for field and prototype changes.
- Dependencies/integration: Tied directly to ext4 private structs like `ext4_allocation_context`, `ext4_prealloc_space`, `ext4_map_blocks`, `ext4_extent`, and journaling-related fields; this header acts as a compatibility shim over evolving upstream ext4 tracepoint ABIs.
- Risks/study notes: High maintenance risk from struct churn and field removals such as folio/page transitions, reservation accounting changes, journal start argument changes, and partial-cluster representation changes; when studying behavior, group events by subsystem rather than reading top-to-bottom.

## `sources/lttng-modules/include/instrumentation/events/gpio.h`
- Purpose: Very small trace set for GPIO direction and value operations.
- Important symbols/configuration: Two standalone events, `gpio_direction` and `gpio_value`, each logging pin number plus simple mode/result fields.
- Dependencies/integration: No version gating or deep kernel dependencies beyond the generic LTTng tracepoint macros.
- Risks/study notes: Low complexity; useful mainly as a baseline example of simple event definition structure.

## `sources/lttng-modules/include/instrumentation/events/i2c.h`
- Purpose: Captures I2C transfer request/reply/result activity, including optional payload bytes.
- Important symbols/configuration: `i2c_write` and `i2c_reply` use `LTTNG_TRACEPOINT_EVENT_CODE` with a local `extract_sensitive_payload` flag and `ctf_sequence_hex` payload emission; `i2c_read` and `i2c_result` are metadata-only.
- Dependencies/integration: Depends on `struct i2c_adapter` and `struct i2c_msg`; integrates with a global runtime knob `extract_sensitive_payload`, read via `LTTNG_READ_ONCE`.
- Risks/study notes: The major concern is data exposure and trace size inflation when payload capture is enabled; study the runtime control path for `extract_sensitive_payload` if traces unexpectedly contain or omit buffers.

## `sources/lttng-modules/include/instrumentation/events/irq.h`
- Purpose: Defines hardirq and softirq entry/exit/raise tracepoints.
- Important symbols/configuration: `irq_handler_entry/exit` plus enum `irq_softirq_names` and reusable class `irq_softirq` mapped to `softirq_entry`, `softirq_exit`, and `softirq_raise`.
- Dependencies/integration: Uses `struct irqaction` names and kernel softirq constants; includes a `static_assert` under `LTTNG_TRACEPOINT_ENUM_GENERATE` to keep enum coverage aligned with `NR_SOFTIRQS`.
- Risks/study notes: Good file for understanding LTTng enum support; compatibility risk is limited to softirq constant changes such as `IRQ_POLL_SOFTIRQ` vs `BLOCK_IOPOLL_SOFTIRQ`.

## `sources/lttng-modules/include/instrumentation/events/jbd.h`
- Purpose: Traces classic JBD journal checkpointing, commit stages, transaction dropping, tail cleanup, and superblock writes.
- Important symbols/configuration: Event class `jbd_commit` fans out to start/locking/flushing/logging stages; `journal_write_superblock` is exposed as `jbd_journal_write_superblock`.
- Dependencies/integration: Built on `linux/jbd.h` types `journal_t`, `transaction_t`, and `tid_t`; directly reads journal device and transaction IDs from JBD internals.
- Risks/study notes: Simpler than `jbd2.h` because it lacks the newer type/version matrix; mainly relevant for older journal users and for comparing pre-jbd2 ABI shape.

## `sources/lttng-modules/include/instrumentation/events/jbd2.h`
- Purpose: JBD2 trace coverage for checkpointing, commit stages, inode data submission, transaction stats, log-tail updates, and superblock writes.
- Important symbols/configuration: `jbd2_commit` class, `jbd2_run_stats`, `jbd2_checkpoint_stats`, and version-gated `jbd2_write_superblock`; newer kernels switch transaction fields to `tid_t`, and may encode `write_flags` as `blk_opf_t` with optional enum `req_op`.
- Dependencies/integration: Depends on `linux/jbd2.h` and journal statistic structs; extensively gates on upstream plus backported kernel ranges.
- Risks/study notes: Compatibility complexity centers on transaction ID typing and block-op encoding; study the conditional `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM` path if consumer metadata expects symbolic request ops.

## `sources/lttng-modules/include/instrumentation/events/kmem.h`
- Purpose: Instruments slab/kmalloc allocations, frees, page alloc/free events, PCP drain, and external fragmentation events.
- Important symbols/configuration: Split across `kmem_alloc`, `kmem_alloc_node`, `kmem_free`, and `kmem_mm_page*` classes; newer kernels add `node`, slab cache metadata, and an `accounted` boolean based on `CONFIG_MEMCG_KMEM`, `__GFP_ACCOUNT`, and `SLAB_ACCOUNT`.
- Dependencies/integration: Uses MM and slab internals including `struct kmem_cache`, `struct page`, `page_to_pfn`, and optionally `../../mm/slab.h` for newer kernels.
- Risks/study notes: Semantics shift notably across versions, especially for `kfree`, `kmem_cache_free`, and memcg accounting; this is a good file to study how LTTng preserves event names while adapting field payloads.

## `sources/lttng-modules/include/instrumentation/events/kvm.h`
- Purpose: Provides KVM tracepoints for userspace exits, IRQ routing, MMIO, FPU state changes, page aging, and async page fault flow.
- Important symbols/configuration: `kvm_mmio` has a major ABI split between raw `u64 val` and variable-length `void *val`; several events are conditional on `__KVM_HAVE_IOAPIC` or `CONFIG_KVM_ASYNC_PF`.
- Dependencies/integration: Pulls directly from KVM structs like `kvm_memory_slot` and kernel networking/arch-style integer types; event naming matches upstream KVM tracepoints via `TRACE_SYSTEM kvm`.
- Risks/study notes: MMIO event format changes are the main consumer-facing hazard; readers must know whether a trace contains inline bytes or a scalar value based on kernel branch.

## `sources/lttng-modules/include/instrumentation/events/lock.h`
- Purpose: Lockdep-backed tracing for lock acquisition, release, contention, and acquisition completion.
- Important symbols/configuration: Entire file is gated by `CONFIG_LOCKDEP`; `lock_acquire` emits a packed `flags` field derived from `trylock` and `read`, while `lock_contended` and `lock_acquired` need `CONFIG_LOCK_STAT`.
- Dependencies/integration: Depends on `linux/lockdep.h` and `struct lockdep_map`; records lock names and lockdep object addresses rather than raw lock implementation details.
- Risks/study notes: If lockdep is disabled, these events disappear entirely; study this file alongside kernel config, not just source presence.

## `sources/lttng-modules/include/instrumentation/events/lttng-statedump.h`
- Purpose: Declares the structured state-dump events LTTng uses to snapshot processes, namespaces, files, VM maps, network interfaces, block devices, interrupts, and x86 CPU topology.
- Important symbols/configuration: Event families are prefixed `lttng_statedump_*`; namespace events are selectively present by kernel version/header availability, and CPU topology fields switch from legacy `phys_proc_id/cpu_core_id` to `topo.pkg_id/core_id` on newer x86 kernels.
- Dependencies/integration: Pulls in broad kernel namespace and task headers plus optional `fs/mount.h`; these events are session-oriented and all take `struct lttng_kernel_session *session`.
- Risks/study notes: This file is integration-heavy rather than algorithmic; risks are mostly compile-time header/layout drift and runtime sensitivity around dereferencing task/namespace state under RCU.

## `sources/lttng-modules/include/instrumentation/events/lttng-test.h`
- Purpose: Test-only tracepoints used to exercise LTTng filtering, enum metadata, sequences/arrays/bitfields, and recursion handling.
- Important symbols/configuration: Defines `trace_test_event`, inline helper `__trace_count`, enums `lttng_test_filter_event_enum` and `lttng_test_filter_event_multi_range_enum`, plus events `lttng_test_filter_event` and `lttng_test_recursive_event`.
- Dependencies/integration: Mostly self-contained; the recursive test intentionally calls `trace_test_event()` from a field expression through `__trace_count`.
- Risks/study notes: Valuable for studying metadata generation edge cases; the recursive event is intentionally unusual and should not be read as normal production tracing style.

## `sources/lttng-modules/include/instrumentation/events/lttng.h`
- Purpose: Defines the core `lttng_logger` event for user-space text pushed into the kernel tracer.
- Important symbols/configuration: Single event with `ctf_user_sequence_text(char, msg, text, size_t, len)`, meaning the payload is copied from a user pointer.
- Dependencies/integration: Minimal dependency surface; integrates the logger facility into the generic LTTng trace stream.
- Risks/study notes: Main concern is user-memory access semantics and payload size, not version compatibility.

## `sources/lttng-modules/include/instrumentation/events/mm_vmscan.h`
- Purpose: MM reclaim/vmscan tracepoints for kswapd wake/sleep, direct reclaim, slab shrinkers, LRU isolation, writeback, and inactive-LRU shrink behavior.
- Important symbols/configuration: Local reclaim flag macros and helpers (`trace_reclaim_flags`, `trace_shrink_flags`) abstract kernel MM API differences; many event classes are version-split around `reclaim_stat`, `classzone_idx`, `isolate_mode_t`, and writepage inputs.
- Dependencies/integration: Requires core MM headers, memcg, and `mm_inline.h` on newer kernels; mirrors changing reclaim APIs and statistics layout across kernel generations.
- Risks/study notes: Semantics are easy to misread because older branches reconstruct flags while newer ones infer them from page/file state; study by kernel epoch, especially around 4.5, 5.2, and 6.7 transitions.

## `sources/lttng-modules/include/instrumentation/events/module.h`
- Purpose: Tracks kernel module load/free, refcount get/put, and module autoload requests.
- Important symbols/configuration: Special `TRACE_SYSTEM` handling only under `CREATE_TRACE_POINTS` avoids `linux/module.h` redefining the system during `define_trace.h` processing; includes enum `taint` for module taint flags.
- Dependencies/integration: Only active under `CONFIG_MODULES`, with refcount events further gated by `CONFIG_MODULE_UNLOAD`; reads `mod->taints`, `mod->name`, and `atomic_read(&mod->refcnt)`.
- Risks/study notes: The `TRACE_SYSTEM` guard is the notable implementation trick here; this file is a good example of working around recursive include/trace generation interactions.

## `sources/lttng-modules/include/instrumentation/events/napi.h`
- Purpose: Captures NAPI poll activity.
- Important symbols/configuration: Single `napi_poll` event, with pre-4.8 kernels logging only the `napi` pointer and device name, and newer kernels also logging `work` and `budget`.
- Dependencies/integration: Uses `struct napi_struct` and `struct net_device`; includes a fallback device string `"(no_device)"`.
- Risks/study notes: Simple file, but payload richness depends on kernel version, so comparisons across traces need that context.

## `sources/lttng-modules/include/instrumentation/events/net.h`
- Purpose: Rich network tracepoints for TX/RX plus embedded protocol header metadata for skb-based device events.
- Important symbols/configuration: Inline helpers detect network/transport header presence and classify IPv4/IPv6/TCP/UDP/ICMP; under `LTTNG_CREATE_FIELD_METADATA` the file defines static metadata trees for nested variant fields, then `net_dev_template` emits a typed variant `network_header`.
- Dependencies/integration: Deeply tied to `sk_buff`, protocol headers, endianness helpers, and LTTng custom field machinery; event instances cover `net_dev_queue`, `netif_receive_skb`, `netif_rx`, GRO entry/exit, and skb list receive points.
- Risks/study notes: This is one of the most metadata-complex headers in the set; study the split between compile-time field metadata and runtime copy code, and watch kernel-version additions such as receive-exit events after 5.0.

## `sources/lttng-modules/include/instrumentation/events/power.h`
- Purpose: CPU idle/frequency, suspend, wakeup-source, deprecated power, clock, and power-domain tracepoints.
- Important symbols/configuration: Reusable classes `power_cpu`, `power_wakeup_source`, `power_clock`, and `power_domain`; compatibility scaffolding keeps deprecated `trace_power_*` APIs available even when `CONFIG_EVENT_POWER_TRACING_DEPRECATED` is off.
- Dependencies/integration: Hooks into generic power-management trace naming; uses small fixed payloads and some multi-include guards to avoid duplicate enum/constant declarations.
- Risks/study notes: The deprecated compatibility layer is the main subtlety; distinguish modern `power_cpu_*`/`power_clock_*` events from legacy `power_start/power_end/power_frequency`.

## `sources/lttng-modules/include/instrumentation/events/preemptirq.h`
- Purpose: Conditional tracing of IRQ/preemption enable-disable toggles.
- Important symbols/configuration: Entire file only exists under `CONFIG_PREEMPTIRQ_EVENTS`; class `preemptirq_template` maps to `preemptirq_irq_*` and/or `preemptirq_preempt_*` depending on kernel config/version-derived `LTTNG_TRACE_IRQ` and `LTTNG_TRACE_PREEMPT`.
- Dependencies/integration: Uses kernel tracing config semantics rather than subsystem data structures; payload is just caller and parent IPs.
- Risks/study notes: Source presence does not guarantee event availability. The important study point is config gating logic, especially the 4.19-era shift to `CONFIG_TRACE_IRQFLAGS` and `CONFIG_TRACE_PREEMPT_TOGGLE`.

## `sources/lttng-modules/include/instrumentation/events/printk.h`
- Purpose: Maps console output into an LTTng event stream.
- Important symbols/configuration: Single event map `console -> printk_console` with a text sequence field.
- Dependencies/integration: Minimal, version include is present but unused in visible code.
- Risks/study notes: Straightforward; mostly useful for understanding how LTTng renames upstream tracepoints with `LTTNG_TRACEPOINT_EVENT_MAP`.

## `sources/lttng-modules/include/instrumentation/events/random.h`
- Purpose: Instruments entropy injection, mixing, credit/debit accounting, extraction, reads, and pseudo-random generation.
- Important symbols/configuration: Heavy version branching around 5.17 and 5.9 changes; many events switch between older `pool_name`-annotated signatures and newer pool-agnostic ones, with reusable classes for mix/extract/get-random operations.
- Dependencies/integration: Tied to kernel random subsystem tracepoint ABI; includes `linux/writeback.h` only for common type definitions.
- Risks/study notes: The biggest study point is semantic evolution of the random subsystem itself, especially the disappearance of named pools in newer branches; field sets are not directly comparable across versions.

## `sources/lttng-modules/include/instrumentation/events/rcu.h`
- Purpose: Comprehensive RCU tracing for utilization markers, grace periods, preempted readers, dyntick state, callback lifecycle, batching, torture tests, and barriers.
- Important symbols/configuration: Large config matrix under `CONFIG_RCU_TRACE`; many events branch on whether kernels use `gp_seq` vs `gpnum`, whether dyntick state is passed as `int`, `atomic_t`, or omitted, and whether callback queue accounting includes `qlen_lazy`.
- Dependencies/integration: Depends on many RCU internals and kernel config flavors (`TREE_RCU`, `PREEMPT_RCU`, `TREE_PREEMPT_RCU`); when tracing is disabled, the header provides no-op `trace_rcu_*` macros to preserve call sites.
- Risks/study notes: This file is both ABI- and config-sensitive. The no-op fallback macros are part of the interface contract, so trace availability must be reasoned from config as much as from code.

## `sources/lttng-modules/include/instrumentation/events/regmap.h`
- Purpose: Traces regmap register reads/writes, block I/O, cache sync, and cache mode toggles.
- Important symbols/configuration: Event classes `regmap_reg`, `regmap_block`, and `regmap_bool`; `regcache_sync` is mapped as `regmap_regcache_sync`.
- Dependencies/integration: Depends on `regmap_name(map)` and core regmap types; payloads are intentionally small and human-readable.
- Risks/study notes: Low complexity and low version churn make this a good example of standard event-class reuse across related operations.
