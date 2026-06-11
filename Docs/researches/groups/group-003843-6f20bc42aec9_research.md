## `sources/bpf-next/include/rdma/ib_verbs.h`
- Purpose: primary kernel RDMA verbs contract. It defines the shared object model (`ib_device`, `ib_qp`, `ib_cq`, `ib_pd`, `ib_mr`, `ib_srq`, `ib_ucontext`, `ib_ah`), capability enums, wire-adjacent structs, driver ops, and the inline wrappers that most RDMA subsystems call.
- Important symbols: `struct ib_device_ops` is the provider vtable and the main extension point; `struct ib_device` carries lifetime, port metadata, netns/netdev linkage, counters, restrack, and object-size metadata; `struct ib_qp_attr`, `ib_qp_init_attr`, `ib_cq_init_attr`, `ib_device_attr`, `ib_port_attr`, `rdma_ah_attr`, `ib_wc`, `ib_send_wr`, and `ib_recv_wr` are the central ABI-like data carriers inside the kernel.
- Configuration/capabilities: many enums mirror uAPI constants (`IB_UVERBS_*`) so kernel/user semantics stay aligned; port/device capability bits (`RDMA_CORE_CAP_*`, `IB_DEVICE_*`, `IBK_*`, raw packet caps, ODP caps, TM/RSS caps) gate behavior across transports.
- Integration role: this header sits between low-level drivers and upper-layer protocols. Drivers fill `ib_device_ops`, allocate extended objects via `INIT_RDMA_OBJ_SIZE` / `rdma_zalloc_drv_obj*`, and expose port/device attributes; ULPs use the inline helpers (`ib_post_send`, `ib_modify_qp`, `ib_poll_cq`, `rdma_create_ah`, `ib_alloc_pd`, etc.) instead of calling ops directly.
- Dependencies: pulls in Linux device/DMA/net/memory/uaccess infrastructure plus RDMA-specific headers like `rdma_counter.h`, `restrack.h`, `signature.h`, `frmr_pools.h`, and several `uapi/rdma/*` definitions. It also depends on IPv4/IPv6 helpers for RoCE address interpretation.
- User-kernel boundary: `struct ib_udata` and the surrounding comments define forward/backward-compatible request/response rules for provider-specific uverbs payloads; `ib_copy_from_udata`, `ib_copy_to_udata`, and “cleared tail” helpers support safe size negotiation.
- Lifetime/concurrency: many objects embed `atomic_t usecnt`, `kref`, `completion`, `rw_semaphore`, `spinlock_t`, or restrack entries. Event callbacks, QP/CQ destruction rules, mmap entry refs, and device registration refs (`ib_device_try_get`) are explicitly encoded here.
- DMA/tooling relevance: `ib_dma_*` wrappers abstract real DMA vs “virt DMA” software providers; `rdma_user_mmap_entry` and `mmap_*` ops define how user mappings are tracked; object-size macros are ABI-critical for driver-private struct embedding.
- Risks: this file is extremely ABI-sensitive inside the kernel ecosystem. Bit definitions mirror user ABI, object layout/lifetimes are cross-subsystem contracts, and many helpers assume correct driver locking/refcount behavior. Endianness, transport-specific semantics, and usercopy validation are easy failure points.
- Study notes: track `ib_device_ops` first, then the core objects, then the inline wrappers. The port capability helpers near the end are the quickest way to understand how IB/RoCE/iWARP/OPA code paths are selected.

## `sources/bpf-next/include/rdma/iba.h`
- Purpose: generic bitfield access helpers for InfiniBand Architecture packet/MAD layouts.
- Important symbols: `_iba_get{8,16,32,64}`, `_iba_set{8,16,32,64}`, `IBA_GET`, `IBA_SET`, `IBA_GET_MEM`, `IBA_SET_MEM`, and the field-description macros `IBA_FIELD*_LOC`, `IBA_FIELD_BLOC`, `IBA_FIELD_MLOC`.
- Dependencies: uses `linux/bitfield.h` for `FIELD_GET/PREP`, endian helpers, and `get_unaligned/put_unaligned` for 64-bit fields because MAD layouts are only guaranteed natural alignment up to 32 bits.
- Integration role: this is the low-level extraction/packing substrate used by spec-driven headers such as `ibta_vol1_c12.h`. It turns table offsets/masks into typed accessor macros without per-field handwritten code.
- Risks: `_IBA_SET_MEM` has an explicit FIXME that trailing bytes are not cleared, so partial writes can leave stale data. Callers must also provide correct field descriptors; wrong offsets silently corrupt wire data.
- Study notes: treat the macro expansion order as the key design. The “field tuple” pattern is what makes later chapter-specific headers concise.

## `sources/bpf-next/include/rdma/ibta_vol1_c12.h`
- Purpose: declarative layout for InfiniBand Communication Manager MAD messages from IBTA volume 1, chapter 12.
- Important symbols: `CM_STRUCT` builds packed CM message shell structs with `struct ib_mad_hdr` plus data words; `CM_REQ_*`, `CM_REP_*`, `CM_REJ_*`, `CM_RTU_*`, `CM_DREQ_*`, `CM_DREP_*`, `CM_LAP_*`, `CM_APR_*`, `CM_SIDR_REQ_*`, `CM_SIDR_REP_*` map spec table fields onto `IBA_*` access tuples.
- Dependencies: entirely layered on `rdma/iba.h`; offsets are relative to `sizeof(struct ib_mad_hdr)`.
- Integration role: enables CM code to read/write standardized MAD contents by symbolic field names instead of open-coded offsets.
- Risks: correctness depends on table offsets matching the spec exactly. Because most definitions are macros, misuse produces compile-time-valid but wire-incompatible packets.
- Study notes: this header is best read as a generated spec map. Follow one message type such as `cm_req_msg` end-to-end to see how the tuple macros encode offsets, widths, and types.

## `sources/bpf-next/include/rdma/iter.h`
- Purpose: iterator API for walking DMA-mapped scatterlists or `ib_umem` in page-aligned contiguous blocks suitable for hardware page sizes.
- Important symbols: `struct ib_block_iter`, `__rdma_block_iter_start`, `__rdma_block_iter_next`, `rdma_block_iter_dma_address`, `rdma_for_each_block`, and `rdma_umem_for_each_dma_block`.
- Dependencies: `linux/scatterlist.h` and `rdma/ib_umem.h`; the `umem` helpers rely on `ib_umem_offset()` and `ib_umem_num_dma_blocks()`.
- Integration role: provides common iteration logic for memory-registration and page-list building code, especially when hardware wants aligned DMA blocks rather than raw SG entries.
- Risks: callers must pass a valid `pgsz` and understand that iteration is over aligned DMA blocks, not original SG fragments. The `umem` iterator depends on offset rounding and block-count bookkeeping being consistent.
- Study notes: the important distinction is between raw SG iteration and block iteration after alignment/merging. `__sg_advance` and `__sg_numblocks` are the state fields to watch.

## `sources/bpf-next/include/rdma/iw_cm.h`
- Purpose: kernel interface for the iWARP connection manager.
- Important symbols: `struct iw_cm_id`, `struct iw_cm_event`, `struct iw_cm_conn_param`, event enums (`IW_CM_EVENT_*`), callback typedefs (`iw_cm_handler`, `iw_event_handler`), and API entry points like `iw_create_cm_id`, `iw_cm_listen`, `iw_cm_connect`, `iw_cm_accept`, `iw_cm_disconnect`.
- Dependencies: includes `linux/in.h` and `rdma/ib_cm.h`; addresses are stored as `sockaddr_storage`.
- Integration role: provides the CM abstraction for iWARP transports, parallel to but distinct from the generic `rdma_cm` API. Providers also hook through `ib_device_ops` iWARP callbacks in `ib_verbs.h`.
- Risks: event delivery may occur before connect/accept calls return, so clients must be reentrancy-safe. Lifetime is split between CM client and provider via `add_ref`/`rem_ref`.
- Study notes: compare this header with `rdma_cm.h` to see what is transport-specific to iWARP versus generic RDMA CM behavior.

## `sources/bpf-next/include/rdma/iw_portmap.h`
- Purpose: declarations for iWARP port-mapping support and its netlink-facing callbacks.
- Important symbols: fixed-size name/address constants, `struct iwpm_dev_data`, `struct iwpm_sa_data`, and functions for pid registration, mapping add/remove/query, and netlink callback handlers.
- Dependencies: `linux/socket.h` and `linux/netlink.h`.
- Integration role: sits beside iWARP CM to manage translated/local/mapped socket addresses, presumably for userland coordination of mapped ports.
- Risks: the API is callback-heavy and address-copy-heavy; fixed-size character arrays make truncation and naming assumptions part of the contract. Error handling is encoded as small enum values rather than richer types.
- Study notes: this file is only declarations, so behavior must be understood from implementations elsewhere. The core concept is mapping between local/remote and “mapped” socket addresses.

## `sources/bpf-next/include/rdma/lag.h`
- Purpose: small interface for RDMA link aggregation slave selection for RoCE address handles.
- Important symbols: `enum rdma_lag_flags`, `rdma_lag_get_ah_roce_slave`, `rdma_lag_put_ah_roce_slave`.
- Dependencies: `net/lag.h`; forward-declares `ib_device` and `rdma_ah_attr`.
- Integration role: lets RDMA code choose and reference a transmit slave netdev for a RoCE AH, tying address-handle routing to network LAG state.
- Risks: lifetime of the returned `net_device` matters; callers must pair get/put correctly.
- Study notes: usage likely appears in RoCE AH creation or send path code where `xmit_slave` is populated.

## `sources/bpf-next/include/rdma/mr_pool.h`
- Purpose: interface for a queue-pair-associated memory-region pool.
- Important symbols: `ib_mr_pool_get`, `ib_mr_pool_put`, `ib_mr_pool_init`, `ib_mr_pool_destroy`.
- Dependencies: `rdma/ib_verbs.h`, especially `struct ib_qp`, `struct ib_mr`, and `enum ib_mr_type`.
- Integration role: supports fast reuse of MRs, likely for FRMR/FastReg-style workflows where repeated allocate/free is too expensive.
- Risks: pool ownership is externalized through a caller-provided `list_head`, so locking/lifetime discipline is not encoded here.
- Study notes: this header is intentionally minimal; the interesting part is that the pool is tied to a QP and can allocate integrity-aware MRs via `max_num_meta_sg`.

## `sources/bpf-next/include/rdma/opa_addr.h`
- Purpose: OPA-specific address and LID/GID helper macros and validators.
- Important symbols: `OPA_SPECIAL_OUI`, `OPA_MAKE_ID`, `OPA_TO_IB_UCAST_LID`, `OPA_GID_INDEX`, multicast-range constants, `ib_is_opa_gid`, `opa_get_lid_from_gid`, `opa_is_extended_lid`, `opa_get_mcast_base`, `rdma_is_valid_unicast_lid`.
- Dependencies: `rdma/opa_smi.h`; uses `union ib_gid`, `IB_MULTICAST_LID_BASE`, and `rdma_ah_attr` helpers from the broader RDMA stack.
- Integration role: bridges OPA’s extended-LID encoding scheme with generic RDMA address-handle code.
- Risks: the valid-LID rules diverge between IB and OPA, so generic callers can easily make wrong assumptions. Multicast base calculations depend on correct bit-count constants.
- Study notes: the key design point is that one OPA GID slot can encode extended LID information via a special OUI in the interface ID.

## `sources/bpf-next/include/rdma/opa_port_info.h`
- Purpose: packed definition of the OPA `PortInfo` attribute plus its field masks and related constants.
- Important symbols: large set of OPA mode/reason/speed/width constants, `enum port_info_field_masks`, `struct opa_port_states`, `struct opa_port_state_info`, and `struct opa_port_info`.
- Dependencies: `rdma/opa_smi.h`; uses OPA constants like `OPA_MAX_VLS`.
- Integration role: models the on-wire OPA SMA `PortInfo` payload, including bitfield-packed administrative and operational state, capabilities, link parameters, buffers, IP addressing, and neighbor information.
- Risks: this is wire-format code. Packing, bit masks, reserved fields, and endianness must match spec exactly. Many fields are multiplexed inside single bytes/words, so helper misuse can silently corrupt admin state.
- Study notes: pair this file with `iba.h`-style accessors when studying real readers/writers. The raw struct exists, but many members still need mask-based interpretation.

## `sources/bpf-next/include/rdma/opa_smi.h`
- Purpose: OPA subnet-management packet and attribute definitions.
- Important symbols: `struct opa_smp`, OPA SMP data sizes/constants, attribute IDs (`OPA_ATTRIB_ID_*`), `struct opa_node_description`, `struct opa_node_info`, and helpers `opa_get_smp_direction`, `opa_get_smp_data`, `opa_get_smp_data_size`, `opa_get_smp_header_size`.
- Dependencies: `rdma/ib_mad.h` and `rdma/ib_smi.h`; reuses generic SMP direction logic by casting to `struct ib_smp`.
- Integration role: adapts generic subnet-management handling to OPA’s larger/alternate SMP formats, especially directed-route vs LID-routed payload sizing.
- Risks: `struct opa_smp` is packed and transport-class-sensitive; callers must select the correct route union member based on `mgmt_class`.
- Study notes: the DR-vs-LID distinction is the main behavioral fork here. The helper trio at the end is the safe way to abstract that difference.

## `sources/bpf-next/include/rdma/rdma_cm.h`
- Purpose: generic kernel RDMA connection manager API shared by IB, RoCE, and iWARP users.
- Important symbols: `struct rdma_cm_id`, `struct rdma_cm_event`, `struct rdma_route`, `struct rdma_addr`, `struct rdma_conn_param`, `struct rdma_ud_param`, event enum `RDMA_CM_EVENT_*`, and core APIs like `rdma_create_id`, `rdma_bind_addr`, `rdma_resolve_addr`, `rdma_resolve_route`, `rdma_create_qp`, `rdma_connect`, `rdma_listen`, `rdma_accept`, `rdma_reject`, `rdma_disconnect`, multicast helpers, and attribute setters.
- Dependencies: socket/in6 address types, `rdma/ib_addr.h`, `rdma/ib_sa.h`, and `uapi/rdma/rdma_user_cm.h`.
- Integration role: this is the transport-neutral CM surface exposed to kernel consumers. It owns route/path state, drives QP state transitions for associated QPs, and reports async events through `rdma_cm_event_handler`.
- Risks: the event model is asynchronous and stateful; destroying IDs cancels in-flight work, and some callbacks can cause object destruction on non-zero return. Mixing CM-managed QP transitions with manual verbs changes requires care.
- Study notes: understand the lifecycle in phases: create ID, bind/resolve, optionally create QP, connect/listen/accept, then disconnect/destroy. `route.path_rec` is the key IB-specific data carried through the generic layer.

## `sources/bpf-next/include/rdma/rdma_cm_ib.h`
- Purpose: small InfiniBand-specific extension to generic RDMA CM.
- Important symbols: `rdma_set_ib_path` and the constant `RDMA_UDP_QKEY`.
- Dependencies: `rdma/rdma_cm.h`.
- Integration role: gives IB users a manual path-record override path instead of `rdma_resolve_route`, and exposes the well-known global QKey for UDP/multicast use.
- Risks: manually supplying path records bypasses normal route resolution, so correctness shifts to the caller.
- Study notes: this file is intentionally narrow; it marks where generic CM stops and IB-specific routing knowledge begins.

## `sources/bpf-next/include/rdma/rdma_counter.h`
- Purpose: RDMA port/QP counter management API and in-kernel counter object definitions.
- Important symbols: `struct rdma_counter_mode`, `struct rdma_port_counter`, `struct rdma_counter`, and functions for init/release, auto-mode setup, bind/unbind, stat query, counter allocation-by-bind, mode query, and per-counter enable/disable.
- Dependencies: `linux/mutex.h`, `linux/pid_namespace.h`, `rdma/restrack.h`, `rdma/rdma_netlink.h`.
- Integration role: ties per-port counter policy and per-counter objects into the restrack/netlink control plane. `ib_verbs.h` exposes the corresponding driver hooks in `ib_device_ops`.
- Risks: concurrency matters because mode, binding, and stat ownership are mutable. Port-wide auto mode versus explicit counter binding can create policy interactions.
- Study notes: distinguish `rdma_port_counter` as per-port policy/state from `rdma_counter` as an allocated tracked object.

## `sources/bpf-next/include/rdma/rdma_netlink.h`
- Purpose: internal RDMA netlink registration and messaging interface.
- Important symbols: `struct rdma_nl_cbs`, `enum rdma_nl_flags`, `MODULE_ALIAS_RDMA_NETLINK`, registration APIs (`rdma_nl_register`, `rdma_nl_unregister`), message helpers (`ibnl_put_msg`, `ibnl_put_attr`), send helpers (`rdma_nl_unicast`, `rdma_nl_multicast`, etc.), event notifier `rdma_nl_notify_event`, and `struct rdma_link_ops`.
- Dependencies: `linux/netlink.h`, `uapi/rdma/rdma_netlink.h`, and `rdma/ib_verbs.h`.
- Integration role: this is the dispatcher layer for RDMA netlink families and RDMA link plugins. Other RDMA subsystems register command tables or link operations here.
- Risks: callback tables are index-driven, so mismatches between uAPI op numbering and registered tables can break control-plane behavior. Permission enforcement is coarse via `RDMA_NL_ADMIN_PERM`.
- Study notes: the design mirrors generic kernel netlink subsystems: per-client callback tables plus helper routines for message construction and delivery.

## `sources/bpf-next/include/rdma/rdma_vt.h`
- Purpose: core public interface for `rdmavt`, the shared verbs implementation layer used by some software/host drivers.
- Important symbols: `struct rvt_ibport`, `rvt_driver_params`, `rvt_ucontext`, `rvt_pd`, `rvt_ah`, `rvt_mmap_info`, `rvt_wss`, `rvt_driver_provided`, `rvt_dev_info`, plus helper conversions and registration APIs (`rvt_alloc_device`, `rvt_register_device`, etc.).
- Dependencies: Linux locking/list/hash primitives plus `ib_verbs.h`, `ib_mad.h`, and `rdmavt_mr.h`.
- Integration role: `rvt_dev_info` embeds `struct ib_device` first and adds shared RDMA core behavior, resource accounting, QP/CQ/MR infrastructure, port state, and a rich callback table for driver-specific pieces. Low-level drivers populate `dparms`, `driver_f`, and per-port data, then register through rdmavt.
- Risks: this is a split-responsibility framework. Correctness depends on clear ownership between rdmavt generic code and driver callbacks, especially in send scheduling, QP modification, port querying, and user mmap/context paths.
- Study notes: start with `rvt_driver_provided`; it tells you exactly what a hardware-specific client must supply or may override. `rvt_dev_info` then shows the generic state rdmavt owns.

## `sources/bpf-next/include/rdma/rdmavt_cq.h`
- Purpose: rdmavt completion-queue representation and CQ mmap/shared-memory helpers.
- Important symbols: `RVT_CQ_NONE`, `RDMA_READ_UAPI_ATOMIC`, `RDMA_WRITE_UAPI_ATOMIC`, `struct rvt_k_cq_wc`, `struct rvt_cq`, `ibcq_to_rvtcq`, and `rvt_cq_enter`.
- Dependencies: `linux/kthread.h`, `rdma/ib_user_verbs.h`, `rdma/ib_verbs.h`, and `rdma/rvt-abi.h`.
- Integration role: extends `struct ib_cq` with rdmavt-specific queue storage, mmap info, completion tasking, and notification state. The atomic read/write macros show that CQ indices may be shared with userspace.
- Risks: head/tail fields are part of mmap-visible circular buffers, so memory ordering is critical. Incorrect acquire/release use would create user/kernel CQ corruption or lost completions.
- Study notes: focus on how `struct rvt_k_cq_wc` packages indices and `ib_wc` entries into one allocation for mmap exposure.

## `sources/bpf-next/include/rdma/rdmavt_mr.h`
- Purpose: rdmavt memory-region and scatter/gather traversal definitions.
- Important symbols: `struct rvt_seg`, `rvt_segarray`, `rvt_mregion`, `rvt_lkey_table`, `rvt_sge`, `rvt_sge_state`, and helpers like `rvt_put_mr`, `rvt_get_mr`, `rvt_put_ss`, `rvt_get_sge_length`, `rvt_update_sge`, `rvt_skip_sge`.
- Dependencies: `linux/percpu-refcount.h`.
- Integration role: defines the in-memory mapping model behind rdmavt MRs, including segmented backing storage, lkey publication, and per-transfer SGE walking. It is the private MR engine behind rdmavt data movement.
- Risks: refcounting and SGE state progression are hot-path and easy to get wrong. `rvt_update_sge` mixes MR lifetime, segment rollover, and state mutation; invalid `lkey` or map bounds would be serious data-path bugs.
- Study notes: `rvt_sge_state` is the operational state machine; `rvt_mregion` is the backing metadata. Read those together to understand how RDMA reads/writes advance through registered memory.
