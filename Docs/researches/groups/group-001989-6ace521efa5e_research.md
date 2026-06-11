## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_main.c`
- Purpose: top-level HNS RoCE device lifecycle and `ib_device_ops` wiring. It bridges netdev events, user context/mmap setup, device/port queries, HEM/HCA initialization, and teardown.
- Important symbols/configuration: `hns_roce_init()` / `hns_roce_exit()` define the bring-up/tear-down sequence; `hns_roce_register_device()` composes ops conditionally from capability flags and PCI revision; `hns_roce_alloc_ucontext()` exposes userspace config bits and UAR mmap state; `hns_roce_mmap()` only permits registered DB/DWQE mappings; `hns_roce_query_device()` and `hns_roce_query_port()` project capability flags into RDMA core attributes.
- Dependencies: depends heavily on `hr_dev->hw` callback table (`set_mac`, `set_gid`, `init_eq`, `hw_init`, counter queries, SRQ/QP/MR ops), on HEM helpers, bond helpers, RDMA core uverbs/mmap helpers, and Linux netdev notifier APIs.
- Integration role: this is the hub joining hardware-specific backends with generic InfiniBand/RDMA core. It also decides optional feature exposure: FRMR, SRQ, XRC, HW stats, restrack, bond support, CQ moderation limits, and inline feature flags returned to userspace.
- Risks: many paths are feature- and revision-gated, so behavioral differences across HIP08/HIP09 are easy to miss; some cleanup is manual and branchy (`goto` unwinds for UAR, mutexes, HEM, EQ, CMQ); netdev/bond state caching uses explicit locking and event dispatch, so stale port-state edge cases are plausible.
- Study notes: track the initialization order carefully: CMQ -> profile -> command layer -> EQ -> HEM -> HCA tables -> HW init -> IB registration. For userspace ABI, the relevant pieces are `alloc_ucontext`, `mmap`, and the `ib_device_ops` sets assembled at registration time.

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_mr.c`
- Purpose: memory-region and memory-translation-region management for HNS RoCE, covering DMA MR, user MR, FRMR, re-registration, and PBL/MTT construction.
- Important symbols/configuration: `hw_index_to_key()` / `key_to_hw_index()` encode MR keys; `alloc_mr_key()` reserves MTPT state and table slots; `alloc_mr_pbl()` builds PBL-backed `hns_roce_mtr`; `hns_roce_mr_enable()` writes MTPT and issues `CREATE_MPT`; `hns_roce_mtr_create()` is the general allocator/mapping engine for user or kernel buffers; adaptive tuning happens in `get_best_page_shift()` and `get_best_hop_num()`.
- Dependencies: uses `ib_umem`, HEM list/table APIs, command mailbox APIs, RDMA scatterlist helpers, and HW callbacks such as `write_mtpt`, `frmr_write_mtpt`, `rereg_write_mtpt`, and optional `dereg_mr`.
- Integration role: provides the MR operations attached from `hns_roce_main.c` and underpins other objects that need mapped memory through the generic `hns_roce_mtr` abstraction.
- Risks: `rereg_user_mr()` destroys hardware state before rebuilding, so recovery from mid-path failure is delicate; direct-mode MTR assumes contiguous DMA pages; adaptive hop/page-size logic is complex and tightly coupled to device caps; FRMR creation uses `mtt_only` then later `map_mr_sg()`, so deferred mapping correctness matters.
- Study notes: separate three layers mentally: MR key/MTPT allocation, PBL/MTR allocation, and final MTPT programming. The MTR helpers are reusable infrastructure, not MR-specific business logic only.

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_pd.c`
- Purpose: simple ID management for PDs, UARs, and XRCDs.
- Important symbols/configuration: `hns_roce_init_pd_table()`, `hns_roce_init_uar_table()`, and `hns_roce_init_xrcd_table()` seed IDA ranges from capability-reserved counts; `hns_roce_alloc_pd()` copies `pdn` to userspace; `hns_roce_uar_alloc()` computes logical and physical UAR index mapping and records doorbell BAR PFNs.
- Dependencies: depends on capability fields in `hr_dev->caps`, PCI BAR layout, IDA allocators, and `dfx_cnt` for XRCD failure accounting.
- Integration role: these allocators are foundational for later object creation in QP/CQ/MR/ucontext code. `hns_roce_uar_alloc()` also feeds mmap-visible doorbell addressing.
- Risks: allocation failures are flattened to `-ENOMEM` even when underlying `ida_alloc_range()` returns other negatives; UAR physical index remapping is hardware-specific and easy to misuse if caps change.
- Study notes: the file is intentionally narrow. The main interesting path is UAR allocation because it leaks device addressing details upward.

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_qp.c`
- Purpose: HNS queue-pair creation, sizing, lookup, lifecycle, event handling, flushing, and QP table/bank management.
- Important symbols/configuration: `alloc_qpn()` uses bank-based allocation with affinity/load balancing; `set_qp_param()` derives SQ/RQ geometry from user/kernel inputs and capability flags; `alloc_qp_buf()` packs SQ/ext-SGE/RQ regions into an `hns_roce_mtr`; `alloc_qp_db()` sets up direct-WQE mmap and DB record mappings; `hns_roce_create_qp_common()` is the main constructor; `hns_roce_modify_qp()` serializes state transitions under `hr_qp->mutex`.
- Dependencies: depends on CQ objects, PD/XRCD/ucontext state, MTR helpers, DB mapping helpers, RDMA udata validation helpers, xarray/IDA infrastructure, and HW `modify_qp`/flow-control hooks.
- Integration role: central execution-path object management. It connects userspace ABI requests to QPC/IRRL/TRRL/SCCC allocations and also ties QPs into CQ-linked lists for software-assisted flush/error handling.
- Risks: high concurrency surface area: xarray refs, CQ locks, QP mutex, flush work, and device error traversal all interact; bank-based QPN encoding hides low bits as bank selectors; HIP08/HIP09 and inline/ext-SGE feature differences materially change queue sizing and flush support.
- Study notes: study in layers: QPN banking, queue geometry calculation, buffer/doorbell allocation, then create/store/remove/destroy. The flush path (`flush_cqe`, async work, refcount completion) is worth tracing separately because it is not just ordinary teardown.

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_restrack.c`
- Purpose: resource-tracking introspection hooks for CQ/QP/MR/SRQ objects via RDMA netlink.
- Important symbols/configuration: `hns_roce_fill_res_*_entry()` export concise driver fields; `*_raw()` variants query hardware context blobs and publish them in `RDMA_NLDEV_ATTR_RES_RAW`.
- Dependencies: requires restrack/netlink helpers and optional HW query callbacks such as `query_cqc`, `query_qpc`, `query_sccc`, `query_mpt`, `query_srqc`.
- Integration role: diagnostic surface only, attached through `hns_roce_dev_restrack_ops` in device registration.
- Risks: raw exports are hardware-structure dependent and only as good as query callback availability; DIP congestion uses `dip_idx` instead of `qpn` for SCCC lookup, which is a subtle special case.
- Study notes: good file for understanding what the driver authors consider the key observable per-resource fields without reading all fast-path code.

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_srq.c`
- Purpose: shared receive queue allocation, event delivery, buffer/index management, DB record support, and SRQC programming.
- Important symbols/configuration: `hns_roce_create_srq()` stages parameter validation, buffer allocation, DB setup, SRQN allocation, and SRQC creation; `alloc_srq_idx()` and `alloc_srq_wqe_buf()` build two MTR-backed regions; `alloc_srq_db()` conditionally enables recorded doorbells for user or kernel SRQs; `hns_roce_srq_event()` does xarray lookup plus refcount-safe callback dispatch.
- Dependencies: uses IDA/xarray, command mailbox/HW `write_srqc`, MTR helpers, DB helpers, and RDMA udata validation APIs.
- Integration role: optional feature path gated by `HNS_ROCE_CAP_FLAG_SRQ`; registration is enabled from `hns_roce_main.c`.
- Risks: userspace/kernel behavior diverges for reserved SGE handling on HIP08; cleanup order matters because SRQC destruction waits on outstanding event refs; DB capability/request bit handling uses separate request and response flags that are easy to confuse.
- Study notes: the SRQ object is structurally similar to QP receive-side provisioning but simplified. Focus on the dual-buffer model: index queue plus WQE buffer.

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_trace.h`
- Purpose: tracepoint definitions for HNS RoCE debugging and observability.
- Important symbols/configuration: event classes cover flush heads, WQEs, AEQEs, MR metadata, buffer attributes, and command queue request/response traffic; `TRACE_SYSTEM` is `hns_roce`; `MAX_WQE_SIZE` caps copied WQE trace payloads.
- Dependencies: includes `tracepoint.h`, `string_choices.h`, device/hardware headers, and ends with `define_trace.h` for trace generation.
- Integration role: instrumentation layer for runtime debugging without affecting core logic; especially useful for mailbox, queue contents, and MR/MTR decisions.
- Risks: trace payloads copy potentially large arrays from live buffers; format and copied field layout form a de facto tracing ABI for tooling; the 2025 copyright header suggests this file is newer than surrounding code.
- Study notes: useful for reverse-engineering queue layouts and admin traffic. The `hns_buf_attr` and `hns_mr` traces pair nicely with the MTR/MR logic in `hns_roce_mr.c`.

## `sources/bpf-next/drivers/infiniband/hw/ionic/Kconfig`
- Purpose: build-time enablement for the AMD Pensando `ionic_rdma` driver.
- Important symbols/configuration: `CONFIG_INFINIBAND_IONIC` is a tristate depending on `NETDEVICES`, `ETHERNET`, `PCI`, `INET`, and base `IONIC`.
- Dependencies: hard dependency on the Ethernet `ionic` stack indicates this RDMA driver is not standalone.
- Integration role: exposes the module in kernel config and sets the resulting module name to `ionic_rdma`.
- Risks: none in code flow, but config dependency on the NIC driver is crucial for anyone trying to isolate the RDMA piece.
- Study notes: this tells you the driver is RoCE over a Pensando DSC NIC/LIF model, which matches the shared-header include path in the Makefile.

## `sources/bpf-next/drivers/infiniband/hw/ionic/Makefile`
- Purpose: compilation recipe for the ionic RDMA module.
- Important symbols/configuration: adds include path into `drivers/net/ethernet/pensando/ionic`; builds `ionic_rdma.o` from `ionic_ibdev.o`, `ionic_lif_cfg.o`, `ionic_queue.o`, `ionic_pgtbl.o`, `ionic_admin.o`, `ionic_controlpath.o`, `ionic_datapath.o`, and `ionic_hw_stats.o`.
- Dependencies: explicit include-path coupling to the Ethernet driver’s headers.
- Integration role: shows module composition and makes `ionic_admin.c` and `ionic_controlpath.c` part of the main object.
- Risks: cross-directory include dependency is fragile if the net driver layout changes.
- Study notes: for subset-A study, this file is the quickest map of major implementation partitions: admin/control/data/page-table/stats/device config.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_admin.c`
- Purpose: admin/event queue infrastructure for the ionic RDMA device, including AQ/CQ/EQ creation, command posting/completion, timeout detection, and fatal reset/flush handling.
- Important symbols/configuration: global `ionic_evt_workq`; `ionic_admin_poll_locked()` is the core engine that consumes admin CQEs, posts queued WRs into the AQ ring, rearms CQs, and handles killed/paused states; watchdog thresholds are encoded by `IONIC_ADMIN_TIMEOUT`, `IONIC_ADMIN_WARN`, and `IONIC_ADMIN_DELAY`; `ionic_kill_rdma_admin()` transitions `ACTIVE -> PAUSED -> KILLED` and resets the RDMA LIF.
- Dependencies: relies on shared queue primitives, CQ/EQ event formats from `ionic_fw.h`, interrupt APIs, workqueues, devcmd reset hooks, and QP/CQ flush helpers defined elsewhere.
- Integration role: this is the control-plane transport for nearly every resource command issued from `ionic_controlpath.c`. It also owns async event delivery plumbing through EQs.
- Risks: very concurrency-heavy: IRQ handlers, workqueues, delayed watchdog polling, admin state machine, and reset paths interact; queue timeout recovery kills the whole RDMA LIF, so command semantics must tolerate teardown-completion; admin wait has three modes with different cleanup guarantees.
- Study notes: understand three rings separately: AQ submission, admin CQ completion, and EQ async notification. The killed/paused behavior is central to safe teardown and error recovery.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_controlpath.c`
- Purpose: main RDMA verbs control path for the ionic driver: ucontext/mmap, PD/AH/MR/CQ/QP allocation and destroy flows, queue validation, doorbell/CMB mapping, and query/modify commands.
- Important symbols/configuration: resource ID allocators (`ionic_get_*` / `ionic_put_*`) manage PD/AH/MR/QP/CQ/DB IDs; `ionic_mmap_entry_insert()` registers userspace mappings; `ionic_build_hdr()` / `ionic_set_ah_attr()` translate between `rdma_ah_attr` and wire headers; `ionic_create_*_cmd` helpers marshal admin WQEs; `ionic_qp_sq_init()` / `ionic_qp_rq_init()` validate user/kernel queue descriptors, optional CMB placement, and page-table setup.
- Dependencies: depends on the admin transport in `ionic_admin.c`, page-table helpers, shared queue helpers, CMB allocation APIs, RDMA core uverbs/umem helpers, and firmware command/opcode/layout definitions.
- Integration role: this file is the verbs-facing layer that turns Linux RDMA objects into firmware-admin commands and device-visible page tables. It is effectively the core control-plane implementation for the ionic driver.
- Risks: large ABI surface to userspace: queue descriptors, mmap offsets, CMB flags, response structs, and optional UDMA masks; CMB placement has multiple policy bits (`ENABLE`, `REQUIRE`, `EXPDB`, `WC`, `UC`) with fallback behavior that can silently downgrade features; QP/CQ resource placement is tied to UDMA grouping and shared bitmap allocators.
- Study notes: split study into object families. `ucontext`/`mmap` explain userspace doorbells, MR code explains page-table registration strategy, and CQ/QP code explains how the driver multiplexes per-UDMA queues and optional CMB-backed buffers.
