## `sources/bpf-next/drivers/android/binder/freeze.rs`
- Purpose: implements per-handle freeze notification state for Binder, including registration, clearing, completion, and batched delivery of `BR_FROZEN_BINDER` / `BR_CLEAR_FREEZE_NOTIFICATION_DONE`.
- Important symbols: `FreezeCookie` keys listeners; `FreezeListener` tracks node, last reported state, pending/clearing flags, and duplicate bookkeeping; `FreezeMessage` is the queued work item implementing `DeliverToRead`.
- Dependencies: tightly coupled to `Process::node_refs`, `Node::add_freeze_listener` / `remove_freeze_listener`, `Thread`, `BinderReturnWriter`, and `defs::*` Binder protocol structs/codes.
- Integration role: `Process::{request_freeze_notif, freeze_notif_done, clear_freeze_notif}` mutate the listener RB-tree; `prepare_freeze_messages` snapshots current node listeners into a send batch used by freeze/unfreeze ioctls in `process.rs`.
- Risks: listener state is subtle because duplicates are allowed only for the same node after clear; `is_pending`, `is_clearing`, `num_pending_duplicates`, and `num_cleared_duplicates` encode a multi-step userspace protocol that is easy to break with reordering.
- Study notes: `FreezeMessage::do_work` is the core state machine; note the deliberate drop of `node_refs` lock before writing replies or pushing work, and the distinction between `is_frozen()` vs `is_fully_frozen()` in process freeze state.

## `sources/bpf-next/drivers/android/binder/node.rs`
- Purpose: defines Binder nodes, node-owned refcount state, async transaction serialization, death notifications, and freeze-listener attachment points.
- Important symbols: `DeliveryState` decides whether node work is pushed directly or via wrapper; `CountState` tracks local counts vs whether userspace was informed; `NodeInner` holds refcounts, `oneway_todo`, `death_list`, `freeze_list`, and `refs`; `NODE_LAYOUT` exports field offsets to C.
- Important types: `Node` is the main owned Binder object; `NodeRef` models a foreign process or allocation holding refs to a node; `NodeDeath` is a queued death-notification work item with its own internal state machine.
- Dependencies: uses `Process`/`ProcessInner` locking, `Thread`, `Transaction`, `CritIncrWrapper`, list/rbtree kernel helpers, and Binder return codes.
- Integration role: `Process` creates/finds `Node`s, updates counts through `Node::{update_refcount_locked,incr_refcount_allow_zero2one}`, stores per-process `NodeRefInfo`, and relies on `Node::submit_oneway` / `pending_oneway_finished` for async ordering.
- Risks: zero-to-one strong/weak increments are correctness-sensitive; the wrapper path exists specifically to prevent delivery to the wrong thread. Unsafe list removal/insertion invariants around `refs` and death lists must hold. `do_work_locked` mixes refcount transitions, node removal, and user-visible notifications.
- Study notes: read `Node::do_work_locked` together with `DeliveryState`; then read `NodeRef::update` and `NodeDeath::{set_cleared,set_dead,do_work}` to understand how ref lifecycle and death-notification protocol interact.

## `sources/bpf-next/drivers/android/binder/node/wrapper.rs`
- Purpose: provides a dedicated queued work wrapper for strong zero-to-one refcount increments when direct node scheduling would race with already queued node work.
- Important symbols: `CritIncrWrapper` preallocates a `UniqueArc<MaybeUninit<...>>`; `NodeWrapper` holds `DArc<Node>` and implements `DeliverToRead`.
- Dependencies: depends on `Node::do_work_locked` and `NodeInner.delivery_state`; used from `Node::incr_refcount_allow_zero2one_with_wrapper` and `Process::get_node`.
- Integration role: preserves thread affinity for critical strong increments without mutating the `Node` list membership rules; wrapper and raw node pushes coexist but wrapper has precedence.
- Risks: correctness depends on `delivery_state` assertions staying aligned with `node.rs`; if state bits drift, wrapper/node double-delivery or lost acquire notifications are possible.
- Study notes: this file is small but central to the “critical increment” design described in `node.rs`; compare its `do_work` state clearing with `Node::do_work`.

## `sources/bpf-next/drivers/android/binder/page_range.rs`
- Purpose: manages a per-process Binder mmap-backed page array whose unused pages can be reclaimed by a kernel shrinker under memory pressure.
- Important symbols: `Shrinker` wraps kernel `shrinker` plus `list_lru`; `ShrinkablePageRange` owns `mm`, `mm_lock`, and page metadata; `PageInfo` stores `lru`, optional `Page`, and back-pointer to the range; C callbacks are `rust_shrink_count`, `rust_shrink_scan`, `rust_shrink_free_page`.
- Dependencies: uses kernel MM/VMA APIs, `MmWithUser`, Binder `Process` mapping logic, and raw FFI bindings for shrinker/list_lru/zap operations.
- Integration role: `Process::create_mapping`, `buffer_alloc`, and `buffer_raw_free` use this object to register the Binder VMA, mark page ranges in use, and later make them reclaimable.
- Risks: heavy unsafe/raw-pointer code, strict lock ordering (`mmap lock` -> spinlock -> lru lock), and lifetime coupling between VMA private data and `ShrinkablePageRange`. Shrinker callback intentionally unlocks the LRU lock mid-flow, so stale-pointer discipline is critical.
- Study notes: `use_range`/`use_page_slow` show the allocation/map path; `stop_using_range` and `rust_shrink_free_page` show the reclaim path. `check_vma` is the main guard against touching the wrong VMA.

## `sources/bpf-next/drivers/android/binder/process.rs`
- Purpose: defines the Binder per-open-file `Process` object, including thread registry, node ownership, foreign handle tables, work queues, buffer mapping/allocation, death/freeze ioctls, and deferred teardown.
- Important symbols: `ProcessInner` contains runtime state; `NodeRefInfo` binds a handle to a `NodeRef`, optional death notification, and optional freeze cookie; `ProcessNodeRefs` owns `by_handle`, `by_node`, `handle_is_present`, and `freeze_listeners`; `PROCESS_LAYOUT` exports offsets to C.
- Dependencies: central coordinator for `Context`, `Thread`, `Node`, `NodeDeath`, `ShrinkablePageRange`, `RangeAllocator`, `Allocation`, workqueue, CondVar freeze waiting, and the `freeze.rs` submodule.
- Integration role: file ops in `rust_binder_main.rs` mostly forward here. This file wires together Binder user ABI (`ioctl`, `mmap`, `poll`) with internal resource tracking and protocol state.
- Risks: multiple lock domains (`inner`, `node_refs`, remote owner locks) and deferred destruction paths make ordering important. `deferred_release` touches nearly every subsystem and must avoid double-removal. Freeze logic depends on `outstanding_txns`, `txns_pending_locked`, and follow-up notifications staying consistent.
- Study notes: good entry points are `push_work`, `get_current_thread`, `get_node`, `insert_or_update_handle`, buffer lifecycle methods, then `ioctl_freeze` and `deferred_release`. `lock_with_nodes` exists specifically to iterate nodes without monopolizing `ProcessInner`.

## `sources/bpf-next/drivers/android/binder/range_alloc/array.rs`
- Purpose: small-footprint allocator for Binder mmap buffer reservations when the number of active ranges is low.
- Important symbols: `ArrayRangeAllocator<T>` stores sorted allocated ranges only; `find_empty_range` finds insertion gaps; `reserve_new`, `reservation_abort`, `reservation_commit`, and `reserve_existing` implement the reservation lifecycle; `EmptyArrayAlloc` preallocates backing storage.
- Dependencies: uses shared `Range`, `DescriptorState`, and `FreedRange` from `range_alloc/mod.rs`.
- Integration role: initial allocator implementation inside `RangeAllocator`; `Process` indirectly uses it for transaction buffer reservation/free flows.
- Risks: linear scans are intentional but only safe performance-wise for small counts; page-range reclamation math in `reservation_abort` is easy to get wrong at partial-page boundaries.
- Study notes: `free_oneway_space` enforces async-space budgeting; spam detection is heuristic and keyed by `Pid`, not a separate map.

## `sources/bpf-next/drivers/android/binder/range_alloc/mod.rs`
- Purpose: top-level range allocator abstraction that switches between empty, array, and tree-backed implementations.
- Important symbols: `DescriptorState`, `Reservation`, `Allocation`, `FreedRange`, `Range<T>`, `RangeAllocator<T>`, `ReserveNewArgs`, `ReserveNew`, `ReserveNewSuccess`, `ReserveNewNeedAlloc`.
- Dependencies: delegates to `array.rs` and `tree.rs`; uses `Pid` and page size constants.
- Integration role: gives `process.rs` a single reservation API while hiding storage strategy changes and the preallocation protocol needed to avoid allocations while holding locks.
- Risks: state migration from `Impl::Array` to `Impl::Tree` must preserve all descriptors and free-space accounting; callers must respect the two-step `NeedAlloc -> make_alloc -> reserve_new` flow.
- Study notes: `TREE_THRESHOLD` is the pivot. This module is mostly control-plane glue; the interesting algorithms live in the array/tree backends.

## `sources/bpf-next/drivers/android/binder/range_alloc/tree.rs`
- Purpose: scalable allocator for Binder mmap buffers once active ranges exceed the small-array threshold.
- Important symbols: `TreeRangeAllocator<T>` maintains `tree` of all descriptors and `free_tree` indexed by `(size, offset)` for best-fit lookup; `Descriptor<T>` stores size/offset plus optional allocated state; `ReserveNewTreeAlloc` and `FromArrayAllocs` pre-reserve RB-tree nodes.
- Dependencies: shares `DescriptorState`, `FreedRange`, and `Range` with `mod.rs`; relies on kernel RB-tree reservations.
- Integration role: replaces the array allocator transparently when fragmentation/count grows, while preserving oneway-space accounting and allocation metadata.
- Risks: free-range coalescing in `reservation_abort` is subtle, especially page-boundary expansion for `FreedRange`; dual-tree consistency (`tree` vs `free_tree`) must never diverge.
- Study notes: read `from_array` for migration, `reserve_new` for best-fit allocation, and `reservation_abort` for merge logic. The extra stored `FreeNodeRes` enables state flips without allocating under lock.

## `sources/bpf-next/drivers/android/binder/rust_binder.h`
- Purpose: C-visible ABI bridge exposing Rust Binder object layouts and helper accessors for tracepoints or C-side helpers.
- Important symbols: opaque typedefs `rust_binder_transaction/process/node`; layout structs `rb_process_layout`, `rb_transaction_layout`, `rb_node_layout`, aggregated in `rust_binder_layout`; inline accessors like `rust_binder_transaction_debug_id`.
- Dependencies: depends on the Rust module exporting `RUST_BINDER_LAYOUT` and matching field offsets from Rust constants.
- Integration role: lets C trace/event code inspect selected Rust object fields without knowing Rust internals, using offset-based pointer arithmetic.
- Risks: extremely ABI-sensitive. Any Rust field reorder/layout change must update exported offsets or C accessors become memory-unsafe.
- Study notes: nullable handling exists only for `rust_binder_transaction_target_node`; other helpers assume valid non-null objects and correct arc offsets.

## `sources/bpf-next/drivers/android/binder/rust_binder_events.c`
- Purpose: defines Binder command/return string tables and instantiates tracepoints.
- Important symbols: `binder_command_strings`, `binder_return_strings`, `CREATE_TRACE_POINTS`, `CREATE_RUST_TRACE_POINTS`.
- Dependencies: included by `stats.rs` via extern arrays for name lookup, and by trace headers/macros in `rust_binder_events.h`.
- Integration role: one of the C anchors for trace/log observability; also extends command/return name availability into Rust stats printing.
- Risks: arrays must stay aligned with ioctl numeric `_IOC_NR` values and with Rust count constants in `stats.rs`; missing newer commands would silently print `unknown`.
- Study notes: return strings include freeze-related values like `BR_FROZEN_REPLY`, `BR_ONEWAY_SPAM_SUSPECT`, and `BR_TRANSACTION_PENDING_FROZEN`.

## `sources/bpf-next/drivers/android/binder/rust_binder_events.h`
- Purpose: declares tracepoint schema for Binder ioctl, wait, transaction, fd-transfer, command, and return events.
- Important symbols: `TRACE_EVENT(binder_ioctl)`, event class `binder_function_return_class`, `binder_wait_for_work`, `binder_transaction`, `binder_transaction_received`, `binder_transaction_fd_send/recv`, `binder_command`, `binder_return`.
- Dependencies: uses helpers from `rust_binder.h` to peel fields out of opaque Rust transaction/process/node pointers.
- Integration role: gives C trace infrastructure visibility into Rust Binder activity without requiring direct Rust trace definitions.
- Risks: same layout-coupling risk as `rust_binder.h`; `binder_transaction` assumes accessors return coherent objects and thread pointer may be null.
- Study notes: `_IOC_NR` indexing into the string tables is what ties trace printing to the command/return arrays used again in `stats.rs`.

## `sources/bpf-next/drivers/android/binder/rust_binder_internal.h`
- Purpose: internal C header for binderfs-facing types and Rust Binder exported entry points not meant for bindgen input.
- Important symbols: `RUST_BINDERFS_SUPER_MAGIC`, opaque `rust_binder_context`, `binder_device`, `binderfs_mount_opts`, `binderfs_info`, and exported Rust-side show/open/remove symbols.
- Dependencies: used primarily by `rust_binderfs.c`; separates binderfs-private C types from the public Rust/C bridge header.
- Integration role: defines the private data hung off binderfs inodes/superblocks and the C signatures to call into Rust context/process state dump functions.
- Risks: struct ownership comments matter: `binder_device` owns both a context ref and minor allocation; teardown code in `rust_binderfs.c` relies on these semantics.
- Study notes: the split between `rust_binder.h` and this header is deliberate: one is ABI/inspection glue, the other is binderfs integration glue.

## `sources/bpf-next/drivers/android/binder/rust_binder_main.rs`
- Purpose: Rust module entry point, module wiring, core `DeliverToRead` abstraction, binderfs file-operation shims, stats/state dump entry points, and exported layout constants.
- Important symbols: `module!`, `RUST_BINDER_LAYOUT`, `BinderReturnWriter`, `DeliverToRead`, `DTRWrap`, `DArc`/`DLArc`, `DeliverCode`, static `BINDER_SHRINKER`, exported `rust_binder_fops`, and binderfs hooks like `rust_binder_open/ioctl/mmap/poll/flush`.
- Dependencies: pulls together all Rust submodules plus C binderfs bindings and kernel file/mm interfaces.
- Integration role: this is the top-level glue between kernel module load, binderfs device operations, and the deeper `Process`/`Thread`/`Context` implementation.
- Risks: C entrypoints rely on correct `private_data` ownership and `Arc::into_foreign/from_foreign` pairing. `RUST_BINDER_LAYOUT` is a hard ABI contract with C. `DeliverToRead` is the central work-queue polymorphism point, so list-safety invariants matter broadly.
- Study notes: start with `BinderReturnWriter` and `DeliverToRead`, then inspect the file-op wrappers, then the seq_file dump helpers. `ptr_align` and `DeliverCode` are small but reused support pieces.

## `sources/bpf-next/drivers/android/binder/rust_binderfs.c`
- Purpose: binderfs implementation for the Rust Binder module, including filesystem registration, binder-control handling, per-device creation, feature files, and binder_logs views.
- Important symbols: `binderfs_binder_device_create`, `binder_ctl_ioctl`, `binderfs_evict_inode`, mount option parsing/reconfigure, `binderfs_fill_super`, `init_binder_features`, `init_binder_logs`, `init_rust_binderfs`.
- Dependencies: calls Rust exports `rust_binder_new_context`, `rust_binder_remove_context`, `rust_binder_fops`, and proc/stat/state show fops; depends on `rust_binder_internal.h`.
- Integration role: owns device-node lifecycle and filesystem surface presented to userspace; Rust Binder proper is mounted and reached through this C frontend.
- Risks: resource unwind paths are long and manual: minor IDs, `binder_device`, Rust context, inode, and dentry must stay balanced. Mount-option and namespace behavior (`max`, `stats=global`, reserved minors) directly affects device availability.
- Study notes: `binderfs_binder_device_create` is the key create path; `binderfs_fill_super` shows default device auto-creation from `rust_devices`; `init_binder_features` exposes supported feature toggles as read-only files.

## `sources/bpf-next/drivers/android/binder/stats.rs`
- Purpose: lightweight per-command/per-return statistics collection for binder_logs.
- Important symbols: `GLOBAL_STATS`, `BinderStats`, `BC_COUNT`, `BR_COUNT`, `inc_bc`, `inc_br`, `debug_print`, and the `strings` module that imports C string tables.
- Dependencies: uses Binder command/return constants from `defs::*` and C arrays from `rust_binder_events.c`.
- Integration role: `BinderReturnWriter::write_code` and command paths elsewhere increment counters; seq_file dump routines in `rust_binder_main.rs` print them.
- Risks: count-array sizes depend on the highest `_IOC_NR` constants; any new command/return introduced without updating bounds or string arrays can produce missing stats labels.
- Study notes: counters are relaxed atomics only, so this is intentionally approximate telemetry rather than synchronized accounting.
