## `sources/bpf-next/drivers/infiniband/hw/mlx5/gsi.c`
- Purpose: software wrapper for GSI/QP1 over mlx5 hardware. It owns a hardware receive QP (`rx_qp`), optional per-P_Key/per-LAG transmit UD QPs, and an ordered completion shim so send completions are returned in original WR order.
- Important symbols: `struct mlx5_ib_gsi_wr` stores a shadow CQE/WC plus `completed`; `generate_completions()` drains completed shadow WRs in PI/CI order; `handle_single_completion()` copies HW WC into shadow WC while preserving original `wr_id`; `mlx5_ib_create_gsi()` allocates CQ, outstanding WR ring, and `rx_qp`.
- TX path: `get_tx_qp()` chooses `rx_qp` or a per-index `tx_qps[]`; `mlx5_ib_add_outstanding_wr()` reserves ring slots and installs the CQE callback into `wr->wr_cqe`; `mlx5_ib_gsi_post_send()` silently completes unsupported P_Key/LAG cases via `mlx5_ib_gsi_silent_drop()` instead of hard failing.
- Dependencies/integration: uses RDMA core `ib_create_qp/modify_qp/post_send/post_recv/query_pkey`, device capabilities such as `set_deth_sqpn`, and `mlx5_ib_generate_wc()` to surface completions into the user-visible send CQ. `main.c` schedules `mlx5_ib_gsi_pkey_change()` on P_Key change events.
- Risks: `setup_qp()` jumps to `err_destroy_qp` but only `WARN_ON_ONCE(qp)`; visible code does not destroy the just-created QP on RTS transition failure, so cleanup likely relies on external behavior or this is a leak-prone path. Completion ordering depends on shadow ring correctness under spinlock. Ring full returns `-ENOMEM`, not backpressure.
- Study notes: distinguish `IB_QPT_GSI` from `MLX5_IB_QPT_HW_GSI`; the file is mostly about emulation/policy around QP1, not low-level send WQE construction.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ib_rep.c`
- Purpose: representor-side RDMA device management for eswitch vports, including shared-FDB/LAG cases where one IB device may front multiple representor ports.
- Important symbols: `mlx5_ib_vport_rep_load()` is the main load path; `mlx5_ib_set_vport_rep()` binds a vport representor to an existing IB device port and sets the matching netdev; `mlx5_ib_take_transport()/release_transport()` re-root RDMA transport flow tables across peer eswitches.
- Shared-FDB behavior: calculates composite `num_ports` and `vport_index` across peers, creates a fresh `mlx5_ib_dev` only for the uplink/raw-eth profile case, and otherwise attaches representors to an existing master device. Peer representor registration is replayed via `mlx5_ib_register_peer_vport_reps()`.
- Dependencies/integration: depends on eswitch/lag helpers (`mlx5_eswitch_*`, `mlx5_lag_*`), `raw_eth_profile` and `__mlx5_ib_add/__mlx5_ib_remove` from `main.c`, and auxiliary bus registration via `mlx5r_rep_driver`.
- Risks: indexing logic across peers is subtle and sensitive to `mpesw`/master ordering; transport ownership handoff has rollback but partial registration/unregistration paths remain easy to get wrong. `mlx5_ib_vport_rep_unload()` assumes correct `rep->rep_data[REP_IB].priv` identity and must map back to the right port index in shared-FDB mode.
- Study notes: this file is the bridge between core RDMA device lifetime and switchdev/eswitch topology; `create_flow_rule_vport_sq()` is the per-SQ hook used later by raw packet SQ steering.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ib_rep.h`
- Purpose: small compile-time façade for representor support.
- Important symbols/configuration: exposes `raw_eth_profile`, `mlx5r_rep_init/cleanup()`, `create_flow_rule_vport_sq()`, and `mlx5_ib_get_rep_netdev()`. All are compiled to no-op/`NULL` stubs when `CONFIG_MLX5_ESWITCH` is disabled.
- Dependencies/integration: included by `main.c` and `ib_rep.c`; controls whether representor code participates in driver init and SQ steering.
- Risks: callers must tolerate `NULL`/stub behavior in non-eswitch builds; the header enforces that by returning safe defaults rather than `#ifdef`-splitting callers.
- Study notes: useful as the feature boundary for RDMA representor support.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/ib_virt.c`
- Purpose: SR-IOV VF control surface for RDMA: link-state policy, per-VF counters, and node/port GUID programming.
- Important symbols: `mlx_to_net_policy()` / `net_to_mlx_policy()` translate between mlx5 HCA policy enums and netlink VF link-state values; `mlx5_ib_get_vf_config()` queries HCA vport context; `mlx5_ib_set_vf_link_state()` modifies the HCA vport policy and mirrors it into cached `vfs_ctx`.
- Stats/GUIDs: `mlx5_ib_get_vf_stats()` reads `query_vport_counter_out`; `set_vf_node_guid()` and `set_vf_port_guid()` update both hardware and `mdev->priv.sriov.vfs_ctx`; public dispatchers are `mlx5_ib_set_vf_guid()` and `mlx5_ib_get_vf_guid()`.
- Dependencies/integration: used through the SR-IOV ib_device ops table installed in `main.c` for PFs. Relies on mlx5 core vport context query/modify commands and SR-IOV private VF context cache.
- Risks: visible code does not validate `vf` bounds; it assumes RDMA core/callers provide a valid VF index. Cached `vfs_ctx` updates happen only on successful firmware operations, so stale cache is possible if other agents mutate state out of band.
- Study notes: this file is HCA-vport based, not MAD-based; it is the virtualization control counterpart to port/query logic in `main.c` and `mad.c`.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/macsec.c`
- Purpose: RoCE-over-MACsec support, mainly tracking GID/IP mappings on offloaded MACsec netdevices and creating/removing MACsec steering rules.
- Important symbols: `struct mlx5_reserved_gids` tracks ambiguous physical-vs-MACsec GID mappings per port index; `struct mlx5_macsec_device` owns per-MACsec-netdev lists of remembered RoCE GIDs and tx/rx rule handles; `get_macsec_device()` is the internal allocator/lookup.
- GID flow: `mlx5r_add_gid_macsec_operations()` intercepts RoCEv2 GID adds, checks MACsec offload, optionally reserves a conflicting physical GID by clearing it with `set_roce_addr(..., NULL, ...)`, installs MACsec steering rules, and records the GID/IP. `mlx5r_del_gid_macsec_operations()` reverses that and restores any reserved physical GID.
- Event flow: `macsec_event()` handles SA add/delete notifications from `mdev->macsec_nh`; SA add replays remembered RoCE GIDs through `mlx5_macsec_add_roce_sa_rules()`, SA delete removes corresponding SA rules. `mlx5r_macsec_init_gids_and_devlist()` allocates `reserved_gids` arrays per port.
- Dependencies/integration: tied into `main.c` via `mlx5r_macsec_init_gids_and_devlist()`, `mlx5r_macsec_event_register()`, and the GID add/del hooks inside `mlx5_ib_add_gid()` / `mlx5_ib_del_gid()`. Depends on net/macsec helpers, RDMA GID cache helpers, and mlx5 MACsec flow-rule APIs.
- Risks: ambiguity handling is subtle; incorrect restore ordering could leave physical GIDs suppressed. `get_macsec_device()` allocates on lookup, so delete paths assume a device record exists and use `WARN_ON`. Cleanup is conditional on all three lists being empty, so stale rule bookkeeping can leak the device wrapper.
- Study notes: this is not generic MACsec support; it specifically patches RoCE GID programming so MACsec-offloaded netdevices get matching steering state.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/macsec.h`
- Purpose: public compile-time interface for the MACsec/RoCE hooks.
- Important symbols/configuration: declares the GID add/delete helpers, init/dealloc of reserved GID state, and event register/unregister functions. Under `CONFIG_MLX5_MACSEC=n`, all entry points become trivial inline no-ops.
- Dependencies/integration: included by `mlx5_ib.h` and used from `main.c`, which means MACsec support is injected centrally into device init and GID callbacks without spreading `#ifdef`s through call sites.
- Risks: callers must not rely on side effects when the feature is disabled; the stubbed interface intentionally collapses behavior to success/no-op.
- Study notes: this header marks MACsec as an optional extension layered onto normal RoCE GID management.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/mad.c`
- Purpose: MAD processing and MAD-based device/port querying for InfiniBand and SMI-capable configurations, including PMA counter emulation.
- Important symbols: `mlx5_MAD_IFC()` is the central MAD transport wrapper around `mlx5_cmd_mad_ifc()` with SMI permission checks and MKey/BKey ignore bits; `mlx5_ib_process_mad()` filters supported management classes/methods and routes PMA GETs to `process_pma_cmd()`.
- Counter handling: `process_pma_cmd()` synthesizes PMA class responses using either `mlx5_core_query_vport_counter()` or PPCNT register reads; `pma_cnt_assign()`, `pma_cnt_ext_assign()`, and `pma_cnt_ext_assign_ppcnt()` map firmware counter layouts into IB PMA structures.
- Query helpers: the `mlx5_query_mad_ifc_*` family reads node info, node desc, system image GUID, vendor ID, PKey table, GIDs, and port attributes through MAD IFC. `mlx5_query_ext_port_caps()` prefetches extended port info support into `dev->port_caps`.
- Dependencies/integration: `main.c` selects MAD access for IB devices without `ib_virt`; port/device query paths call these helpers based on `mlx5_get_vport_access_method()`. Relies on `cmd.h` and rdma MAD/SMI/PMA definitions.
- Risks: many fields are extracted via hard-coded offsets into MAD payloads, so ABI/layout mistakes would be severe. PMA logic has multiple fallback paths for native vs multiport vs SMI devices. `out_mad_size`/`out_mad_pkey_index` are accepted by the top-level API but not used in visible code.
- Study notes: read this alongside `main.c`’s vport access-method selector; it explains why some queries go through MAD, HCA vport commands, or NIC vport commands.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/main.c`
- Purpose: primary mlx5 RDMA driver implementation and lifecycle orchestration. It wires ib_device ops, port/query behavior, uverbs/ucontext/mmap support, event handling, multiport/LAG/representor integration, and staged device bring-up/teardown.
- Important symbols/configuration: `mlx5_ib_dev_ops` is the main ib_device ops table; `pf_profile`, `raw_eth_profile`, and `plane_profile` define staged init/cleanup sequences (`MLX5_IB_STAGE_*`); module init registers auxiliary drivers for `.rdma`, `.multiport`, and representors. Feature switches come from firmware caps and Kconfig gates such as ODP, eswitch, MACsec, and user access.
- Core integration points: `mlx5_get_vport_access_method()` selects MAD vs HCA-vport vs NIC-vport behavior; `mlx5_ib_query_device()/query_port()/query_pkey()/query_gid()` surface firmware capabilities to RDMA core; `mlx5_ib_add_gid()/del_gid()` program RoCE GIDs and chain into MACsec hooks; `mlx5_ib_alloc_ucontext()` manages DEVX UID, UAR/BFREG accounting, transport domains, and user response ABI.
- Networking/topology logic: includes representor/raw-eth support, RoCE enable/disable, LAG handling, multiport affiliation/unaffiliation, netdev tracking, and speed/link-state propagation via notifiers. `mlx5_ib_get_native_port_mdev()` / `mlx5_ib_put_native_port_mdev()` are key helpers for multiport indirection and refcounting.
- User ABI/binary-tooling relevance: implements mmap command decoding, dynamic/static UAR mapping, VAR/UAR object uverbs, query-context response shaping, and optional caps blocks (`tso_caps`, `rss_caps`, `packet_pacing_caps`, `cqe_comp_caps`, `reg_c0`, etc.). The exact `response_length` growth pattern matters for userspace compatibility.
- Risks: file is concurrency-heavy and cross-cuts workqueues, notifiers, mutexes, spinlocks, xarrays, and staged cleanup. Error unwinds are deep; some helper paths return generic `-ENOMEM` from `__mlx5_ib_add()` even when the real stage error differed. Multiport/LAG state transitions and user mmap/UAR lifetime are especially fragile.
- Study notes: best entry points are `mlx5r_probe()`, `__mlx5_ib_add()`, `mlx5_ib_stage_*`, `mlx5_ib_query_device()`, and `mlx5_ib_alloc_ucontext()`. This file is the control plane; lower-level QP/CQ/MR mechanics live in the other mlx5 IB sources.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/mem.c`
- Purpose: small memory-registration helpers for building PAS arrays and selecting representable page sizes/page offsets for firmware mailbox formats.
- Important symbols: `mlx5_ib_populate_pas()` emits big-endian DMA addresses plus access flags using `rdma_umem_for_each_dma_block`; `__mlx5_umem_find_best_quantized_pgoff()` finds the largest usable page size whose quantized page offset fits a limited-width mailbox field.
- Dependencies/integration: used by MR/QP/CQ/WQ creation code via the macros declared in `mlx5_ib.h`; depends on `ib_umem_find_best_pgoff()`, `ib_umem_dma_offset()`, and RDMA block iterators.
- Risks: correctness depends on hardware field sizing and `scale`; if the chosen page size falls out of `pgsz_bitmap` after downshifting, the helper returns 0. Quantization logic is easy to misuse if callers pass the wrong bitmask/scale semantics.
- Study notes: pair this with the quantized-page-offset macros in `mlx5_ib.h`; this file is pure utility but important for command ABI correctness.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/mlx5_ib.h`
- Purpose: central private header for mlx5 IB/RDMA, defining the driver’s private object model, feature flags, stage/profile machinery, helper macros, and cross-file prototypes.
- Important symbols: core structs `mlx5_ib_dev`, `mlx5_ib_qp`, `mlx5_ib_cq`, `mlx5_ib_srq`, `mlx5_ib_mr`, `mlx5_ib_ucontext`, `mlx5_ib_port`, `mlx5_ib_resources`; GSI support types; mmap command/type enums; staged init enums `MLX5_IB_STAGE_*`; profile descriptors `struct mlx5_ib_profile`.
- Configuration/ABI relevance: many inline helpers encode user/kernel ABI behavior, including CQ flag validation, user index validation, UAR-per-page logic, ODP stubs under `CONFIG_INFINIBAND_ON_DEMAND_PAGING`, MACsec stubs via `macsec.h`, and representor/raw-eth exposure through included headers.
- Dependencies/integration: this header ties together `srq.h`, `qp.h`, `macsec.h`, RDMA core headers, and mlx5 core headers. Most `.c` files in this subset use it as the shared state contract.
- Risks: structure layout is extensive and highly shared; changes ripple across many translation units and user-visible behavior. Several inline helpers bake in assumptions about capabilities, page sizes, and LAG behavior, so subtle header edits can cause broad regressions.
- Study notes: for repository study, this is the map of the subsystem. Read `mlx5_ib_dev`, `mlx5_ib_qp`, `mlx5_ib_gsi_qp`, `mlx5_ib_port`, and the stage/profile enums first, then map each `.c` file back to the fields and prototypes it owns.
