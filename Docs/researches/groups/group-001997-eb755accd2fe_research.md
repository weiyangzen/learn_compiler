## `sources/bpf-next/drivers/infiniband/hw/mlx4/qp.c`
Purpose: core mlx4 InfiniBand QP/WQ implementation. It owns QP/WQ creation, destruction, modify/query, send/recv posting, RSS QP setup, special QP handling (SMI/GSI/proxy/tunnel), drain flows, and async event delivery.

- Important symbols: `mlx4_ib_create_qp()`, `mlx4_ib_destroy_qp()`, `mlx4_ib_modify_qp()`, `mlx4_ib_query_qp()`, `mlx4_ib_post_send()`, `mlx4_ib_post_recv()`, `mlx4_ib_create_wq()/modify_wq()/destroy_wq()`, `create_qp_common()`, `create_rq()`, `__mlx4_ib_modify_qp()`, `bringup_rss_rwqs()`, `mlx4_ib_qp_event_init()/cleanup()`.
- Configuration/constants: QP state mappings (`to_mlx4_state()`, `to_ib_qp_state()`), opcode translation table `mlx4_ib_opcode[]`, queue sizing helpers (`set_rq_size`, `set_kernel_sq_size`, `set_user_sq_size`), special queue constants like `MLX4_IB_DEFAULT_SCHED_QUEUE`, `MLX4_IB_MIN_SQ_STRIDE`, `MLX4_RAW_QP_MTU`.
- Dependencies: heavy use of RDMA core types/APIs (`ib_qp`, `ib_wq`, `ib_udata`, AH/GID helpers), mlx4 core resource management (`mlx4_qp_*`, `mlx4_mtt_*`, `mlx4_buf_*`, `mlx4_counter_*`, `mlx4_register_mac/vlan`), DMA/user-memory handling (`ib_umem_get`, doorbells, MTTs), kernel workqueues and locking.
- Integration role: this is the main bridge between RDMA verbs semantics and mlx4 hardware QP context/WQE layout. It also ties QPs to CQs, reset-flow recovery lists, RoCE GID/MAC/VLAN state, RSS receive WQs, and SR-IOV proxy/tunnel behavior.
- Risks: very unwind-heavy resource paths; subtle CQ lock ordering via `mlx4_ib_lock_cqs()`; many hardware-visible memory barriers around WQE construction; user ABI preservation comments in sizing code; special-QP branches are easy regression points; MAC/VLAN candidate commit/rollback logic is stateful and error-prone.
- Study notes: read in layers: sizing/allocation, state machine translation, address-path programming, send/recv WQE building, then RSS/WQ and SR-IOV special cases. Pay attention to where kernel QPs differ from userspace QPs and where “logic state” vs “HW state” diverges for WQs.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/srq.c`
Purpose: mlx4 shared receive queue implementation covering SRQ creation, arming/query, destruction, and posting receive WRs.

- Important symbols: `mlx4_ib_create_srq()`, `mlx4_ib_modify_srq()`, `mlx4_ib_query_srq()`, `mlx4_ib_destroy_srq()`, `mlx4_ib_post_srq_recv()`, `mlx4_ib_free_srq_wqe()`, `mlx4_ib_srq_event()`.
- Configuration/details: only `IB_SRQT_BASIC` and `IB_SRQT_XRC` are accepted; SRQ ring size is rounded to power-of-two and one extra slot is reserved; descriptor size is `max(32, roundup_pow_of_two(next_seg + sges))`.
- Dependencies: mlx4 SRQ core (`mlx4_srq_alloc/free/query/arm`), doorbell and MTT helpers, optional userspace memory registration via `ib_umem_get`, RDMA event delivery.
- Integration role: provides receive-buffer sharing for multiple QPs/XRC endpoints and exports an RDMA-core-facing SRQ object backed by mlx4 ring descriptors.
- Risks: kernel and user paths diverge significantly; posting path depends on head/tail free-list discipline and does not resize; internal error state short-circuits posting; cleanup must match whether `umem` or kernel buffer was used.
- Study notes: the kernel path initializes a linked free-list inside WQEs using `next_wqe_index`; post path consumes that free-list and advances `wqe_ctr` for the hardware doorbell.

## `sources/bpf-next/drivers/infiniband/hw/mlx4/sysfs.c`
Purpose: sysfs surface for mlx4 IB SR-IOV/virtualization state: admin alias GUIDs, operational GIDs, pkeys, multicast group entries, and per-slave virtual pkey/GID mapping controls.

- Important symbols: `mlx4_ib_device_register_sysfs()`, `mlx4_ib_device_unregister_sysfs()`, `add_port_entries()`, `register_pkey_tree()`, `add_port()`, GUID handlers `show_admin_alias_guid()/store_admin_alias_guid()`, pkey remap handlers `show_port_pkey()/store_port_pkey()`.
- Configuration/details: only master functions expose most of this tree; VF SMI sysfs entries are suppressed on Ethernet ports and for master; directory layout is `iov/ports/<port>/{admin_guids,gids,pkeys,mcgs}` plus per-slave pkey trees.
- Dependencies: kobject/sysfs APIs, mlx4 SR-IOV helpers (`mlx4_get/set_admin_guid`, `mlx4_vf_*`, `mlx4_sync_pkey_table`, `mlx4_gen_pkey_eqe`), IB query helpers for gid/pkey/port.
- Integration role: management/control-plane glue, not datapath. It lets administrators inspect and override virtualization-related addressing and partitioning state that the driver/hardware consume elsewhere.
- Risks: manual kobject lifetime handling is complex and visibly repetitive; multiple error paths use repeated `kobject_put()` calls, so refcount correctness is a key review point; input parsing uses `sscanf` and accepts raw numeric strings with minimal validation.
- Study notes: separate the two trees mentally: alias-guid tree under physical ports, and pkey/gid remap tree per slave VF/PF. The latter is tightly tied to SR-IOV policy propagation.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/Kconfig`
Purpose: build-time toggle for the mlx5 RDMA driver.

- Important symbol: `CONFIG_MLX5_INFINIBAND`.
- Configuration/details: tristate; depends on `NETDEVICES && ETHERNET && PCI && MLX5_CORE`.
- Dependencies: requires mlx5 core and a PCI Ethernet-capable kernel configuration.
- Integration role: gates compilation of the `drivers/infiniband/hw/mlx5` subtree and the resulting `mlx5_ib` module/object.
- Risks: help text is narrow relative to modern mlx5 use cases, but the actual dependency gate is straightforward.
- Study notes: this is the top-level entry point for whether any of the mlx5 RDMA objects in the following files are built.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/Makefile`
Purpose: object composition for the `mlx5_ib` driver.

- Important symbols: `obj-$(CONFIG_MLX5_INFINIBAND) += mlx5_ib.o`, and the `mlx5_ib-y` object list.
- Configuration/details: optional object inclusion is capability/config-driven: `odp.o` for ODP, `ib_rep.o` for eswitch, `devx.o/qos.o/std_types.o` for user access, `macsec.o` for MACsec.
- Dependencies: directly tied to Kconfig symbols like `CONFIG_INFINIBAND_ON_DEMAND_PAGING`, `CONFIG_MLX5_ESWITCH`, `CONFIG_INFINIBAND_USER_ACCESS`, `CONFIG_MLX5_MACSEC`.
- Integration role: documents the module’s internal partitioning; notably `qp.o`, `srq.o`, `wr.o`, `counters.o`, `cong.o`, `ah.o`, `cmd.o` are all separate compilation units.
- Risks: conditional object composition means behavior varies materially by kernel config.
- Study notes: use this as the map of mlx5 IB subsystems before reading implementation files.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ah.c`
Purpose: mlx5 address-handle creation/query logic, including RoCE-specific UDP source-port and DMAC programming.

- Important symbols: `mlx5_ib_create_ah()`, `mlx5_ib_query_ah()`, internal `create_ib_ah()`, `mlx5_ah_get_udp_sport()`.
- Configuration/details: RoCE AHs require GRH; userspace RoCE creation returns a response containing `dmac`; for RoCEv2 with flow label, UDP source port may be derived from flow label, otherwise device minimum is used.
- Dependencies: RDMA AH helpers (`rdma_ah_*`), GID type inspection, mlx5 RoCE helpers like `mlx5_get_roce_udp_sport_min()` and `mlx5r_ib_rate()`.
- Integration role: converts generic RDMA AH attributes into mlx5 AV fields used later by send/WQE logic and query paths.
- Risks: AH behavior depends on GID type and transport; RoCE and InfiniBand paths diverge in field meaning; query reconstructs only what is stored in the AV, not necessarily all original user intent.
- Study notes: watch the encoding of `grh_gid_fl`, `stat_rate_sl`, and RoCE-only fields (`rmac`, `udp_sport`, ECN bit in `tclass`).

## `sources/bpf-next/drivers/infiniband/hw/mlx5/cmd.c`
Purpose: thin wrappers around mlx5 firmware command mailbox operations needed by the RDMA driver.

- Important symbols: `mlx5r_cmd_query_special_mkeys()`, `mlx5_cmd_query_cong_params()`, `mlx5_cmd_destroy_tir/tis/rqt()`, transport-domain alloc/dealloc, `mlx5_cmd_attach_mcg()/detach_mcg()`, `mlx5_cmd_xrcd_alloc()/dealloc()`, `mlx5_cmd_mad_ifc()`, `mlx5_cmd_uar_alloc()/dealloc()`, `mlx5_cmd_query_vuid()`.
- Configuration/details: many commands take `uid`, reflecting shared-resource or per-vHCA scoping; special mkeys are capability-gated and cached in `dev->mkeys`.
- Dependencies: mlx5 command macros/types (`MLX5_SET/GET/ADDR_OF`, `MLX5_ST_SZ_*`), core command executors (`mlx5_cmd_exec_in/out/inout`), RDMA types for multicast GIDs and MAD payloads.
- Integration role: centralizes firmware command formatting so higher-level mlx5 IB code can manipulate hardware objects without open-coding mailbox layouts.
- Risks: mailbox structs are ABI-sensitive; incorrect field selection or UID use breaks hardware object ownership; `mlx5_cmd_mad_ifc()` allocates request/response buffers dynamically and branches on SMI vs native port numbering.
- Study notes: these helpers are intentionally small; most logic is choosing command opcode and packing fields. `query_special_mkeys` and `mad_ifc` are the most behaviorful pieces here.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/cmd.h`
Purpose: public internal header for mlx5 IB command wrappers.

- Important symbols: declarations for all command helpers in `cmd.c`.
- Dependencies: includes `mlx5_ib.h`, kernel core headers, and `linux/mlx5/driver.h`.
- Integration role: narrow API boundary between firmware-command helpers and the rest of the mlx5 IB driver.
- Risks: no inline logic here, but signature drift between this header and `cmd.c` would immediately break callers.
- Study notes: useful as an index of which firmware commands the mlx5 IB layer relies on directly.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/cong.c`
Purpose: debugfs-based congestion-control parameter inspection and modification for RoCE congestion settings.

- Important symbols: `mlx5_ib_init_cong_debugfs()`, `mlx5_ib_cleanup_cong_debugfs()`, `mlx5_ib_get_cc_params()`, `mlx5_ib_set_cc_params()`, `mlx5_ib_param_to_node()`, `mlx5_get_cc_param_val()`, `mlx5_ib_set_cc_param_mask_val()`.
- Configuration/details: parameters are split across three node types (`RP`, `NP`, `GENERAL`); file names come from `mlx5_ib_dbg_cc_name[]`; debugfs is only created when `cc_query_allowed` and `cc_modify_allowed` are supported, with extra gating for `roce_cc_general`.
- Dependencies: debugfs, firmware congestion query/modify commands via `cmd.h`, mlx5 capability checks, native-port resolution for lag/port affiliation.
- Integration role: operator/debug tooling, not fast path. It exposes live CC knobs to userspace for inspection/tuning without adding generic netlink or sysfs ABI.
- Risks: raw debugfs writes accept integer text with minimal semantic validation; field-select masks must match firmware layout exactly; port numbering is zero-based in local storage but translated to 1-based when talking to hardware.
- Study notes: the main logic is mapping a debugfs file index to a congestion mailbox field and the correct `field_select` mask.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/counters.c`
Purpose: mlx5 RDMA counters subsystem. It allocates/query hardware q_counters, congestion/ext counters, optional per-operation flow counters, and RDMA-core counter objects, including per-QP binding.

- Important symbols: `mlx5_ib_counters_init()/cleanup()`, `mlx5_ib_get_hw_stats()`, `mlx5_ib_counter_bind_qp()/unbind_qp()/dealloc()`, `mlx5_ib_modify_stat()`, `mlx5_ib_flow_counters_set_data()`, `mlx5_ib_get_counters_id()`, `mlx5r_is_opfc_shared_and_in_use()`.
- Configuration/details: counter sets are assembled dynamically from capability bits such as `out_of_seq_cnt`, `retransmission_q_counters`, `enhanced_error_q_counters`, `roce_accl`, `cc_query_allowed`, `rx_icrc_encapsulated_counter`, and flow-table support for opcode matching. Switchdev/vport mode materially changes which counters are exposed.
- Dependencies: RDMA core stats/counter APIs, mlx5 firmware q_counter commands, mlx5 flow counters (`mlx5_fc_*`), eswitch/vport helpers, flow-steering helpers from `ib_rep.h`/`qp.h`.
- Integration role: exports both standard device/port stats and programmable counters bound to QPs/flows. It is the accounting bridge across RDMA core, mlx5 q_counter hardware, and flow-steering-based op counters.
- Risks: many mode combinations: normal vs switchdev vs representor, port vs device, q_counter vs flow counter vs op counter. Shared flow-counter reuse for packet/byte pairs is subtle. Description/index data copied from userspace for flow counters needs consistent lifetime and bounds handling.
- Study notes: read in three slices: static counter catalog construction, hardware stats query path, then RDMA counter object lifecycle/binding. `get_counters()` is the key port-mode selector.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/counters.h`
Purpose: declarations for the mlx5 counters subsystem.

- Important symbols: `mlx5_ib_counters_init()`, `mlx5_ib_counters_cleanup()`, `mlx5_ib_counters_clear_description()`, `mlx5_ib_flow_counters_set_data()`, `mlx5_ib_get_counters_id()`, `mlx5r_is_opfc_shared_and_in_use()`.
- Dependencies: includes `mlx5_ib.h`.
- Integration role: exposes the counters API to the rest of the mlx5 IB driver, especially QP/flow-steering code that needs counter IDs or shared-op-counter checks.
- Risks: small surface, but it encodes cross-module contracts for counter ownership and shared flow-counter reuse.
- Study notes: pair this header with `counters.c`; the exported functions reflect the subsystem’s main external touchpoints: init/cleanup, flow-counter description management, and QP-facing counter lookup/binding support.
