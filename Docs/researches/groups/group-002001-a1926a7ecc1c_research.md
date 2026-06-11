## `sources/bpf-next/drivers/infiniband/hw/mlx5/qp.c`
- Purpose: main mlx5 IB QP/WQ implementation. It owns QP creation/destruction, state transitions, user/kernel queue memory setup, raw-packet split SQ/RQ/TIS/TIR handling, DCI/DCT/XRC special cases, event delivery, query/modify flows, receive-WQ creation, RWQ indirection tables, drain helpers, and counter binding.
- Important symbols/configuration: `mlx5_ib_create_qp()`, `mlx5_ib_destroy_qp()`, `mlx5_ib_modify_qp()`, `mlx5_ib_query_qp()` are the public entry points. Internal constructors split by flow: `create_user_qp()`, `create_kernel_qp()`, `create_dci()`, `create_dct()`, `create_xrc_tgt_qp()`, `create_raw_packet_qp()`. Queue sizing is centralized in `set_rq_size()`, `calc_sq_size()`, `calc_send_wqe()`, `sq_overhead()`. QP event dispatch uses `mlx5_ib_qp_event()`, ordered workqueue `mlx5_ib_qp_event_wq`, and `mlx5_ib_handle_qp_event()`. Raw-packet transitions are handled outside the generic QP command path by `modify_raw_packet_qp()` and its SQ/RQ helpers. Vendor/user flags are parsed by `process_vendor_flags()` and verbs create flags by `process_create_flags()`.
- Dependencies: heavy use of core mlx5 command helpers/macros (`MLX5_SET/GET/ADDR_OF`, `mlx5_qpc_create_qp`, `mlx5_core_qp_modify`, tracked SQ/RQ helpers), RDMA core objects (`ib_qp`, `ib_cq`, `ib_umem`, `ib_udata`, `rdma_counter`), device capability gates (`MLX5_CAP_*`), and other local modules such as `umr.h`, `wr.h`, `cmd.h`, `counters.h`, and `qp.h`.
- Integration role: this is the bridge from RDMA verbs/uAPI semantics to mlx5 firmware objects. It also maintains reset-flow bookkeeping by linking QPs into device/CQ lists under `reset_flow_resource_lock`, and it coordinates raw Ethernet offloads, timestamp modes, LAG TX affinity, BFREG/UAR allocation, and user doorbell/umem mapping.
- Risks: many capability-conditioned branches and split object lifetimes make cleanup/error paths delicate; raw packet QPs are especially easy to mishandle because state is distributed across SQ/RQ/TIR/TIS instead of one QPC. User buffer sizing and wraparound WQE readers rely on exact shifts/counts. Rate-limit updates and counter binding are state-sensitive. Lock ordering between QP mutex, CQ locks, reset-flow lock, and async event refs is critical.
- Study notes: read along three axes: create flow (`mlx5_ib_create_qp` -> `create_qp` -> specific constructor), modify flow (`mlx5_ib_modify_qp` -> `__mlx5_ib_modify_qp` / raw-packet path), and teardown flow (`destroy_qp_common`). For raw packet support, track `raw_packet_qp_copy_info()`, `create_raw_packet_qp_*()`, `modify_raw_packet_qp()`, and query-state helpers as a separate subsystem.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/qp.h`
- Purpose: local interface for QP-table/resource-management code and core QP/DCT/SQ/RQ helpers used by `qp.c` and related modules.
- Important symbols/configuration: `struct mlx5_qp_table` combines EQ notifier state, `xarray dct_xa`, radix-tree tracking, and a spinlock. Prototypes expose lifecycle operations for QP/DCT resources, tracked SQ/RQ creation/destruction, resource refcounting (`mlx5_core_res_hold/put`), delay-drop configuration, XRCD allocation, QP counters, QP event workqueue init/cleanup, and rate conversion.
- Dependencies: depends on `struct mlx5_ib_dev`, `mlx5_core_qp`, `mlx5_core_dct`, and common resource types from the broader mlx5 IB driver.
- Integration role: this header is the narrow contract between verbs-facing QP code and lower-level qpc/resource tracking in `qpc.c`.
- Risks: small API surface but it encodes ownership rules indirectly; callers must understand which helpers create tracked resources versus plain firmware objects.
- Study notes: use this as the map for what `qpc.c` owns versus what `qp.c` assembles.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/qpc.c`
- Purpose: lower-level QP/DCT/SQ/RQ command and resource-tracking layer. It registers EQ notifiers, tracks live resources in radix-tree/xarray tables, converts mlx5 command mailboxes, and serializes destruction against async events.
- Important symbols/configuration: `mlx5_init_qp_table()`/`mlx5_cleanup_qp_table()` install notifier handling. `create_resource_common()`, `destroy_resource_common()`, `modify_resource_common_state()`, `mlx5_get_rsc()`, `mlx5_core_put_rsc()` implement refcounted lifetime for QP/SQ/RQ event targets. `mlx5_qpc_create_qp()`, `mlx5_core_qp_modify()`, `mlx5_core_destroy_qp()`, `mlx5_core_create_rq_tracked()`, `mlx5_core_destroy_rq_tracked()`, `mlx5_core_create_sq_tracked()`, `mlx5_core_destroy_sq_tracked()` wrap firmware commands and tracking. DCTs are separate via `dct_xa`, `mlx5_core_create_dct()`, `mlx5_core_destroy_dct()`, and drain completion handling.
- Dependencies: mlx5 firmware command API (`mlx5_cmd_exec*`, `mlx5_cmd_do`), event queue notifications, debugfs/debug hooks, radix tree/xarray, and the `qp.h` API surface.
- Integration role: this file is the resource-control backend for `qp.c`; it ensures events cannot race with destruction by invalidating/deleting tracked entries only after firmware teardown succeeds.
- Risks: resource lifetime is subtle. `destroy_rq_tracked()` explicitly supports retry after failed FW destroy, while SQ destroy currently does not return an error. DCT and SRQ-like xarray patterns rely on `XA_ZERO_ENTRY` to avoid reusing IDs during concurrent recreate; readers should verify every destroy path preserves that pattern.
- Study notes: understand notifier flow first (`rsc_event_notifier()`), then the tracked create/destroy wrappers. The mailbox builder in `modify_qp_mbox_alloc()` is the key abstraction for generic QP modify.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/restrack.c`
- Purpose: RDMA restrack integration for mlx5, exposing raw firmware dumps and mlx5-specific metadata/statistics through netlink.
- Important symbols/configuration: `dump_rsc()` iterates `mlx5_rsc_dump_next()` into a bounded `MAX_DUMP_SIZE` buffer. `fill_res_*_raw()` export raw CQ/MR/QP PRM dumps. `fill_res_mr_entry()` and `fill_stat_mr_entry()` add ODP-specific metadata and counters. `fill_res_qp_entry()` labels driver QP subtypes like `REG_UMR`, `DCT`, and `DCI`. `restrack_ops` is installed by `mlx5_ib_restrack_init()`.
- Dependencies: RDMA restrack/netlink helpers, mlx5 resource dump API, and mlx5 IB type conversions (`to_mmr`, `to_mqp`, `to_mcq`).
- Integration role: diagnostic/observability layer only; no control-path logic, but it exposes internal resource state to tooling.
- Risks: raw dump size is capped at 1024 bytes; larger firmware dump sequences fail. ODP stats/reporting only applies when access flags indicate ODP.
- Study notes: useful when correlating driver-visible objects with firmware raw dumps during debugging.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/restrack.h`
- Purpose: minimal header declaring restrack initialization.
- Important symbols/configuration: `mlx5_ib_restrack_init(struct mlx5_ib_dev *dev)`.
- Dependencies: includes `mlx5_ib.h` for device type visibility.
- Integration role: lets the main driver enable restrack hooks without exposing internals.
- Risks: none visible beyond standard init-order concerns.
- Study notes: purely declarative.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/srq.c`
- Purpose: verbs-facing SRQ implementation, covering user/kernel SRQ allocation, creation/destruction, query/modify, post-recv, and SRQ event translation.
- Important symbols/configuration: `mlx5_ib_create_srq()`, `mlx5_ib_modify_srq()`, `mlx5_ib_query_srq()`, `mlx5_ib_destroy_srq()`, `mlx5_ib_post_srq_recv()`. User and kernel setup are split in `create_srq_user()` / `create_srq_kernel()`. WQE layout is derived from `max_wr`/`max_sge`, rounded to power-of-two descriptor sizes. Posting receive WRs uses a linked free-list in the WQE `next` segment plus a doorbell counter in `srq->db`.
- Dependencies: `mlx5_cmd_*_srq` helpers from `srq_cmd.c`, ib_umem/user verbs, doorbell mapping/allocation, fragmented buffer helpers, and mlx5 event types.
- Integration role: converts generic SRQ verbs requests into `mlx5_core_srq` objects and local bookkeeping arrays (`wrid`, free-list, WQE counter).
- Risks: queue math is easy to get wrong; free-list corruption would break receive posting. User setup depends on valid umem and doorbell mapping. Tag-matching SRQ creation has extra capability checks and topology-specific fields.
- Study notes: pair this file with `srq_cmd.c`: this file owns software-visible queue bookkeeping, while `srq_cmd.c` owns firmware object encoding.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/srq.h`
- Purpose: SRQ core types and command interface shared by SRQ implementation files.
- Important symbols/configuration: SRQ flags (`MLX5_SRQ_FLAG_ERR`, `MLX5_SRQ_FLAG_WQ_SIG`, `MLX5_SRQ_FLAG_RNDV`), `struct mlx5_srq_attr` command payload description, `struct mlx5_core_srq` tracked SRQ resource with event callback and common refcount header, `struct mlx5_srq_table` notifier/xarray storage, and command prototypes (`mlx5_cmd_create_srq`, `mlx5_cmd_destroy_srq`, `mlx5_cmd_query_srq`, `mlx5_cmd_arm_srq`, `mlx5_cmd_get_srq`).
- Dependencies: `mlx5_ib.h`, ib_umem, common resource infrastructure.
- Integration role: shared contract between verbs-facing SRQ code and firmware-command backend.
- Risks: `mlx5_srq_attr` mixes software-only and firmware-derived fields; callers must initialize the right subset for each SRQ type.
- Study notes: the `common` member being first in `mlx5_core_srq` mirrors the QP resource-tracking pattern.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/srq_cmd.c`
- Purpose: firmware command backend for SRQ/XRC SRQ/XRQ/RMP objects, plus SRQ table event tracking.
- Important symbols/configuration: command builders are split by hardware mode and SRQ type: `create_srq_cmd()`, `create_xrc_srq_cmd()`, `create_rmp_cmd()`, `create_xrq_cmd()` and paired destroy/query/arm helpers. `create_srq_split()` chooses legacy SRQ commands when `!dev->mdev->issi`, otherwise uses XSRQ/XRQ/RMP objects based on `srq->common.res`. `mlx5_cmd_create_srq()` stores created objects in `srq_table.array` with refcount/completion init. `srq_event_notifier()` translates EQ events to SRQ callbacks with refcount protection.
- Dependencies: mlx5 command API/macros, ib_umem PAS population, xarray/notifier infrastructure, and `qp.h` only for `mlx5_core_res_put`.
- Integration role: this is the SRQ equivalent of `qpc.c`, isolating firmware mailbox encoding and event-safe lifetime from higher-level verbs code.
- Risks: there are several object encodings with subtly different fields (`srqc`, `xrc_srqc`, `rmpc`, `xrqc`); bugs here can be type-specific. Destroy uses `XA_ZERO_ENTRY` to prevent ID reuse races, mirroring DCT handling.
- Study notes: start with `mlx5_cmd_create_srq()` and follow the `in->type` / `dev->mdev->issi` dispatch tree.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/std_types.c`
- Purpose: mlx5-specific uverbs named ioctl definitions for standard object queries, currently PD query, device port query, and Data Direct sysfs path lookup.
- Important symbols/configuration: `UVERBS_HANDLER(MLX5_IB_METHOD_PD_QUERY)` returns `pdn`. `UVERBS_HANDLER(MLX5_IB_METHOD_QUERY_PORT)` fills `mlx5_ib_uapi_query_port` with switchdev/multiport metadata via `fill_switchdev_info()`, `fill_multiport_info()`, `fill_vport_icm_addr()`, and `fill_vport_vhca_id()`. `UVERBS_HANDLER(MLX5_IB_METHOD_GET_DATA_DIRECT_SYSFS_PATH)` exposes the sysfs path for the attached Data Direct device. The `DECLARE_UVERBS_NAMED_METHOD` / `ADD_UVERBS_METHODS` blocks register the ABI surface; `mlx5_ib_std_types_defs[]` chains it into the object tree.
- Dependencies: uverbs named-ioctl framework, mlx5 eswitch/vport APIs, and the Data Direct subsystem.
- Integration role: user ABI glue. It exports mlx5-specific metadata not present in generic verbs.
- Risks: output fields are capability/mode dependent; callers must inspect returned flags. Switchdev and multiport code paths are distinct and can return `-EOPNOTSUPP`/`-EINVAL` if environment assumptions do not hold.
- Study notes: read this as ABI definition first, implementation second; the `DECLARE_UVERBS_*` blocks define what userspace can legally pass/receive.

## `sources/bpf-next/drivers/infiniband/hw/mlx5/umr.c`
- Purpose: UMR execution engine for mkey updates: revoke/reregistration, PAS/XLT programming for normal/ODP/dmabuf/Data Direct MRs, page-shift updates, and recovery of the dedicated kernel UMR QP.
- Important symbols/configuration: lifecycle is `mlx5r_umr_init()`, `mlx5r_umr_resource_init()`, `mlx5r_umr_resource_cleanup()`, `mlx5r_umr_cleanup()`. The dedicated UMR QP is created as `MLX5_IB_QPT_REG_UMR` and driven to RTS by `mlx5r_umr_qp_rst2rts()`. Submission/wait path is `mlx5r_umr_post_send_wait()` over a semaphore-limited shared QP (`MAX_UMR_WR = 128`), with recovery via `mlx5r_umr_recover()` if completions fail. Key data-path APIs are `mlx5r_umr_revoke_mr()`, `mlx5r_umr_rereg_pd_access()`, `mlx5r_umr_update_mr_pas[_range]()`, `mlx5r_umr_update_xlt()`, `mlx5r_umr_update_mr_page_shift()`, and dmabuf/Data Direct specific helpers.
- Dependencies: RDMA ODP and iterators, mlx5 WR/WQE helpers from `wr.h`, ib CQ/QP APIs, DMA mapping, device capability checks for atomic/relaxed-ordering/page-size modification, and Data Direct mkeys.
- Integration role: central mechanism for safe in-place mkey mutation, including fault-time dmabuf remapping and translation-table updates that other MR code can call without hand-assembling UMR WQEs.
- Risks: correctness depends on strict sequencing. The shared UMR QP has explicit recovery state machine (`ACTIVE/RECOVER/ERR` behavior implied by `umrc.state` checks), and failures can poison all future UMR work. XLT buffer allocation falls back to a global emergency page guarded by a mutex, so callers must tolerate serialization under pressure. dmabuf page-size transition logic is intentionally multi-step to avoid transiently valid stale mappings.
- Study notes: understand the WQE builder helpers first (`get_umr_*_mask`, `_mlx5r_umr_init_wqe`, `mlx5r_umr_final_update_xlt`), then the shared-QP execution model, then the higher-level MR update recipes.
