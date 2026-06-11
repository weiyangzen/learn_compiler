## `sources/bpf-next/include/linux/qed/qede_rdma.h`
Bridge header between the QEDE Ethernet driver and a separate `qedr` RDMA driver. Key ABI is `enum qede_rdma_event`, async carrier `struct qede_rdma_event_work`, callback vtable `struct qedr_driver`, and the `qede_rdma_register_driver()`/`unregister_driver()` hooks; integration is config-gated by `CONFIG_QED_RDMA`, with no-op stubs when disabled, so callback ordering/lifetime and config-dependent silent behavior are the main risks.

## `sources/bpf-next/include/linux/qed/rdma_common.h`
Shared RDMA firmware-facing constants and tiny wire structs for SRQ identity/producer state. The important symbols are resource maxima, page/WQE sizing, `RDMA_TASK_TYPE`, and little-endian ABI structs `rdma_srq_id` and `rdma_srq_producers`; risks are strict ABI/endianness dependence and reliance on external macros like `MAX_NUM_VPORTS*` and `PROTOCOLID_ROCE`.

## `sources/bpf-next/include/linux/qed/roce_common.h`
RoCE-specific firmware constants plus the asynchronous event enumeration used to classify QP/CQ/SRQ notifications and errors. The main study point is that `enum roce_async_events_type` ordering is effectively protocol ABI, so inserting/reordering values would be compatibility-sensitive.

## `sources/bpf-next/include/linux/qed/storage_common.h`
Large firmware ABI header for storage offload: SCSI/iSCSI/FCoE queue geometry, opcodes, descriptors, and init-ramrod payloads. Important pieces are BDQ IDs/counts, opaque unions, `scsi_bd`/`scsi_sge`/`scsi_init_func_*` layouts, and `q_validity` bit masks; integration role is driver<->FW shared memory/command formatting, and risks are exact layout/endianness, dependency on unseen `regpair` and queue-count macros, and manually maintained bitfield packing.

## `sources/bpf-next/include/linux/qed/tcp_common.h`
TCP offload engine ABI definitions: connect mode/IP version enums, initial parameters, two offload parameter layouts, update payloads, and upload/state export payloads. It is dense with manual flag masks and serialized TCP state fields, so study should focus on `tcp_offload_params`, `tcp_offload_params_opt2`, and `tcp_update_params`; main risks are version drift between variants, endian/layout sensitivity, and incorrect flag handling in caller code.

## `sources/bpf-next/include/linux/qnx6_fs.h`
On-disk layout contract for the QNX6 filesystem, including inode, directory entry, long filename, root node, and superblock formats. Important symbols are the fixed sizes, filename limits, `QNX6_MOUNT_MMI_FS`, and the alternate `qnx6_mmi_super_block`; risks are exact on-disk ABI requirements, use of `__fs*` typed fields, and fixed-width name/layout assumptions.

## `sources/bpf-next/include/linux/quota.h`
Core VFS quota type/state definitions and the main contracts between filesystems, quota formats, and userspace control paths. Important symbols are `enum quota_type`, `struct kqid` plus its constructors/mapping helpers, in-memory quota structs (`mem_dqblk`, `mem_dqinfo`, `dquot`), operation tables (`quota_format_ops`, `dquot_operations`, `quotactl_ops`), and `qc_*` userspace transfer structs; risks center on strict locking/flag conventions, typed-bit arithmetic across `MAXQUOTAS`, and `BUG()` on invalid quota types.

## `sources/bpf-next/include/linux/quotaops.h`
Operational wrapper layer that filesystems call for quota initialization, charging, releasing, and status checks. The important study points are the `CONFIG_QUOTA` split between full extern API and no-op/accounting-only stubs, the `dquot_alloc/free/reserve/claim/reclaim_*` helpers, and superblock status predicates like `sb_has_quota_active()`; risk is semantic drift between quota-enabled and quota-disabled builds, especially because some stubs still mutate inode byte counters.

## `sources/bpf-next/include/linux/radix-tree.h`
Legacy radix-tree API shim over `xarray`, kept for unconverted subsystems. Key pieces are the type aliases, internal-entry encoding, iterator API/macros, preload support, and the long synchronization contract documenting which lookups are RCU-safe; the major risk is misuse of lockless lookup semantics, especially forgetting `rcu_read_lock()` or not handling internal/retry entries.

## `sources/bpf-next/include/linux/raid/detect.h`
Tiny MD RAID autodetection interface used during setup/boot probing. `md_autodetect_dev()` is always declared, while `md_run_setup()` becomes a no-op without `CONFIG_BLK_DEV_MD`; the main integration note is that callers must tolerate the config-off stub.

## `sources/bpf-next/include/linux/raid/pq.h`
RAID6 parity/recovery algorithm registry plus kernel/user-space test harness compatibility shims. Important symbols are `struct raid6_calls`, `struct raid6_recov_calls`, the exported algorithm tables, Galois-field tables, recovery function pointers, and `raid6_select_algo()`; risks are architecture/feature-dependent algorithm selection, non-const global dispatch, and divergence between kernel and user-space test scaffolding.

## `sources/bpf-next/include/linux/raid/xor.h`
Minimal XOR parity generation interface. Its role is straightforward low-level parity computation via `xor_gen()`, with most behavior/performance hidden in implementation files not shown here.

## `sources/bpf-next/include/linux/raid_class.h`
Generic RAID visualization/class-device layer built on transport classes. Important symbols are `raid_template`, `raid_function_template`, state/level enums, `raid_data`, and the `DEFINE_RAID_ATTRIBUTE` accessor macros; risks are `BUG_ON()` if class-device lookup fails and the fact that enums act as a common cross-driver presentation contract.

## `sources/bpf-next/include/linux/ramfs.h`
Internal ramfs declarations for inode creation, mount-context setup, teardown, parameter parsing, and file/vm ops exposure. The main configuration split is `ramfs_nommu_expand_for_mapping()`, which is a stub under `CONFIG_MMU` and an extern on NOMMU; study should focus on its role as an internal filesystem plumbing header rather than a public ABI.

## `sources/bpf-next/include/linux/random.h`
Primary kernel RNG consumer/provider API, covering entropy injection, random byte/integer extraction, init/wait hooks, and optional VM fork notifications. The most important inline logic is the uniformly distributed `get_random_u32_below()/above()/inclusive()` helpers using reciprocal multiplication and rejection sampling; risks are misuse before RNG initialization and invalid constant arguments caught by `BUILD_BUG_ON_MSG`.

## `sources/bpf-next/include/linux/randomize_kstack.h`
Hardening helper for random kernel stack offset at syscall entry. Important symbols are the `CONFIG_RANDOMIZE_KSTACK_OFFSET` gate, static key `randomize_kstack_offset`, `KSTACK_OFFSET_MAX()` entropy cap/mask, per-CPU RNG state, and `add_random_kstack_offset()` macro; risks are context misuse, stack consumption via `alloca`, and silent compile-to-nothing when the feature is disabled.

## `sources/bpf-next/include/linux/range.h`
Small generic inclusive-range utility header. `struct range`, `range_len()`, `range_contains()`, `range_overlaps()`, and the range add/merge/subtract/sort APIs are the main pieces; the main study note is that ranges are inclusive on both ends, so off-by-one errors are easy if callers assume half-open intervals.

## `sources/bpf-next/include/linux/ras.h`
RAS hook surface for logging platform errors, debugfs exposure, AMD ATL decoding/row retirement, and ARM MPIDR-to-logical-CPU mapping. Nearly every feature is config-gated with stubs, so the integration role is “optional fault-reporting extension point,” and the main risk is assuming behavior exists when the corresponding `CONFIG_*` is off.

## `sources/bpf-next/include/linux/raspberrypi/vchiq.h`
Public kernel-facing VCHIQ API for opening services, handling messages, and doing bulk transfers to VideoCore. Important symbols are the FOURCC macro, reason/bulk/option enums, `vchiq_header`, service callback signature, service parameter structs, and the lifecycle/message/bulk function set; risks are callback ABI complexity, service-handle lifetime management, and version compatibility being enforced elsewhere.

## `sources/bpf-next/include/linux/raspberrypi/vchiq_arm.h`
ARM-side runtime bookkeeping for VCHIQ instances, user services, bulk waiters, and top-level driver management. Key structs are `vchiq_drv_mgmt`, `user_service`, and `vchiq_instance`, with optional chrdev registration behind `CONFIG_VCHIQ_CDEV`; the main risks are synchronization complexity across multiple completion queues/semaphores and tight coupling to `vchiq_core.h`.

## `sources/bpf-next/include/linux/raspberrypi/vchiq_bus.h`
VCHIQ bus/device-model wrapper for child drivers binding onto VCHIQ services. The essential symbols are `vchiq_device`, `vchiq_driver`, the `to_*` helpers, registration APIs, and `module_vchiq_driver()`; integration is standard Linux bus plumbing, with matching/binding behavior defined outside this header.

## `sources/bpf-next/include/linux/raspberrypi/vchiq_cfg.h`
Pure constant/config header for VCHIQ protocol versions, slot/service counts, and debug/stats defaults. The critical study note is that `VCHIQ_VERSION*` and slot/service limits are protocol contract values, so mismatches across endpoints are compatibility risks.

## `sources/bpf-next/include/linux/raspberrypi/vchiq_core.h`
Main VCHIQ core contract: protocol constants, shared-memory layout, service/state structs, debug hooks, quota tracking, DMA pagelists, and the core host-side API surface. The important study targets are `struct vchiq_service`, `struct vchiq_shared_state`, `struct vchiq_slot_zero`, `struct vchiq_state`, remote-event semantics, and the many exported lifecycle/message/bulk helpers; risks are very high shared-memory/concurrency complexity and strict protocol layout sensitivity.

## `sources/bpf-next/include/linux/raspberrypi/vchiq_debugfs.h`
Small debugfs facade for VCHIQ. It defines the `vchiq_debugfs_node` wrapper plus init/deinit and per-instance add/remove hooks; integration value is observability, with lifecycle correctness delegated to callers/implementation.

## `sources/bpf-next/include/linux/ratelimit.h`
Inline helpers and warning macros built around `struct ratelimit_state`. Important pieces are init/reset/miss-accounting helpers, release-time suppressed-message reporting, and `WARN_ON_RATELIMIT` / `WARN_RATELIMIT`; risks are shared-state mutation races if callers bypass the provided locking patterns and config differences when `CONFIG_PRINTK` is off.

## `sources/bpf-next/include/linux/ratelimit_types.h`
Definition header for the ratelimit state object and its initializers. Key items are default interval/burst constants, flags like `RATELIMIT_MSG_ON_RELEASE`, `struct ratelimit_state`, initializer macros, and the `___ratelimit()` backend prototype; study note is that behavior is mostly in the unseen implementation, while this file fixes structure layout and initialization conventions.

## `sources/bpf-next/include/linux/rational.h`
Single exported helper for bounded rational approximation. Integration role is support code for clock/PLL and similar ratio-fitting logic; risk is purely semantic because the algorithm and its edge-case handling are not visible here.

## `sources/bpf-next/include/linux/rbtree.h`
Core red-black tree API plus a set of higher-level helpers for cached roots, linked roots, insertion, lookup, and iteration. The main study points are ownership of comparison/search logic by callers, the RCU-aware variants like `rb_find_rcu()`/`rb_link_node_rcu()`, and helpers such as `rb_add*` and `rb_find_add*`; risks are caller-managed synchronization, false negatives under concurrent RCU rotations, and side-link maintenance for linked trees.

## `sources/bpf-next/include/linux/rbtree_augmented.h`
Augmented-rbtree support layer that lets callers maintain subtree aggregates during inserts, erases, and rotations. Important symbols are `struct rb_augment_callbacks`, `rb_insert_augmented*`, `rb_erase_augmented*`, and the `RB_DECLARE_CALLBACKS*` templates; risk is that callback logic must preserve invariants exactly, and bugs are subtle because augmentation repair is woven into balancing logic.

## `sources/bpf-next/include/linux/rbtree_latch.h`
Latched dual-copy rbtree for unconditional lockless lookup, built from two trees plus a `seqcount_latch_t`. The key API is `latch_tree_insert()`, `latch_tree_erase()`, and `latch_tree_find()` with `struct latch_tree_ops`; main risks are strict writer serialization requirements, inability to guarantee stable iteration, and the need for an RCU quiescent state before node reuse/free.

## `sources/bpf-next/include/linux/rbtree_types.h`
Structure-only header for rb-node/root variants and their initializers. It establishes the memory layout for plain, cached-leftmost, and linked rbtrees; the main study note is that helper APIs elsewhere assume these exact layouts and the node alignment.

## `sources/bpf-next/include/linux/rcu_node_tree.h`
Compile-time derivation of TREE_RCU/TREE_SRCU hierarchy shape from `NR_CPUS` and `CONFIG_RCU_FANOUT*`. Important outputs are `RCU_NUM_LVLS`, per-level node-count macros, and initialization/name arrays; risk is configuration-sensitive scaling and memory-layout consequences, with an explicit compile-time failure if fanout is insufficient.

## `sources/bpf-next/include/linux/rcu_notifier.h`
Optional notifier-chain API for RCU CPU stall reporting. The actionable symbols are the stall action constants plus register/unregister APIs that degrade to `-EEXIST`/`-ENOENT` stubs when the feature is unavailable; callers must treat it as a conditional capability.

## `sources/bpf-next/include/linux/rcu_segcblist.h`
Definition header for simple and segmented RCU callback lists, including detailed NOCB offload/de-offload state-machine commentary. Important pieces are `struct rcu_cblist`, `struct rcu_segcblist`, segment index semantics (`RCU_DONE_TAIL` etc.), per-segment GP tracking, and flags like `SEGCBLIST_OFFLOADED`; risk is very high semantic complexity because correctness depends on exact tail/length/grace-period invariants.

## `sources/bpf-next/include/linux/rcu_sync.h`
Lightweight RCU-based synchronization helper for readers with a fastpath and updaters that occasionally force grace-period coordination. Important symbols are `struct rcu_sync`, `rcu_sync_is_idle()`, and the init/enter/exit/dtor APIs; the primary risk is using the idle check outside an RCU read-side critical section, which the header explicitly treats as suspicious.

## `sources/bpf-next/include/linux/rculist.h`
Large collection of RCU-safe doubly-linked-list and hlist mutation/traversal primitives. Study should focus on the writer-side helpers (`list_add_rcu`, `list_del_rcu`, splice/replace variants), reader-side traversal macros for RCU/SRCU/BH/lockless cases, and the comments spelling out lifetime/freeing rules; major risks are mixing incompatible deletion styles, failing to defer frees past a grace period, and traversing without the required protection.

## `sources/bpf-next/include/linux/rculist_bl.h`
RCU helpers for `hlist_bl`, where a lock bit is stored in the low pointer bits. Important symbols are the first/next accessors, `hlist_bl_set_first_rcu()`, add/delete helpers, and traversal macros; the main risk is low-bit pointer encoding, which makes alignment and locking discipline non-optional.

## `sources/bpf-next/include/linux/rculist_nulls.h`
RCU helpers for `hlist_nulls`, whose nulls markers encode bucket identity to support restartable lockless hash traversal. Important APIs are add/delete/replace helpers and the `hlist_nulls_for_each_entry_rcu*` macros with their explicit barrier note; risks are specialized nulls semantics, restart requirements under races, and the usual grace-period lifetime rules.

## `sources/bpf-next/include/linux/rcupdate.h`
Primary RCU API header covering read-side locking, callback/grace-period primitives, pointer publication/dereference rules, lockdep assertions, `kfree_rcu` helpers, and config-specific behavior for preemptible, tasks, lazy, nocb, and strict modes. The most important study points are the distinction between `rcu_assign_pointer()` and `RCU_INIT_POINTER()`, the different read-lock flavors, the `rcu_dereference*_check()` family, and the documented blocking/context rules; risks are pervasive because misuse often compiles cleanly but breaks memory ordering, lifetime safety, or context constraints.
