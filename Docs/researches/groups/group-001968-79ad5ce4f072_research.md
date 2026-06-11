## `sources/bpf-next/drivers/infiniband/core/packer.c`
Purpose: generic bit/byte packing and unpacking between in-memory C structs and wire-format buffers, driven by `struct ib_field` descriptor tables from `rdma/ib_pack.h`.

- Important symbols: `value_read()` and `value_write()` handle endian-aware scalar extraction/storage for 1/2/4/8-byte fields; `ib_pack()` and `ib_unpack()` are the exported descriptor-driven marshalling entry points.
- Encoding model: fields `<= 32` bits are merged into `__be32` words, `<= 64` bits into `__be64`, and larger fields are copied bytewise. `offset_words`, `offset_bits`, `size_bits`, `struct_offset_bytes`, and `struct_size_bytes` fully define layout.
- Dependencies: relies on Linux endian helpers, `memcpy`/`memset`, and callers providing correct descriptor tables. This file is directly used by SA code for Path/Service/ClassPortInfo record layouts.
- Integration role: foundational ABI/wire-format helper for SA MAD payloads and any RDMA code that must match InfiniBand/OPA bitfield layouts exactly.
- Risks: pointer arithmetic on `void *` is a GCC extension; `(1ull << size_bits)` is unsafe when `size_bits == 64`, but the code avoids that in the `<=32` path and uses a different mask expression for `<=64`; descriptor mistakes silently corrupt wire data; non-byte-aligned large fields only warn.
- Study notes: read this together with descriptor tables in `sa_query.c`; the descriptor tables are effectively the protocol schema.

## `sources/bpf-next/drivers/infiniband/core/rdma_core.c`
Purpose: core uverbs object lifecycle manager for userspace RDMA objects, covering allocation, lookup, locking, destruction, fd-backed objects, IDR/XArray-backed handles, and ufile teardown.

- Important symbols: `uverbs_uobject_put()`, `uverbs_try_lock_object()`, `uobj_destroy()`, `rdma_lookup_get_uobject()`, `rdma_alloc_begin_uobject()`, `rdma_alloc_commit_uobject()`, `rdma_alloc_abort_uobject()`, `rdma_lookup_put_uobject()`, `uverbs_destroy_ufile_hw()`, and exported type classes `uverbs_idr_class` / `uverbs_fd_class`.
- Locking model: `uobj->usecnt` is a custom lock state machine: positive for shared readers, `-1` for exclusive writer, unchanged for destroy lookups. `hw_destroy_rwsem` serializes hardware teardown versus normal operations. Object memory lifetime is `kref`-based with `kfree_rcu`.
- Handle backends: IDR/XArray objects reserve a slot with `NULL`, then commit by storing the `uobj`; fd objects allocate an anonymous inode fd and later install it. Backend-specific hooks live in `struct uverbs_obj_type_class`.
- Dependencies: `ib_uverbs_file`, `ib_uobject`, `uverbs_attr_bundle`, XArray, anon inodes, rdmacg charging, restrack/ucontext cleanup, and device disassociation SRCU.
- Integration role: this is the dispatcher/glue between uAPI method handlers and driver object implementations. Drivers plug in `alloc_begin`, `destroy_hw`, `remove_handle`, `lookup_get`, and related hooks; command paths call `uverbs_get_uobject_from_file()` and `uverbs_finalize_object()`.
- Risks: lifetime rules are subtle, especially around DESTROY mode, RCU visibility in the XArray, and fd release paths; partial destroy failures intentionally leak until later cleanup; several comments describe invariants that callers must uphold.
- Study notes: pair this with `rdma_core.h` for API surface and with `uverbs_types.h`/driver object classes for actual per-object semantics.

## `sources/bpf-next/drivers/infiniband/core/rdma_core.h`
Purpose: public internal header for the uverbs core object/runtime API and for the runtime description of the uverbs syscall surface.

- Important symbols: lifecycle APIs `uverbs_destroy_ufile_hw()`, `uobj_destroy()`, `uverbs_get_uobject_from_file()`, `uverbs_finalize_object()`, `setup_ufile_idr_uobject()`, `release_ufile_idr_uobject()`. Runtime schema types: `struct uverbs_api_ioctl_method`, `struct uverbs_api_write_method`, `struct uverbs_api_attr`, `struct uverbs_api`.
- Configuration/runtime schema: `uverbs_api` stores a radix tree of API objects plus legacy write-method tables; inline helpers `uapi_get_object()` and `uapi_get_method()` resolve object IDs and command IDs with defined error conventions such as `-ENOMSG` for “any object”.
- Dependencies: `rdma/uverbs_types.h`, `rdma/uverbs_ioctl.h`, `rdma/ib_verbs.h`, and kernel radix tree infrastructure.
- Integration role: shared contract between uverbs method dispatch code and `rdma_core.c`; also declares external uAPI definition arrays for different object families (`cq`, `qp`, `mr`, `wq`, etc.).
- Risks: object lookup and command decoding are ABI-sensitive; callers must honor the documented finalize step or leak/leave objects locked.
- Study notes: this header is the concise map of the uverbs object framework; most behavior is implemented in `rdma_core.c`.

## `sources/bpf-next/drivers/infiniband/core/restrack.c`
Purpose: per-device RDMA resource tracking database for user/kernel-visible resources such as PDs, CQs, QPs, MRs, contexts, counters, and SRQs.

- Important symbols: `rdma_restrack_init()`, `rdma_restrack_clean()`, `rdma_restrack_add()`, `rdma_restrack_del()`, `rdma_restrack_count()`, `rdma_restrack_get_byid()`, `rdma_restrack_set_name()`, `rdma_restrack_parent_name()`, `rdma_restrack_new()`.
- Data model: each `ib_device` gets `RDMA_RESTRACK_MAX` roots, each with an `xarray`. Entries carry `kref`, completion, type, ID, and task/kernel-name provenance. Special ID rules exist for QPs and counters.
- Dependencies: `rdma_restrack_entry` embedded in tracked objects, XArray, task refcounting, and type-specific `container_of()` conversions in `res_to_dev()`.
- Integration role: provides generic visibility/accounting hooks for object creation/deletion and lets higher layers query resources by type/ID or count them.
- Risks: `res_to_dev()` must match every supported `rdma_restrack_type`; incorrect embedding/layout would mis-cast objects. `rdma_restrack_del()` waits for final `put`, so external users must release refs promptly.
- Study notes: QPs use QPN-based IDs, with SMI/GSI encoding port into high bits; driver-defined QPs are marked `RESTRACK_DD` and can be hidden from aggregate counts.

## `sources/bpf-next/drivers/infiniband/core/restrack.h`
Purpose: lightweight internal header defining the per-device restrack root structure and public internal function prototypes.

- Important symbols: `struct rdma_restrack_root` with `struct xarray xa` and cyclic `next_id`; prototypes for init/clean/add/del/new/set-name/parent-name helpers.
- Dependencies: relies on `struct rdma_restrack_entry` and `enum rdma_restrack_type` from external RDMA headers, not defined here.
- Integration role: consumed by core/device code to allocate tracking roots and register entries.
- Risks: minimal; the interesting semantics live in `restrack.c`.
- Study notes: useful mainly as a map for what restrack exports internally.

## `sources/bpf-next/drivers/infiniband/core/roce_gid_mgmt.c`
Purpose: manages RoCE GID cache population/removal in response to netdevice and IP address events, including bonding and VLAN/upper-device cases.

- Important symbols: `roce_gid_type_mask_support()`, `rdma_roce_rescan_device()`, `rdma_roce_rescan_port()`, `roce_del_all_netdev_gids()`, notifier handlers `netdevice_event()`, `inetaddr_event()`, `inet6addr_event()`, and init/cleanup entry points `roce_gid_mgmt_init()` / `roce_gid_mgmt_cleanup()`.
- Data/flow: converts IPv4/IPv6 addresses to `union ib_gid`, tags them with `ib_gid_attr.ndev`, then adds/removes all supported RoCE GID types per port. Work is deferred to ordered workqueue `gid-cache-wq` to avoid doing global enumeration directly in notifier context.
- Dependencies: `ib_cache_gid_*` helpers, `ib_enum_roce_netdev()` / `ib_enum_all_roce_netdevs()`, Linux netdevice, bonding, VLAN, IPv4/IPv6 address APIs, and RDMA protocol capability helpers.
- Integration role: bridges network stack topology/address changes into RDMA GID tables, which are needed for address resolution and RoCE path formation.
- Risks: complex filter logic around bonding master/slave transitions and upper/lower device traversal; many `dev_hold`/`dev_put` pairs and deferred work items make lifetime handling delicate; race avoidance relies on RTNL/RCU/workqueue ordering.
- Study notes: understand the filter callbacks first (`is_eth_port_of_netdev_filter`, `is_ndev_for_default_gid_filter`, `upper_device_filter`); they define when a netdevice contributes default GIDs versus IP-derived GIDs.

## `sources/bpf-next/drivers/infiniband/core/rw.c`
Purpose: constructs and tears down RDMA READ/WRITE work request chains over scatterlists or `bio_vec`s, optionally using memory registration, integrity MRs, or contiguous IOVA mapping.

- Important symbols: init APIs `rdma_rw_ctx_init()`, `rdma_rw_ctx_init_bvec()`, `rdma_rw_ctx_signature_init()`; posting/chain APIs `rdma_rw_ctx_wrs()`, `rdma_rw_ctx_post()`; destroy APIs `rdma_rw_ctx_destroy()`, `rdma_rw_ctx_destroy_bvec()`, `rdma_rw_ctx_destroy_signature()`; sizing helpers `rdma_rw_mr_factor()`, `rdma_rw_max_send_wr()`, `rdma_rw_init_qp()`, `rdma_rw_init_mrs()`, `rdma_rw_cleanup_mrs()`.
- Strategy selection: chooses among `RDMA_RW_SINGLE_WR`, `RDMA_RW_MULTI_WR`, `RDMA_RW_MR`, `RDMA_RW_SIG_MR`, and `RDMA_RW_IOVA`. iWARP and `force_mr` require MR paths in some cases; multi-bvec path prefers IOVA coalescing before falling back to direct DMA-mapped SGEs.
- Dependencies: QP capabilities (`max_read_sge`, `max_write_sge`, `attrs.max_sgl_rd`, fast-reg page-list lengths), MR pools (`ib_mr_pool_*`), DMA mapping APIs, scatterlist/sgtable, block-layer `bio_vec` iteration, and integrity/signature support.
- Integration role: performance-critical transport helper used by upper-layer protocols to size queues and build correct SEND chains without duplicating device-specific MR/SGE policy.
- Risks: caller must match init/destroy variant correctly, especially SG versus bvec and IOVA versus MR; pool exhaustion (`-EAGAIN`) is intentionally recoverable only in some paths; queue sizing must account for extra invalidation/registration WRs.
- Study notes: the main policy split is correctness-required MR use for iWARP versus optimization-driven MR use elsewhere. `rdma_rw_ctx_wrs()` is the point where MR keys are finally updated before posting.

## `sources/bpf-next/drivers/infiniband/core/sa.h`
Purpose: small internal SA header for client refcount helpers and multicast/SA query declarations not in public headers.

- Important symbols: inline `ib_sa_client_get()` / `ib_sa_client_put()`, `ib_sa_mcmember_rec_query()`, and multicast init/cleanup prototypes `mcast_init()` / `mcast_cleanup()`.
- Dependencies: `struct ib_sa_client`, `struct ib_sa_mcmember_rec`, `struct ib_sa_query` from `rdma/ib_sa.h`.
- Integration role: shared by `sa_query.c` and multicast support.
- Risks: none beyond normal refcount/completion pairing.
- Study notes: `users` completion semantics are simple: unregister waits until outstanding queries drop the last ref.

## `sources/bpf-next/drivers/infiniband/core/sa_query.c`
Purpose: Subnet Administration query engine for path, service, multicast-member, GUID info, and class-port-info records, with both MAD transport and optional local-service netlink resolution path.

- Important symbols: exported APIs `ib_sa_register_client()`, `ib_sa_unregister_client()`, `ib_sa_cancel_query()`, `ib_init_ah_attr_from_path()`, `ib_sa_path_rec_get()`, `ib_sa_service_rec_get()`, `ib_sa_mcmember_rec_query()`, `ib_sa_guid_info_rec_query()`, `ib_sa_init()` / `ib_sa_cleanup()`, plus pack/unpack helpers `ib_sa_pack_path()`, `ib_sa_unpack_path()`, `ib_sa_pack_service()`, `ib_sa_unpack_service()`.
- Wire-format schema: large descriptor tables (`path_rec_table`, `opa_path_rec_table`, `mcmember_rec_table`, `ib_classport_info_rec_table`, `opa_classport_info_rec_table`, `guidinfo_rec_table`, `service_rec_table`) define exact SA MAD payload layouts and drive `ib_pack()`/`ib_unpack()`.
- Core mechanics: `alloc_mad()` acquires cached SM AH state and allocates an SA MAD; `send_mad()` allocates query IDs in XArray `queries`, arms retry/timeout, and chooses between netlink local-service resolution and direct MAD send; `send_handler()` and `recv_handler()` complete and release queries.
- Dependencies: MAD agent subsystem, XArray, workqueues, RDMA netlink local service, path/GID/AH helpers, OPA conversion helpers, and client/device registration.
- Integration role: central control plane for RDMA address and service discovery. `ib_init_ah_attr_from_path()` also turns returned path records into usable AH attributes for packet routing.
- Risks: heavy lifetime complexity across XArray IDs, MAD send buffers, local-service timeout list, and callback ownership; local-service path mutates `mad_buf->context[1]`; class-port-info retry logic is async and port-state-driven.
- Study notes: this file is the main consumer of `packer.c`. The IB versus OPA dual-format support is explicit: record type decides which descriptor table and query mode are used.

## `sources/bpf-next/drivers/infiniband/core/security.c`
Purpose: enforces InfiniBand pkey/security policy for QPs and MAD agents using Linux security hooks, and reacts to cache changes by forcing offending QPs into error.

- Important symbols: `ib_create_qp_security()`, `ib_open_shared_qp_security()`, `ib_close_shared_qp_security()`, `ib_destroy_qp_security_begin()/abort()/end()`, `ib_security_modify_qp()`, `ib_security_cache_change()`, `ib_security_release_port_pkey_list()`, `ib_mad_agent_security_setup()/cleanup()`, `ib_mad_agent_security_change()`, `ib_mad_enforce_security()`.
- Data model: each IB QP can have `ib_qp_security` with tracked main/alt `port+pkey` settings (`ib_ports_pkeys`), membership in per-port/per-pkey lists, shared-QP linkage, and destroy/error coordination state.
- Dependencies: LSM hooks `security_ib_alloc_security`, `security_ib_free_security`, `security_ib_pkey_access`, `security_ib_endport_manage_subnet`; cached pkey/subnet-prefix lookups; QP modify ops; MAD agent types.
- Integration role: inserted around QP modification and MAD agent setup to ensure userspace/kernel callers only use permitted pkeys and subnet-management operations.
- Risks: concurrency is subtle. Cache-change walkers do not hold the QP mutex until transitioning to error, so list insertion/removal ordering during modify/destroy is critical. Shared-QP security must mirror the real QP’s effective access.
- Study notes: the key pattern is “track every active pkey-index binding, then revalidate all affected QPs when the cached pkey/subnet data changes.”

## `sources/bpf-next/drivers/infiniband/core/smi.c`
Purpose: InfiniBand/OPA directed-route SMP routing logic for send, receive, forwarding, and forwarding-port selection.

- Important symbols: `smi_handle_dr_smp_send()`, `smi_handle_dr_smp_recv()`, `smi_check_forward_dr_smp()`, `smi_get_fwd_port()`, plus OPA counterparts `opa_smi_*`.
- Logic: shared helpers `__smi_handle_dr_smp_send()`, `__smi_handle_dr_smp_recv()`, and `__smi_check_forward_dr_smp()` implement C14 rules from the IB spec using `hop_ptr`, `hop_cnt`, `initial_path`, `return_path`, direction bit, permissive LID handling, and switch/non-switch behavior.
- Dependencies: `rdma/ib_smi.h`, `opa_smi.h`, and caller-provided SMP structs with protocol-specific field layouts.
- Integration role: protocol-state machine used by MAD forwarding/processing paths to decide whether a directed-route SMP is locally handled, forwarded, sent onward, or discarded.
- Risks: correctness is spec-sensitive; off-by-one errors in `hop_ptr` handling would misroute or drop management traffic.
- Study notes: the code is compact but dense; reading it against the cited IB spec clauses is necessary to understand each branch.

## `sources/bpf-next/drivers/infiniband/core/smi.h`
Purpose: internal declarations and small inline helpers for SMI directed-route handling.

- Important symbols: enums `smi_action` and `smi_forward_action`, declarations for send/recv/forward helpers, and inline `smi_check_local_smp()` / `smi_check_local_returning_smp()`.
- Dependencies: `rdma/ib_smi.h` and device `process_mad` capability.
- Integration role: exposes `smi.c` logic to the MAD stack and lets callers cheaply test whether a local SMA/SM should handle a packet.
- Risks: minimal; semantics depend on correct `hop_ptr`/direction state from callers.
- Study notes: useful as the behavioral summary of `smi.c`.

## `sources/bpf-next/drivers/infiniband/core/sysfs.c`
Purpose: builds RDMA core sysfs representation for devices and ports, including static port attributes, GID/PKey tables, PMA counters, and HW statistics.

- Important symbols: device attrs (`node_type`, `node_guid`, `sys_image_guid`, `fw_ver`, `node_desc`), setup/teardown APIs `ib_setup_device_attrs()`, `ib_setup_port_attrs()`, `ib_free_port_attrs()`, client-group helpers `ib_port_register_client_groups()` / `ib_port_unregister_client_groups()`, and lookup helper `ib_port_sysfs_get_ibdev_kobj()`.
- Sysfs structure: creates `ports/<port>/gids`, `pkeys`, `counters`, `gid_attrs/{ndevs,types}`, plus optional `hw_counters` groups at device or port scope. Dynamic attribute arrays are built with flexible structs and per-entry show/store callbacks.
- Dependencies: device/port query ops, PMA MAD `process_mad`, GID cache lookup, RDMA HW stats allocation/fetch callbacks, netdevice naming, and sysfs/kobject APIs.
- Integration role: exposes both static capability/state and dynamic counters to userspace tools. PMA fallback/extended/no-IETF counter group selection is driven by `IB_PMA_CLASS_PORT_INFO`.
- Risks: substantial dynamic allocation and multi-stage sysfs creation means cleanup ordering matters; backward-compatibility behavior intentionally returns zero GIDs instead of errors for unreadable entries; stats caching depends on correct driver `get_hw_stats()` semantics.
- Study notes: this file is both ABI surface and compatibility glue. The distinction between core-created groups and driver-supplied `device->ops.port_groups` is important.

## `sources/bpf-next/drivers/infiniband/core/trace.c`
Purpose: instantiates RDMA core tracepoints.

- Important symbols: `CREATE_TRACE_POINTS` and inclusion of `<trace/events/rdma_core.h>`.
- Dependencies: the actual trace event definitions live in the included trace header, not shown here.
- Integration role: ensures one translation unit emits the tracepoint metadata/symbols.
- Risks: none in this file; all behavior is in the generated tracepoint machinery.
- Study notes: this is a standard Linux tracepoint instantiation stub.

## `sources/bpf-next/drivers/infiniband/core/ucaps.c`
Purpose: manages per-capability `/dev/infiniband/*` character devices representing user capability tokens and resolves them back into a bitmask from supplied FDs.

- Important symbols: `ib_create_ucap()`, `ib_remove_ucap()`, `ib_get_ucaps()`, `ib_cleanup_ucaps()`, internal `ib_ucaps_init()`, `get_devt_from_fd()`, `get_ucap_from_devt()`.
- Data model: global `ucaps_list[RDMA_UCAP_MAX]`, one `ib_ucap` per type with `cdev`, `device`, and `kref`. Types start at `RDMA_UCAP_MLX5_CTRL_LOCAL`; names are hardcoded in `ucap_names`.
- Dependencies: `rdma/ib_ucaps.h`, char-device/class APIs, fd lookup via `fget`, and a global mutex for serialization.
- Integration role: lets drivers publish capability-bearing device nodes and later validate user-supplied FDs into a capability bitmask.
- Risks: `ib_get_ucaps()` treats any unknown fd/device as fatal; type-to-device matching is linear over the array; lifetime relies on all callers balancing `ib_create_ucap()`/`ib_remove_ucap()`.
- Study notes: this is a narrow infrastructure file with ABI implications through device-node naming and permissions (`0600` under `/dev/infiniband/`).
