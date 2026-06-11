## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_datapath.c`
- Purpose: hot-path RDMA queue handling for the AMD Pensando `ionic` driver: CQ polling, CQ notification arming, send/recv WR preparation, queue flushing, and doorbell submission.
- Important symbols: `ionic_poll_cq()` multiplexes across per-UDMA CQs in a virtual CQ; `ionic_poll_vcq_cq()` is the main CQE drain loop; `ionic_poll_recv()`, `ionic_poll_send()`, `ionic_comp_msn()`, and `ionic_comp_npg()` translate device CQEs into `ib_wc` and advance SQ/RQ state; `ionic_post_send_common()` and `ionic_post_recv_common()` validate state, build WQEs, ring queue doorbells, and trigger flush notifications.
- WQE construction is split by opcode/type: `ionic_prep_send[_ud]`, `ionic_prep_rdma`, `ionic_prep_atomic`, `ionic_prep_inv`, `ionic_prep_reg`, `ionic_prep_recv`. Common helpers `ionic_prep_inline()` and `ionic_prep_pld()` encode inline payload vs SGL payload and enforce max inline/max SGE and 2 GiB bounds.
- Dependencies/integration: tightly coupled to ABI definitions in `ionic_fw.h`, queue helpers in `ionic_queue.h`, object layout/locks in `ionic_ibdev.h`, and firmware doorbells via `ionic_dbell_ring()` from external code. CQ polling also relies on `dev->qp_tbl` xarray for `qid -> qp`.
- Risks: many correctness checks depend on metadata invariants (`wqe_id`, `rq_meta_head`, `sq_msn_idx`, flush lists); lock ordering matters (`cq->lock` plus `qp->sq_lock`/`rq_lock`); completion suppression for unsignaled sends means queue advancement and CQ generation are intentionally decoupled; flush handling is subtle because some flush CQEs only set hints (`sq_flush_rcvd`) and actual flush WCs are synthesized later.
- Study notes: trace the send lifecycle as `post_send -> prep_* -> doorbell -> CQE type SEND_MSN/SEND_NPG -> meta state -> ib_wc`; trace the receive lifecycle as `post_recv -> rq_meta posted -> RECV CQE -> `ib_wc`; note version-dependent opcode selection via `IONIC_OP()` but CQE/WQE layout here is still v1-shaped.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_fw.h`
- Purpose: firmware/driver ABI contract for the `ionic` RDMA device: identifiers, flags, status translation, queue formats, admin command payloads, CQE/EQE parsing, and stats descriptors.
- Important symbols: `ionic_mrid()`/`ionic_mrid_index()`, `to_ionic_mr_flags()`, `to_ionic_qp_flags()`, `ionic_to_ib_status()`, `to_ionic_qp_type()`, `to_ionic_qp_state()`. These are the primary semantic bridges between Linux RDMA verbs and firmware fields.
- ABI-critical structs: `ionic_v1_cqe`, `ionic_v1_wqe`, admin request structs like `ionic_admin_create_qp`, `ionic_admin_mod_qp`, and `ionic_v1_admin_wqe`. The `__packed` qualifiers plus `static_assert(sizeof(...) == ...)` show strict wire-format stability requirements.
- Queue encoding helpers: CQE color/error/type/QID extractors, v1/v2 opcode enums, and WQE sizing helpers such as `ionic_v1_send_wqe_max_sge()` and `ionic_v1_recv_wqe_min_size()`. These are consumed directly by datapath and control-path code.
- Dependencies/integration: includes `rdma/ib_verbs.h` because most conversions target `IB_*` enums and access flags. Also exposes event/stat layouts used by async event and stats code.
- Risks: mixed endianness is everywhere (`__be*`, `__le*`); several helper return values encode policy, not just format translation; the v2 opcode support is partial here, so readers should not assume fully separate v2 queue layouts.
- Study notes: this header is the best entry point for understanding device-visible formats before reading `ionic_datapath.c` or control-path code.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_hw_stats.c`
- Purpose: implements global hardware stats and per-counter/per-QP stats plumbing on top of RDMA core `rdma_hw_stats` and `rdma_counter`.
- Important symbols: `ionic_init_hw_stats()` fetches and normalizes global stat headers; `ionic_get_hw_stats()` fetches current values; `ionic_alloc_counters()`, `ionic_counter_alloc_stats()`, `ionic_counter_bind_qp()`, and `ionic_get_qp_stats()` provide per-counter aggregation over bound QPs.
- ABI/config relevance: admin opcodes `IONIC_V1_ADMIN_STATS_HDRS`, `IONIC_V1_ADMIN_STATS_VALS`, `IONIC_V1_ADMIN_QP_STATS_HDRS`, and `IONIC_V1_ADMIN_QP_STATS_VALS` are the firmware interface; stat typing/offset decoding comes from `ionic_v1_stat_*` helpers in `ionic_fw.h`.
- Dependencies/integration: uses admin queue submission through `ionic_admin_post()`/`ionic_admin_wait()`, DMA streaming mappings for PAGE_SIZE buffers, xarray storage for active counters, and `ib_set_device_ops()` to install either port stats ops or counter ops based on `lif_cfg.stats_type`.
- Risks: buffer lifetime/error cleanup is manual and easy to get wrong; stats descriptors are firmware-defined, so malformed offsets/types return `~0ull`; QP stats aggregation walks a mutable list of bound QPs without visible locking in this file, so synchronization expectations live elsewhere.
- Study notes: the code assumes one-page descriptor/value buffers; if firmware ever exposes more stats than fit in PAGE_SIZE, this layer would need redesign rather than a trivial constant change.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_ibdev.c`
- Purpose: top-level RDMA device registration and teardown for the `ionic` auxiliary driver, plus `ib_device_ops` for capability queries and core verbs wiring.
- Important symbols: `ionic_dev_ops` binds verbs/control/data-path entry points; `ionic_query_device()`, `ionic_query_port()`, `ionic_get_port_immutable()`, and `ionic_get_dev_fw_str()` expose device/port identity; `ionic_create_ibdev()` and `ionic_destroy_ibdev()` manage lifetime.
- Integration role: bridges the NIC auxiliary device (`auxiliary_driver`) to the RDMA core object model (`ib_alloc_device`, `ib_register_device`, `ib_device_set_netdev`), and initializes per-device resources such as xarrays, resource ID allocators, admin queues, and stats.
- Config/capability notes: reports Ethernet link layer, one port, RoCE UDP encapsulation, max SGE limits derived from `ionic_fw.h` sizing helpers, and queue counts from `lif_cfg`.
- Risks: teardown ordering matters because admin, stats, xarrays, and registered objects all cross-reference each other; `ionic_disassociate_ucontext()` is intentionally a no-op to avoid user-context blocking during cleanup, which is useful but changes cleanup expectations.
- Study notes: this file gives the architectural map of the driver. After this, read `ionic_ibdev.h` for object layout, then `ionic_lif_cfg.c` for capability population, then datapath/control-path files.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_ibdev.h`
- Purpose: central internal header for the `ionic` RDMA driver: constants, core object definitions, inline casts/helpers, and cross-file function declarations.
- Important symbols/config: queue/count knobs (`IONIC_EQ_DEPTH`, `IONIC_AQ_COUNT`, `IONIC_MAX_RD_ATOM`, `IONIC_CQ_GRACE`), sentinel metadata values (`IONIC_META_LAST`, `IONIC_META_POSTED`), and object structs `ionic_ibdev`, `ionic_cq`, `ionic_vcq`, `ionic_qp`, `ionic_mr`, `ionic_counter_stats`.
- Integration role: defines how RDMA core objects are embedded in driver-private objects and how control path, datapath, admin path, and stats share state. Lock placement is visible here: `cq->lock`, `qp->sq_lock`, `qp->rq_lock`.
- Dependencies: pulls in RDMA core headers, the user ABI header `rdma/ionic-abi.h`, NIC register/API headers, plus local queue/resource/firmware/config headers.
- Risks: this header codifies many invariants consumed across files, especially queue metadata, flush list membership, and xarray ownership. Changes here are high blast-radius. There is also a duplicated `#define IONIC_SPEC_HIGH 8`.
- Study notes: use this file as the object glossary while reading the `.c` files. The function declarations also reveal missing modules in this prompt, especially `ionic_controlpath.c` and `ionic_admin.c`.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_lif_cfg.c`
- Purpose: extracts RDMA-relevant capabilities and addresses from the lower-level `ionic_lif` NIC object into the RDMA-facing `ionic_lif_cfg`.
- Important symbols: `ionic_fill_lif_cfg()` populates queue bases/counts/types, page-size support, opcode counts, stats capabilities, UDMA layout, and EXPDB support flags; `ionic_get_expdb()` inspects physical CMB exposure sizes; `ionic_lif_netdev()`, `ionic_lif_fw_version()`, `ionic_lif_asic_rev()` are small adapter helpers.
- Integration role: this is the translation layer between NIC identity structures (`ident->rdma`, BARs, `qtype_info`) and the RDMA driver’s internal config used everywhere else.
- Version/config behavior: page-size capability falls back to `IONIC_PAGE_SIZE_SUPPORTED` for firmware versions older than 2.1; `cfg->udma_count` is hard-coded to 2 here; queue counts may later be reduced by admin-queue setup as the comment notes.
- Risks: the file assumes the NIC identity layout and feature bits remain stable; the hard-coded `udma_count = 2` is a visible architectural assumption.
- Study notes: read this together with `ionic_lif_cfg.h` and `ionic_ibdev.c` to see which fields are purely discovered and which are later operationally modified.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_lif_cfg.h`
- Purpose: declares the `ionic_lif_cfg` structure and related capability constants used to cache NIC/LIF RDMA configuration.
- Important symbols/config: `IONIC_VERSION`, fallback `IONIC_PAGE_SIZE_SUPPORTED`, EXPDB bit definitions, and the `ionic_lif_cfg` fields for DB pages, queue bases/counts/types, RDMA/admin opcode counts, stats type, stride limits, and EXPDB support booleans.
- Integration role: shared contract between the LIF capability extraction code and all later consumers such as device registration, admin queue setup, datapath doorbells, and stats.
- Risks: there is no classic `#define _IONIC_LIF_CFG_H_` after the include guard check, so the guard is incomplete as shown. In practice that can permit multiple inclusion bugs depending on include graph.
- Study notes: most fields are plain cached firmware/NIC capabilities; use this header to interpret `dev->lif_cfg.*` reads throughout the `ionic` sources.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_pgtbl.c`
- Purpose: page-table buffer construction for MRs and other DMA-described resources, handling both direct contiguous mappings and multi-page translation tables.
- Important symbols: `ionic_pgtbl_init()` builds a translation buffer from either an `ib_umem` or a single DMA address; `ionic_pgtbl_page()` appends entries; `ionic_pgtbl_dma()` and `ionic_pgtbl_off()` compute firmware-facing DMA base and page offset; `ionic_pgtbl_unbuf()` tears the structure down.
- Dependencies/integration: uses RDMA UMEM block iteration (`rdma_umem_for_each_dma_block`), DMA streaming mapping for the page table buffer, and is consumed by MR registration and possibly queue/control object creation paths.
- Design notes: if `limit == 1`, no separate page-table buffer is allocated and the direct DMA is carried inline; multi-page mappings allocate a table of little-endian DMA entries.
- Risks: correctness depends on `page_size_log2`, `tbl_limit`, and `tbl_pages` staying coherent; single-page vs multi-page behavior is intentionally overloaded in `tbl_dma`/`tbl_buf`, which makes misuse easy.
- Study notes: compare this with `ionic_prep_reg()` in `ionic_datapath.c` to see how page-table DMA and offsets are embedded into REG_MR WQEs.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_queue.c`
- Purpose: queue allocation/destruction backend for `ionic_queue`, using coherent DMA memory.
- Important symbols: `ionic_queue_init()` validates depth/stride, rounds them to power-of-two log values, enforces page-sized minimum allocation, allocates coherent memory, and initializes producer/consumer/doorbell state; `ionic_queue_destroy()` frees the coherent buffer.
- Integration role: foundational utility for admin, EQ, CQ, SQ, and RQ objects. Higher layers rely on the ring semantics defined in `ionic_queue.h`.
- Risks: queue depth is normalized to `order_base_2(depth + 1)` with a reserved-hole model, so “requested depth” and usable entries differ; coherent allocation failure or alignment assumptions stop queue creation early.
- Study notes: the actual queue algorithm lives mostly in the inline helpers in `ionic_queue.h`; this file is only the backing allocator.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_queue.h`
- Purpose: generic ring-buffer abstraction used by the `ionic` RDMA driver for device-shared queues and doorbells.
- Important symbols: `struct ionic_queue`; fullness/length helpers (`ionic_queue_empty`, `ionic_queue_full`, `ionic_queue_length`); pointer helpers (`ionic_queue_at_*`); index advancement (`ionic_queue_next`, `ionic_queue_produce`, `ionic_queue_consume`); doorbell helpers (`ionic_queue_dbell_init`, `ionic_queue_dbell_val`); color helper `ionic_color_wrap()`.
- Integration role: every queue user in the driver depends on these helpers for index math and pointer derivation. `ionic_datapath.c` uses them heavily in CQ/SQ/RQ paths.
- ABI/hardware relevance: `dbell` stores preformatted queue-identifying bits, and `IONIC_CQ_RING_ARM`/`IONIC_CQ_RING_SOL` expose special CQ arming doorbell semantics from `ionic_regs.h`.
- Risks: the comments explicitly say some helpers are only valid for “to-device queues,” but the same type is reused broadly; misuse of `prod` vs `cons` semantics on completion queues would be subtle.
- Study notes: understanding the reserved-hole queue model here is necessary for interpreting CQ credit accounting and `ionic_validate_cons()` in the datapath.

## `sources/bpf-next/drivers/infiniband/hw/ionic/ionic_res.h`
- Purpose: lightweight resource-ID allocation helpers and queue-id/bit-index remapping utilities.
- Important symbols: `ionic_resid_bits` wraps Linux `ida`; `ionic_resid_get[_shared]()` and `ionic_resid_put()` allocate/free IDs; `ionic_bitid_to_qid()` and `ionic_qid_to_bitid()` rearrange queue-group and UDMA bits.
- Integration role: used by device/resource creation paths to allocate PD/AH/MR/QP/CQ/DB IDs and to map between an allocation bitmap layout and firmware queue IDs with UDMA partitioning.
- Design notes: the big block comment on `bitid <-> qid` is important; it explains how even/odd queue groups are split across the two UDMAs while still enabling contiguous allocation scans per UDMA.
- Risks: these transforms assume stable `qgrp_shift` and `half_qid_shift` conventions; off-by-one mistakes here would misroute queues to the wrong hardware lane rather than just fail obviously.
- Study notes: keep this mapping in mind when reading any control-path code that assigns `qpid`, `cqid`, or `udma_idx`.

## `sources/bpf-next/drivers/infiniband/hw/irdma/Kconfig`
- Purpose: Kconfig entry for the Intel `irdma` RDMA driver.
- Important configuration: `CONFIG_INFINIBAND_IRDMA` is tristate, depends on `INET`, `PCI`, and the Intel NIC drivers `IDPF`, `ICE`, and `I40E`; it selects `GENERIC_ALLOCATOR`, `AUXILIARY_BUS`, and `CRC32`.
- Integration role: this is the build-time gate that enables the `irdma` object list in the adjacent Makefile and ties the RDMA driver to supported Ethernet drivers.
- Risks: hard dependency on multiple NIC drivers means feature availability is constrained by platform/kernel configuration, not just RDMA core enablement.
- Study notes: the help text is the only visible platform support summary in this subset: IPU E2000, E810, and X722 families.

## `sources/bpf-next/drivers/infiniband/hw/irdma/Makefile`
- Purpose: build recipe for the `irdma` kernel module.
- Important configuration: `obj-$(CONFIG_INFINIBAND_IRDMA) += irdma.o`; `irdma-objs` aggregates CM, control, hardware, verbs, PUDA/UDA, virtual channel, and utility sources; `CFLAGS_trace.o = -I$(src)` suggests `trace.o` needs local include path setup.
- Integration role: identifies the major internal subsystems by compilation unit names; useful for locating where CM (`cm.o`), verbs (`verbs.o`), and device bootstrap (`main.o`) fit.
- Risks: none in runtime logic, but object ordering reveals module composition only; no conditional object selection is visible here.
- Study notes: for this work item, `cm.o`/`cm.h` are the visible `irdma` subset, and the Makefile confirms they are first-class module components rather than auxiliary tests/tools.

## `sources/bpf-next/drivers/infiniband/hw/irdma/cm.c`
- Purpose: full iWARP connection-manager implementation for `irdma`: listener management, SYN/MPA handshake, address resolution, retransmit timer, CM event delivery, QP association/disconnect, and interface/qhash reaction.
- Important symbols: handshake/frame path is `irdma_form_*_cm_frame()`, `irdma_send_syn()`, `irdma_send_mpa_request()`, `irdma_parse_mpa()`, `irdma_negotiate_mpa_v2_ird_ord()`, and packet handlers `irdma_handle_syn_pkt()`, `irdma_handle_synack_pkt()`, `irdma_handle_ack_pkt()`, `irdma_handle_rst_pkt()`. Object creation/lifetime centers on `irdma_make_cm_node()`, `irdma_make_listen_node()`, `irdma_rem_ref_cm_node()`, and timer/event helpers.
- Integration role: bridges wire-level TCP/MPA/iWARP session establishment to RDMA CM upper-layer callbacks (`iw_cm_event`) and to QP offload setup (`irdma_cm_init_tsa_conn()`). It also manipulates hardware-side qhash/APBVT/ARP/AH state through many external helpers.
- Dependencies: deeply tied to network stack APIs (`ip_route_output`, neighbor lookup, IPv6 address walks, VLAN helpers), RDMA CM interfaces, PUDA packet buffers, and a large unseen `irdma` control/hardware layer. Workqueues, RCU hash tables, timers, and refcounts are all central.
- Risks: state machine complexity is high, especially around retransmission, passive accept races, simultaneous close, and fallback from MPA v2 to v1; list and hash traversal mix locks and RCU; multiple code paths manually juggle refcounts on CM nodes, listeners, QPs, packet buffers, and CM IDs.
- Protocol notes: supports IPv4 and IPv6, wildcard listeners, MPA v1/v2, VLAN priority handling, RDMA0 read/write negotiation, and both gen1/gen2 frame construction paths (`form_uda_cm_frame` vs `form_ah_cm_frame`).
- Study notes: read in slices rather than linearly: 1) data structures and helpers, 2) packet parsing/building, 3) timers/retransmits, 4) listener/node lifecycle, 5) upper-layer verbs (`connect`, `accept`, `reject`, `create_listen`, `destroy_listen`).

## `sources/bpf-next/drivers/infiniband/hw/irdma/cm.h`
- Purpose: declarations, constants, protocol structs, state enums, and object models for the `irdma` connection manager.
- Important symbols/config: MPA constants (`IEFT_MPA_KEY_*`, `IETF_*`), timer/retry defaults, TCP option IDs, CM node states (`enum irdma_cm_node_state`), event types, and the primary structs `irdma_cm_listener`, `irdma_cm_node`, `irdma_cm_info`, `irdma_cm_event`, `irdma_cm_core`.
- ABI/protocol relevance: `struct ietf_mpa_v1`, `ietf_mpa_v2`, and `ietf_rtr_msg` model the on-wire MPA negotiation format; `irdma_cm_tcp_context` tracks the software TCP state carried into hardware offload setup.
- Integration role: defines the private CM subsystem contract used by `cm.c` and other unseen `irdma` sources. Function declarations expose external touchpoints like ARP/qhash control, CM start/stop, and interface notifications.
- Risks: many operational defaults are compile-time constants here, so behavior such as retry counts, timeouts, MSS fallback, and buffer sizing is policy baked into the driver; `IRDMA_MAX_CM_BUF` bounds private data handling throughout `cm.c`.
- Study notes: this header is the map for understanding `cm.c`; start by learning `irdma_cm_node` fields and state enums, then match them to transitions in the implementation.
