## `sources/bpf-next/include/linux/notifier.h`
- Purpose: declares the kernel notifier-chain API for event fanout without hard-coded callback lists; supports atomic, blocking, raw, and SRCU variants with different execution/locking constraints.
- Important symbols/config: `struct notifier_block`, `notifier_fn_t`, head types (`atomic_notifier_head`, `blocking_notifier_head`, `raw_notifier_head`, `srcu_notifier_head`), init macros, register/unregister/call-chain entrypoints, and return/status macros like `NOTIFY_OK`, `NOTIFY_STOP`, `notifier_from_errno()`, `notifier_to_errno()`.
- Dependencies/integration: depends on locking/RCU primitives (`spinlock`, `rwsem`, `mutex`, `srcu`); this is a cross-subsystem contract used by modules and core kernel code to publish lifecycle/state changes.
- Risks/study notes: callback context rules are critical; unregistering from inside active chains is forbidden for most types; SRCU heads require dynamic cleanup; priority ordering and stop-mask semantics matter for veto-style users.

## `sources/bpf-next/include/linux/ns/ns_common_types.h`
- Purpose: defines the common namespace base type and type-generic helpers shared across cgroup/ipc/mount/net/pid/time/user/uts namespaces.
- Important symbols/config: `struct ns_common` embeds `refcount_t __ns_ref`, `u32 ns_type`, cached `dentry`, `proc_ns_operations`, `inum`, plus either `struct ns_tree` or `struct rcu_head`; `_Generic` helpers map namespace pointers to `ns_common`, init inode/id, init object, ops, and type flags; `FOR_EACH_NS_TYPE` derives `CLONE_NS_ALL` and `ns_common_type()`.
- Dependencies/integration: pulls in `nstree_types.h`, `rbtree`, `refcount`, `uapi/linux/sched.h`; integrates namespace objects with proc/nsfs operations and tree indexing.
- Risks/study notes: the two-tier lifetime model is the main design point here; `__ns_ref` controls memory lifetime while `__ns_ref_active` in `struct ns_tree` controls visibility/resurrection. `_Generic` usage makes type coverage explicit but easy to break if a new namespace type is added incompletely.

## `sources/bpf-next/include/linux/ns/nstree_types.h`
- Purpose: supplies pure data structures for namespace indexing trees introduced in 2025.
- Important symbols/config: `struct ns_tree_root` combines an rbtree root and ordered list head; `struct ns_tree_node` gives each namespace a tree node plus list linkage; `struct ns_tree` adds `ns_id`, active refcount, nodes for unified/per-type/owner trees, and an owner-root tree.
- Dependencies/integration: depends on `rbtree` and `list`; intended to be embedded via `struct ns_common` for fast lookup plus ordered iteration.
- Risks/study notes: the comment says list order matches the rbtree order, so insertion/removal code elsewhere must preserve both structures consistently; multiple nodes per namespace means ownership/unified/per-type tree membership bugs can diverge.

## `sources/bpf-next/include/linux/ns_common.h`
- Purpose: wraps `ns_common` initialization and reference/active-reference management with inline helpers and invariants for initial namespaces.
- Important symbols/config: `NS_COMMON_INIT`, `ns_common_init()`, `ns_common_init_inum()`, `ns_common_free()`, `ns_ref_*` and `ns_ref_active_*` helpers, `ns_get_unless_inactive()`, plus init-namespace checks `is_ns_init_inum()` and `is_ns_init_id()`.
- Dependencies/integration: relies on `ns_common_types.h`, `refcount`, `vfsdebug`, nsfs uapi constants; ties namespace lifetimes to tree membership and proc/nsfs exposure.
- Risks/study notes: initial namespaces are special-cased to stay at fixed refcounts of 1 with warning checks; misuse of `__ns_ref_*` vs active refs will cause visibility/lifetime mismatches. `ns_get_unless_inactive()` is the safe gate for reopening only active namespaces.

## `sources/bpf-next/include/linux/nsc_gpio.h`
- Purpose: exposes a common GPIO abstraction for older National Semiconductor/Geode and PC8736x style GPIO blocks.
- Important symbols/config: `struct nsc_gpio_ops` defines low-level hooks (`gpio_config`, `gpio_dump`, `gpio_get`, `gpio_set`, `gpio_change`, `gpio_current`) plus module ownership and `struct device *dev`; exported file-operation helpers are `nsc_gpio_read`, `nsc_gpio_write`, `nsc_gpio_dump`.
- Dependencies/integration: intended for chip-family-specific drivers to provide hardware access while sharing common char-device style operations in the `nsc_gpio` module.
- Risks/study notes: this header has no locking or policy; correctness depends on backend drivers implementing register semantics consistently per minor number.

## `sources/bpf-next/include/linux/nsfs.h`
- Purpose: declares namespace-fs helpers for turning namespace objects into paths/names and for working with current task namespaces.
- Important symbols/config: `ns_get_path()`, `ns_get_path_cb()`, `ns_match()`, `ns_get_name()`, `nsfs_init()`, `_Generic` macro `__current_namespace_from_type()`, `current_in_namespace()`, and `nsproxy_ns_active_get/put()`.
- Dependencies/integration: depends on `ns_common.h`, creds, pid namespaces, `task_struct`, and `nsproxy`; bridges namespace lifetime management with proc/nsfs exposure.
- Risks/study notes: `_Generic` current-namespace mapping makes “current namespace equality” type-safe but only for listed namespace types; `nsproxy_ns_active_get/put()` implies nsproxy carries active refs distinct from plain object refs.

## `sources/bpf-next/include/linux/nsproxy.h`
- Purpose: defines the per-task namespace bundle (`struct nsproxy`) and APIs for copying, switching, and deactivating namespace sets.
- Important symbols/config: `struct nsproxy` holds refs to uts/ipc/mnt/pid-for-children/net/time/time-for-children/cgroup namespaces and a `refcount_t count`; `struct nsset` packages partial namespace installs and `nsset_cred()` exposes mutable creds only for `CLONE_NEWUSER`.
- Dependencies/integration: depends on `sched.h`, `refcount`, `spinlock`; consumed by fork/unshare/exec/exit credential and task namespace transition code.
- Risks/study notes: comments define the locking model: only current may mutate `tsk->nsproxy`, and other-task reads require `task_lock()`. `put_nsproxy()` triggers `deactivate_nsproxy()` on last reference, so teardown has side effects beyond memory free.

## `sources/bpf-next/include/linux/nstree.h`
- Purpose: declares namespace-tree operations layered over `struct ns_tree`/`ns_common`.
- Important symbols/config: global roots for each namespace type, node/root init/add/delete helpers, `to_ns_tree()` `_Generic` mapper, `ns_tree_gen_id()`, lookup and adjacency helpers, and convenience macros `ns_tree_add[_raw]`, `ns_tree_remove`, `ns_tree_active`.
- Dependencies/integration: depends on `nstree_types.h`, `nsproxy.h`, `rbtree`, `rculist`, `cookie.h`, nsfs uapi; this is the API for maintaining the unified/per-type namespace indices described in the namespace headers.
- Risks/study notes: ID assignment and tree insertion are split (`__ns_tree_gen_id` vs `__ns_tree_add_raw`), so callers must use the right helper; `ns_tree_active()` checks RB node emptiness, not active refcount.

## `sources/bpf-next/include/linux/ntb.h`
- Purpose: main public API for the PCIe Non-Transparent Bridge subsystem, covering device registration, client binding, link/memory-window/doorbell/scratchpad/message operations, and optional MSI support.
- Important symbols/config: topology/speed/width enums; `struct ntb_client_ops`, `ntb_ctx_ops`, and very large `struct ntb_dev_ops`; `struct ntb_client` and `struct ntb_dev`; validation helpers `*_ops_is_valid()`; inline wrappers implement defaults/fallbacks for optional ops; `CONFIG_NTB_MSI` gates MSI helpers/stubs.
- Dependencies/integration: depends on core device/PCI/interrupt infrastructure and provides a stable contract between NTB hardware drivers and upper-layer NTB clients.
- Risks/study notes: many wrappers silently return defaults or `-EINVAL`, so client code must know which hardware features are optional; link-up checks are enforced in some wrappers (for example `ntb_mw_get_align()`); callback validity rules in `ntb_dev_ops_is_valid()` are subtle and effectively encode API invariants.

## `sources/bpf-next/include/linux/ntb_transport.h`
- Purpose: declares a higher-level NTB transport queue API on top of the NTB core for client devices exchanging packets/messages.
- Important symbols/config: opaque `struct ntb_transport_qp`, `struct ntb_transport_client`, `struct ntb_queue_handlers`, client registration/unregistration, queue create/free, rx/tx enqueue/remove, link up/down/query, max packet size, and free-entry queries.
- Dependencies/integration: integrates device-driver style clients with an NTB transport implementation that multiplexes data over queue pairs.
- Risks/study notes: only declarations are present, so queue ownership, callback threading, and buffer lifetime must be learned from implementation; handlers imply asynchronous completion semantics for both RX and TX.

## `sources/bpf-next/include/linux/nubus.h`
- Purpose: public driver-facing API for classic NuBus devices/resources, including ROM directory parsing, driver registration, and procfs exposure.
- Important symbols/config: `struct nubus_dir`, `nubus_dirent`, `nubus_board`, `nubus_rsrc`, `nubus_driver`; iteration macros over functional resources; directory parsing helpers; procfs helpers under `CONFIG_PROC_FS`; driver-model helpers and `nubus_slot_addr()`.
- Dependencies/integration: depends on generic device model plus architecture/uapi NuBus definitions; acts like a bus subsystem contract for discovery and per-board resources.
- Risks/study notes: APIs return `0`/`-1` rather than errno style for many directory routines; ROM resource parsing is low-level and pointer-heavy; slot 0 is special and several fields are documented as bogus/useless there.

## `sources/bpf-next/include/linux/numa.h`
- Purpose: common NUMA helper declarations plus non-NUMA stubs.
- Important symbols/config: `NUMA_NO_MEMBLK`, `numa_valid_node()`, `__initdata_or_meminfo`, `NODE_DATA(nid)`, node-data allocators, nearest-node helpers, `memory_add_physaddr_to_nid()`, `phys_to_target_node()`, `numa_fill_memblks()`, and `numa_map_to_online_node()`.
- Dependencies/integration: under `CONFIG_NUMA` it depends on arch sparsemem and exports hooks used by memory hotplug/topology code; without NUMA it degrades to simple stubs.
- Risks/study notes: behavior changes materially with `CONFIG_NUMA` and `CONFIG_NUMA_KEEP_MEMINFO`; callers must not assume meaningful node mapping when NUMA is disabled because many stubs return `0` or `NUMA_NO_NODE`.

## `sources/bpf-next/include/linux/numa_memblks.h`
- Purpose: defines early-boot NUMA memory-block inventory and distance-table APIs when `CONFIG_NUMA_MEMBLKS` is enabled.
- Important symbols/config: `struct numa_memblk`, `struct numa_meminfo`, `NR_NODE_MEMBLKS`, add/remove/cleanup/init functions, global `numa_distance_cnt`, and NUMA emulation interfaces under `CONFIG_NUMA_EMU`; `CONFIG_NUMA_KEEP_MEMINFO` re-exports mapping hooks.
- Dependencies/integration: used during early topology discovery/boot memory setup before full runtime NUMA structures exist.
- Risks/study notes: the fixed block count (`MAX_NUMNODES * 2`) is an obvious limit; much of this is `__init`, so it is boot-path only unless keep-meminfo is enabled.

## `sources/bpf-next/include/linux/nvme-auth.h`
- Purpose: declares NVMe DH-HMAC-CHAP and PSK-related helper APIs used by NVMe authentication flows.
- Important symbols/config: `struct nvme_dhchap_key`, HMAC and DH-group lookup helpers, `struct nvme_auth_hmac_ctx`, HMAC init/update/final APIs, key parse/transform/allocation helpers, challenge augmentation, DH private/public/session key generation, PSK/digest/TLS-PSK derivation.
- Dependencies/integration: depends on kernel crypto KPP and SHA2 HMAC contexts; this is a support layer underneath NVMe fabrics auth command handling.
- Risks/study notes: the header exposes variable-sized key structures and size helpers, so allocation-size correctness matters; hash/group IDs must align with `linux/nvme.h` auth protocol constants.

## `sources/bpf-next/include/linux/nvme-fc-driver.h`
- Purpose: large transport/LLDD contract for NVMe over Fibre Channel, covering host and target roles.
- Important symbols/config: LS request/response structs (`nvmefc_ls_req`, `nvmefc_ls_rsp`), FCP request structs (`nvmefc_fcp_req`, `nvmefc_tgt_fcp_req`), local/remote/target port objects, `nvme_fc_port_template` and `nvmet_fc_target_template`, registration APIs, receive/abort/invalidate-host entrypoints, and `NVME_FC_FEAT_UUID`.
- Dependencies/integration: depends on scatterlists, blk-mq, FC/NVMe transport semantics; this is the ABI boundary between FC low-level drivers and nvme-fc/nvmet-fc transport layers.
- Risks/study notes: ownership/lifetime rules are intricate and heavily documented in comments; many operations are asynchronous and require done-callback completion even after abort or unregister. Structure alignment (`__aligned(sizeof(u64))`) is ABI-relevant.

## `sources/bpf-next/include/linux/nvme-fc.h`
- Purpose: protocol structure/constant definitions for FC-NVME-2 framing, link services, descriptors, and transport addressing.
- Important symbols/config: command IU flags/categories, ERSP/SR IUs, LS command/descriptor enums, descriptor structs for create-association/create-connection/disconnect flows, rejection reason/explanation enums, `fcnvme_lsdesc_len()`, timeout constants, and FC transport-address string length macros.
- Dependencies/integration: depends on FC FS uapi types and `struct nvme_command`; used by both host and target FC transport code and LLDDs to build/parse wire-format payloads.
- Risks/study notes: many structs are wire-format/packed-by-layout sensitive; minimum-length macros for association requests are important for validation of variable payloads.

## `sources/bpf-next/include/linux/nvme-keyring.h`
- Purpose: optional keyring-facing helpers for NVMe TLS PSK storage/lookup.
- Important symbols/config: when `CONFIG_NVME_KEYRING` is enabled, exports PSK refresh/default selection/keyring ID/key lookup; otherwise returns `-ENOTSUPP` via stubs or zero IDs.
- Dependencies/integration: depends on kernel keyrings and is likely used by NVMe/TCP or fabrics auth code to manage derived TLS PSKs.
- Risks/study notes: the disabled-config stub for `nvme_tls_psk_refresh()` has a slightly different `subnqn` constness than the enabled prototype, which is source-compatible in practice but worth noticing when auditing callers.

## `sources/bpf-next/include/linux/nvme-rdma.h`
- Purpose: small wire-format header for NVMe/RDMA connection management.
- Important symbols/config: default port and queue-size constants, `enum nvme_rdma_cm_fmt`, reject/status codes with `nvme_rdma_cm_msg()`, and fixed-size connect request/reply/reject structs.
- Dependencies/integration: used by NVMe/RDMA connection setup logic to encode/decode RDMA CM private data.
- Risks/study notes: only a single format version is defined here; status decoding is helper-only, so any unrecognized wire value falls back to a generic string.

## `sources/bpf-next/include/linux/nvme-tcp.h`
- Purpose: defines NVMe/TCP protocol PDUs, constants, and enums.
- Important symbols/config: discovery/admin constants, digest/TLS enums, fatal error statuses, PDU types/flags, common `struct nvme_tcp_hdr`, init-connection/request/response/terminate/command/response/r2t/data PDUs, and `union nvme_tcp_pdu`.
- Dependencies/integration: depends on `linux/nvme.h`; used by NVMe/TCP host/target implementations for wire-format parsing and construction.
- Risks/study notes: protocol structs are layout-sensitive; `NVME_TCP_FES_R2T_LIMIT_EXCEEDED` and `NVME_TCP_FES_DATA_LIMIT_EXCEEDED` share value `0x05`, so error interpretation depends on context.

## `sources/bpf-next/include/linux/nvme.h`
- Purpose: the central NVMe protocol definition header covering identify/log structures, commands, completions, fabrics, auth, discovery, status codes, and many register/feature constants.
- Important symbols/config: transport/discovery constants, controller register offsets and bitfields, identify structs (`nvme_id_ctrl`, `nvme_id_ns`, ZNS/NVM variants), log structs, all major admin/I/O/fabrics/auth command structs, `struct nvme_command`, `struct nvme_completion`, status-code enums, helper macros like `NVME_CAP_*`, `nvme_lbaf_index()`, `nvme_is_fabrics()`, `nvme_is_write()`, and verbose-error stubs under `CONFIG_NVME_VERBOSE_ERRORS`.
- Dependencies/integration: depends only on common kernel types/uuid, but serves as the shared ABI and wire-format contract for every NVMe transport and much of block/storage code.
- Risks/study notes: this file is extremely ABI-sensitive; struct layout, endian types, and bitfield masks must match spec exactly. Many helpers assume command opcode conventions (for example odd opcode/fctype implying write), which is compact but non-obvious.

## `sources/bpf-next/include/linux/nvmem-consumer.h`
- Purpose: consumer-side API for the NVMEM framework.
- Important symbols/config: `struct nvmem_cell_lookup`, notifier event enums (`NVMEM_ADD`, `NVMEM_CELL_ADD`, etc.), cell-based getters/readers/writers, direct device read/write APIs, lookup registration, notifiers, and OF helpers; almost all APIs have `CONFIG_NVMEM` and `CONFIG_OF` stub fallbacks.
- Dependencies/integration: depends on `notifier.h`, device model, and provider-side cell/device concepts; consumers use this to read named fuses/EEPROM/OTP cells without provider-specific code.
- Risks/study notes: callers must be prepared for `ERR_PTR(-EOPNOTSUPP)` or `-EOPNOTSUPP` in config-disabled builds; notification consumers rely on the generic notifier-chain semantics from `notifier.h`.

## `sources/bpf-next/include/linux/nvmem-provider.h`
- Purpose: provider/layout-side API for registering NVMEM devices and parsed layouts.
- Important symbols/config: callback typedefs (`nvmem_reg_read_t`, `nvmem_reg_write_t`, `nvmem_cell_post_process_t`), `enum nvmem_type`, `struct nvmem_keepout`, `nvmem_cell_info`, `nvmem_config`, `nvmem_layout`, `nvmem_layout_driver`, plus register/unregister helpers and OF layout-container lookup.
- Dependencies/integration: depends on device model and GPIO consumer; providers describe raw storage geometry/access callbacks while optional layouts add runtime-discovered cells.
- Risks/study notes: `nvmem_config` has many policy knobs (`read_only`, `root_only`, `ignore_wp`, legacy OF cells, keepouts); provider bugs here can expose wrong offsets/sizes or write into protected regions. Layouts are effectively plugins and add another lifecycle layer.

## `sources/bpf-next/include/linux/nvram.h`
- Purpose: architecture abstraction for NVRAM access, with portable wrapper helpers over byte and bulk operations.
- Important symbols/config: `struct nvram_ops`, exported `arch_nvram_ops`, wrappers `nvram_get_size`, `nvram_read_byte`, `nvram_write_byte`, `nvram_read_bytes`, `nvram_write_bytes`, `nvram_read`, `nvram_write`; PPC uses `ppc_md` hooks instead of `arch_nvram_ops`.
- Dependencies/integration: includes uapi NVRAM definitions and optionally PPC machine descriptor hooks; consumers can use the wrappers without knowing architecture-specific backends.
- Risks/study notes: wrappers silently fall back to per-byte loops when bulk ops are absent, which is simple but potentially slow; absent support returns `-ENODEV` or `0xFF` defaults.

## `sources/bpf-next/include/linux/oa_tc6.h`
- Purpose: public API for the OPEN Alliance TC6 10BASE-T1x MAC-PHY serial interface framework over SPI.
- Important symbols/config: opaque `struct oa_tc6`, lifecycle APIs `oa_tc6_init/exit`, register read/write single and multi helpers, TX path `oa_tc6_start_xmit()`, and `oa_tc6_zero_align_receive_frame_enable()`.
- Dependencies/integration: depends on Ethernet core, SPI, and `net_device`; intended as a reusable lower layer for MAC-PHY drivers using the OA TC6 serial protocol.
- Risks/study notes: no locking/context documentation is present here; transport framing and register-address semantics must be learned from implementation/spec.

## `sources/bpf-next/include/linux/objagg.h`
- Purpose: API for object aggregation/deduplication with root objects plus delta objects.
- Important symbols/config: `struct objagg_ops` with root/delta create/destroy hooks and `obj_size`; opaque `objagg`, `objagg_obj`, `objagg_hints`; object get/put/create/destroy; stats structures; optimization hint interfaces and `enum objagg_opt_algo_type`.
- Dependencies/integration: standalone generic utility, likely used by networking/switch offload code to compress repeated objects into shared roots plus deltas.
- Risks/study notes: API design assumes caller-supplied semantic equivalence via `delta_check`; ownership of returned `root_priv`/`delta_priv` is callback-managed, so lifetime bugs will be caller-side.

## `sources/bpf-next/include/linux/objpool.h`
- Purpose: lockless per-CPU ring-array multi-producer/multi-consumer object pool for preallocated objects.
- Important symbols/config: `struct objpool_slot`, `struct objpool_head`, init/fini/drop/free APIs, inline `objpool_pop()`/`objpool_push()` with IRQ disable and per-CPU probing, and initialization/finalization callback typedefs.
- Dependencies/integration: depends on atomics, refcounting, CPU masks, IRQ helpers, and SMP primitives; intended for high-contention or interrupt-context object allocation where regular allocators are too costly or disallowed.
- Risks/study notes: correctness relies on subtle acquire/release ordering around `head`, `tail`, and `last`; capacity is fixed; reclamation after `objpool_fini()` requires external quiescence guarantees, explicitly called out for asynchronous users like kretprobes.

## `sources/bpf-next/include/linux/objtool.h`
- Purpose: objtool-facing annotation macros for unwind metadata, stack-frame exceptions, reachability markers, and unret validation hooks.
- Important symbols/config: under `CONFIG_OBJTOOL`, C and asm versions of `UNWIND_HINT`, `STACK_FRAME_NON_STANDARD`, `STACK_FRAME_NON_STANDARD_FP`, `ASM_REACHABLE`; when disabled they compile to no-ops. `VALIDATE_UNRET_BEGIN` depends on `CONFIG_NOINSTR_VALIDATION` and mitigation configs.
- Dependencies/integration: depends on `objtool_types.h` and annotate macros; these macros emit entries into special discard sections consumed by objtool during build-time analysis.
- Risks/study notes: these annotations directly affect ORC/unwind correctness and validation suppression; overusing `STACK_FRAME_NON_STANDARD` can hide real stack metadata bugs.

## `sources/bpf-next/include/linux/objtool_types.h`
- Purpose: shared type and constant definitions for objtool-generated unwind and annotation metadata.
- Important symbols/config: C-visible `struct unwind_hint` plus numeric constants for unwind-hint types (`UNDEFINED`, `END_OF_STACK`, `CALL`, `REGS`, `FUNC`, `SAVE`, `RESTORE`) and annotation kinds (`ANNOTYPE_*`, `ANNOTYPE_DATA_SPECIAL`).
- Dependencies/integration: consumed by both inline/C/asm annotation sites and objtool’s build-time parsers to agree on section payload formats.
- Risks/study notes: the numeric values are effectively ABI between kernel build artifacts and objtool logic; changes must stay synchronized with tool-side readers.
