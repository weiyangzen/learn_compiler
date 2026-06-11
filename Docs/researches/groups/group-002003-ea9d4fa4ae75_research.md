## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mcg.c`
- Purpose: manages multicast group membership (MGM/AMGM tables) for the `mthca` InfiniBand HCA, including attach/detach and table allocator lifecycle.
- Important symbols: `struct mthca_mgm` mirrors firmware MGM layout; `find_mgm()` walks the hash-chain using `mthca_MGID_HASH`, `mthca_READ_MGM`, and `next_gid_index >> 6`; `mthca_multicast_attach()` adds a QP to an existing/allocated group; `mthca_multicast_detach()` removes a QP and may collapse/free AMGM nodes.
- Dependencies: uses mailbox command path (`mthca_alloc_mailbox`, `mthca_*MGM` cmds), allocator helpers (`mthca_alloc_init`, `mthca_alloc`, `mthca_free`), and `dev->mcg_table.mutex` for serialization.
- Integration role: backs `attach_mcast` / `detach_mcast` provider ops and relies on `dev->limits.num_mgms/num_amgms` from profile setup.
- Risks: linked-list integrity is firmware-format-sensitive (`next_gid_index` bit shifting), full MGM returns `-ENOMEM`, and detach logic rewrites head entries in place; corruption here can orphan AMGM entries or leak allocator slots.
- Study notes: the head hash bucket is itself an MGM slot; empty bucket is encoded by zero GID, while overflow chain lives in AMGM allocator space.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_memfree.c`
- Purpose: implements Arbel/memfree context-memory allocation, mapping, table paging, user doorbell mapping, and kernel doorbell page management.
- Important symbols: `mthca_alloc_icm()` builds `struct mthca_icm` from page/coherent chunks; `mthca_table_get/put/find` lazily map/unmap `mthca_icm_table` chunks via `mthca_MAP_ICM`/`UNMAP_ICM`; `mthca_map_user_db()` pins a user page and maps it into UARC; `mthca_alloc_db()` allocates kernel doorbell records from per-page bitmaps split into two groups by DB type.
- Dependencies: Linux page allocation, scatterlists, DMA mapping, pinned user pages, `mthca_is_memfree(dev)`, UAR/UARC geometry in `dev->uar_table`, and firmware ICM mapping commands.
- Integration role: foundational memory manager used by MTT/MPT/QP/CQ/SRQ/UAR subsystems when the device runs in memfree mode; also exposes user DB tables for provider ucontexts.
- Risks: heavy reliance on refcounts and paired map/unmap paths; `mthca_unmap_user_db()` intentionally defers actual unmapping until table cleanup, so stale bookkeeping could pin user pages longer than expected; kernel DB page reclamation is conservative and may leave empty pages mapped until cleanup.
- Study notes: two allocation styles coexist: generic ICM tables for firmware objects, and special UARC doorbell-page handling for kernel/user ringing semantics.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_memfree.h`
- Purpose: header for memfree/ICM abstractions, object-table paging, iterator helpers, and doorbell-table definitions.
- Important symbols: `MTHCA_ICM_CHUNK_LEN`, `MTHCA_ICM_PAGE_SIZE`, `MTHCA_DB_REC_PER_PAGE`; `struct mthca_icm`, `mthca_icm_chunk`, `mthca_icm_table`; iterator helpers `mthca_icm_first/last/next/addr/size`; doorbell types in `enum mthca_db_type`.
- Dependencies: list/mutex primitives plus external `struct mthca_dev` and UAR types.
- Integration role: shared ABI between memory-management code and higher-level MR/QP/SRQ/UAR/provider code.
- Risks: layout macros assume small chunk metadata footprint; iterator walks DMA SG entries (`nsg`), so callers must understand mapping granularity vs logical page count.
- Study notes: `struct mthca_icm_table` is a flexible-array container with `__counted_by(num_icm)`, making chunk-count correctness important.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mr.c`
- Purpose: manages memory regions and memory translation tables, including MTT buddy allocation, MPT programming, FMR-specific write paths, and MR table initialization.
- Important symbols: `struct mthca_mtt`, packed `struct mthca_mpt_entry`, buddy helpers `mthca_buddy_*`, `mthca_alloc_mtt()` / `mthca_write_mtt()` / `mthca_free_mtt()`, key conversions for Tavor vs Arbel, and `mthca_mr_alloc*()` / `mthca_free_mr()`.
- Dependencies: memfree tables (`mthca_table_get_range`, `mthca_table_find`), firmware commands (`WRITE_MTT`, `SW2HW_MPT`, `HW2SW_MPT`), PCI BAR remap for Tavor FMR, and allocator state in `dev->mr_table`.
- Integration role: underpins DMA MR, user MR, privileged no-translation PD MR, and QP/CQ/SRQ buffer registration elsewhere in the driver.
- Risks: multiple hardware modes diverge significantly: mailbox `WRITE_MTT`, direct MMIO Tavor FMR writes, and memfree Arbel page-local writes; key byte-swizzling and Sinai optimization make correctness very device-specific.
- Study notes: `mthca_write_mtt_size()` encodes an important hardware rule difference: Arbel FMR MTTs must fit within one page, while generic path chunks writes for mailbox efficiency.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_pd.c`
- Purpose: protection domain allocation/teardown and PD table lifecycle.
- Important symbols: `mthca_pd_alloc()` sets `pd->pd_num`, `privileged`, and optional no-translation MR (`pd->ntmr`); `mthca_pd_free()` reverses that; `mthca_init_pd_table()` sizes allocator to `num_pds`.
- Dependencies: generic allocator and MR code (`mthca_mr_alloc_notrans`, `mthca_free_mr`).
- Integration role: called from provider PD verbs; privileged PDs appear to be kernel/internal PDs needing direct access to local memory.
- Risks: privileged allocation is two-stage; if no-translation MR setup fails, PD number is explicitly freed, so callers depend on that cleanup path.
- Study notes: PD numbering limit uses `(1 << 24) - 1`, matching hardware field width rather than `num_pds - 1`.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_profile.c`
- Purpose: computes HCA context-memory layout/profile from requested object counts and device limits, then fills `dev->limits` and `init_hca` base/size fields.
- Important symbols: resource enum `MTHCA_RES_*`, fixed defaults `MTHCA_NUM_EQS` and `MTHCA_NUM_PDS`, and `mthca_make_profile()` which sizes, sorts, packs, bounds-checks, and commits resources.
- Dependencies: `mthca_is_memfree(dev)` to choose Arbel ICM vs Tavor DDR address space; `dev_lim` entry sizes; `mthca_init_hca_param` output structure.
- Integration role: central configuration step before table initializers, determining counts/bases for QP/CQ/MPT/MTT/MCG/UAR/UARC and derived fields like `rdb_shift`.
- Risks: packing assumes power-of-two sizes and aligns only by sorted-size ordering; incorrect request values can overflow available context memory and abort init. `mc_hash_sz` depends on `profile[i].log_num - 1`, so zero/undersized MCG requests would be sensitive.
- Study notes: the function also decides FMR reservation policy, disabling reserved Tavor FMR MTTs on memfree or 64-bit builds and disabling Sinai key optimization if MPT table exceeds 2^23 entries.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_profile.h`
- Purpose: declares the requested profile shape and the `mthca_make_profile()` entry point.
- Important symbols: `struct mthca_profile` fields are count/size knobs for QP, SRQ, CQ, MCG, MPT, MTT, UDAV, UAR, UARC, and reserved FMR MTTs.
- Dependencies: includes device and command headers because the API mutates `struct mthca_dev_lim` and `struct mthca_init_hca_param`.
- Integration role: configuration contract between probe/init code and profile calculator.
- Risks: all fields are plain `int`; no validation is expressed here, so callers must rely on `mthca_make_profile()` behavior.
- Study notes: this header is declarative only; actual semantics of each count come from `mthca_profile.c`.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_provider.c`
- Purpose: RDMA verbs provider glue for `mthca`: device/port queries, ucontext setup, PD/AH/CQ/QP/SRQ/MR verbs, sysfs attributes, and device registration.
- Important symbols: `mthca_query_device/port/pkey/gid`, `mthca_alloc_ucontext`, `mthca_alloc_pd`, `mthca_create_qp/cq/srq`, `mthca_reg_user_mr`, `mthca_resize_cq`, `mthca_init_node_data`, and the layered `ib_device_ops` tables (`mthca_dev_ops`, Arbel/Tavor SRQ ops, Arbel/Tavor post/notify ops).
- Dependencies: extensive RDMA core APIs, MAD firmware interface (`mthca_MAD_IFC`), internal allocators for UAR/PD/QP/CQ/SRQ/MR, memfree user DB mapping, and uverbs ABI structs from `rdma/mthca-abi.h`.
- Integration role: this is the public kernel-facing binding that exposes all lower-level `mthca_*` subsystems to `ib_core`.
- Risks: many user-object paths perform multi-step resource setup with rollback; failures after DB mappings or udata copies must stay perfectly paired. Some compatibility behavior (`reg_mr_warned` if old userspace omits attrs) preserves old ABI but weakens strict validation.
- Study notes: device ops are composed incrementally with `ib_set_device_ops`, allowing a base set plus hardware-mode-specific overrides.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_provider.h`
- Purpose: shared type definitions for provider-visible `mthca` objects and related constants.
- Important symbols: MR access flag bits `MTHCA_MPT_FLAG_*`; wrappers for `mthca_ucontext`, `mthca_mr`, `mthca_pd`, `mthca_eq`, `mthca_ah`, `mthca_cq`, `mthca_srq`, `mthca_qp`; lock/refcounting commentary documents CQ/QP lifetime rules.
- Dependencies: RDMA core types, DMA unmap helpers, and internal memfree/UAR types.
- Integration role: structural contract across provider, CQ/QP/SRQ/MR/AH implementations.
- Risks: several structs mix kernel bookkeeping with hardware-facing state; the locking comment is essential because correctness depends on a nontrivial nested-lock and refcount discipline.
- Study notes: Arbel-only and kernel/userspace-specific fields are embedded directly in common structs rather than split by hardware generation.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_qp.c`
- Purpose: implements QP allocation, state transitions, query, WQE buffer sizing/allocation, special QPs, send/receive posting for both Tavor and Arbel, and QP table lifecycle.
- Important symbols: packed hardware contexts `mthca_qp_path`, `mthca_qp_context`, `mthca_qp_param`; posting helpers `get_send_wqe/get_recv_wqe`; transport/state conversion helpers; `mthca_alloc_qp`, `mthca_alloc_sqp`, `mthca_modify_qp`, `mthca_query_qp`, `mthca_tavor_post_*`, `mthca_arbel_post_*`.
- Dependencies: memfree tables and doorbells, CQ/SRQ/MR/UAR subsystems, WQE layout defs from `mthca_wqe.h`, firmware commands such as `MODIFY_QP`, `QUERY_QP`, `CONF_SPECIAL_QP`, `INIT_IB`, and CQ cleanup helpers.
- Integration role: core data-plane engine for RC/UC/UD and special SMI/GSI QPs; provider ops dispatch directly here.
- Risks: this file is concurrency-heavy and hardware-format-heavy. SQ/RQ bookkeeping, doorbell ordering (`wmb()`), CQ/QP lock ordering, memfree vs non-memfree posting semantics, and special-QP port bring-up/bring-down all interact. Bugs here can corrupt queues or deadlock teardown.
- Study notes: userspace QPs skip kernel buffer allocation and only compute layout/offsets; kernel QPs allocate and initialize actual WQE rings. Arbel uses doorbell records plus MMIO, while Tavor relies more directly on MMIO-linked chains.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_reset.c`
- Purpose: performs low-level HCA reset and restores PCI/bridge configuration state afterward.
- Important symbols: `mthca_reset()`, reset register constants `MTHCA_RESET_OFFSET` / `MTHCA_RESET_VALUE`, config save/restore loops, bridge discovery for non-PCIe devices.
- Dependencies: PCI config APIs, optional bridge device handling, BAR0 reset register access via `ioremap`, and capability restore through PCI-X / PCIe helpers.
- Integration role: recovery/bring-up utility for catastrophic reset paths, especially on older Tavor-style hardware that may sit behind a bridge.
- Risks: inherently fragile: assumes device-specific bridge relationship (`device + 2`), skips config dwords 22/23 intentionally, waits for device resurrection with fixed timing, and restores only 256 bytes of config space even though the comment questions full PCIe header restoration.
- Study notes: Tavor bridge restoration includes PCI-X split transaction registers before restoring standard config header, showing hardware sensitivity to transaction-layer state.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_srq.c`
- Purpose: implements shared receive queue allocation, context programming, modify/query, posting, event handling, and teardown for both Tavor and Arbel.
- Important symbols: hardware contexts `mthca_tavor_srq_context` and `mthca_arbel_srq_context`; free-list helper `wqe_to_link()` reuses `next_seg.imm`; `mthca_alloc_srq`, `mthca_free_srq`, `mthca_modify_srq`, `mthca_query_srq`, `mthca_*_post_srq_recv`, `mthca_free_srq_wqe`.
- Dependencies: allocator/table infrastructure, memfree doorbells, mailbox commands (`SW2HW_SRQ`, `HW2SW_SRQ`, `QUERY_SRQ`, `ARM_SRQ`), buffer allocator, and WQE definitions.
- Integration role: exposed through provider SRQ ops only when `MTHCA_FLAG_SRQ` is enabled.
- Risks: free-list correctness is critical; it uses an in-WQE link field that must survive posting/completion semantics. Arbel/Tavor again differ materially in queue shape and doorbell behavior.
- Study notes: memfree/Arbel rounds `max_wr + 1` to a power of two, while Tavor only adds one; reported `max_wr` is always `srq->max - 1`, reflecting the internal sentinel slot.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_uar.c`
- Purpose: manages user access region allocation and its associated kernel doorbell-table initialization.
- Important symbols: `mthca_uar_alloc/free`, `mthca_init_uar_table`, `mthca_cleanup_uar_table`; `uar->pfn` is derived from PCI BAR2 PFN plus allocated index.
- Dependencies: generic allocator and DB-table init/cleanup from memfree support.
- Integration role: used by provider ucontext setup and internal `driver_uar` usage; doorbell subsystem lifetime is tied to UAR table lifetime.
- Risks: reserves `reserved_uars + 1`, implying one extra UAR is held back for kernel/driver use; callers must free consistently since no leak checking exists.
- Study notes: this file is intentionally small because most complexity of UAR-backed doorbells lives in `mthca_memfree.c`.

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_wqe.h`
- Purpose: defines hardware work-queue element segment layouts and helper setters shared by QP/SRQ code.
- Important symbols: flag bits `MTHCA_NEXT_*`, MLX flags, `MTHCA_INVAL_LKEY`, max doorbell batch constants, segment structs (`mthca_next_seg`, UD segs, bind/raddr/atomic/data/mlx segs), and inline helpers `mthca_set_data_seg()` / `_inval()`.
- Dependencies: Linux integer types plus `struct ib_sge` from included users.
- Integration role: binary-layout contract for send/recv WQE construction against HCA firmware/hardware.
- Risks: field packing and bit positions are ABI-critical; mistakes propagate directly into DMA-consumed descriptors.
- Study notes: the invalid sentinel LKey `0x100` is used repeatedly to pre-poison unused SG entries in QP/SRQ buffers.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/Kconfig`
- Purpose: Kconfig entry for the Emulex OneConnect RoCE (`ocrdma`) driver.
- Important symbols/config: `CONFIG_INFINIBAND_OCRDMA` is `tristate`; depends on `ETHERNET`, `NETDEVICES`, `PCI`, `INET`; selects `NET_VENDOR_EMULEX` and `BE2NET`.
- Dependencies: explicit build/runtime tie to the Emulex Ethernet stack and IP networking.
- Integration role: gates compilation of the `ocrdma` low-level RDMA-over-Ethernet driver.
- Risks: selecting `BE2NET` hard-couples this driver to the NIC driver family; no optional SR-IOV or feature flags are exposed here.
- Study notes: help text frames it as InfiniBand-over-Ethernet support, consistent with RoCE positioning.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/Makefile`
- Purpose: build recipe for the `ocrdma` driver objects.
- Important symbols/config: adds Emulex benet include path via `ccflags-y`; builds `ocrdma.o` from `ocrdma_main.o`, `ocrdma_verbs.o`, `ocrdma_hw.o`, `ocrdma_ah.o`, and `ocrdma_stats.o`.
- Dependencies: source-level include dependency on `drivers/net/ethernet/emulex/benet`.
- Integration role: shows that AH handling and stats are separate compilation units under one module.
- Risks: private NIC include dependency means header/API drift in benet can break build compatibility.
- Study notes: only five objects are listed, so major functionality is expected to be concentrated in those files.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma.h`
- Purpose: primary internal header for the Emulex `ocrdma` RoCE driver, defining device attributes, queue/resource objects, object wrappers, and many small helpers.
- Important symbols: version/description strings; `struct ocrdma_dev_attr`, `ocrdma_dev`, `ocrdma_cq`, `ocrdma_qp`, `ocrdma_srq`, `ocrdma_pd`, `ocrdma_mr`, `ocrdma_ucontext`; resource managers like `ocrdma_pd_resource_mgr`; helper accessors and CQE inspection helpers.
- Dependencies: RDMA core, IB address helpers, PCI, locking primitives, `be_roce.h`, and `ocrdma_sli.h`.
- Integration role: central shared data-model header across all `ocrdma` implementation files and likely across NIC/RDMA firmware message code.
- Risks: very broad header surface with many cross-subsystem couplings; ABI-like CQE flag interpretation helpers assume hardware bit layout from unseen headers. `ocrdma_get_asic_type()` lazily reads PCI config into cached state, so call ordering may matter.
- Study notes: unlike `mthca`, this driver is Ethernet/RoCE-oriented, so AH resolution, SGID locking, VLAN/PFC state, and AIC stats are first-class device fields.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_ah.c`
- Purpose: implements AH creation/query/destruction and simple MAD processing for `ocrdma`.
- Important symbols: `ocrdma_hdr_type_to_proto_num()`, `set_av_attr()` builds Ethernet/VLAN plus IPv4 or GRH headers into hardware AV memory, `ocrdma_create_ah()`, `ocrdma_query_ah()`, and `ocrdma_process_mad()` (performance-management reply path).
- Dependencies: neighbor/network headers, RDMA GID/address helpers, driver AV allocation/free helpers, VLAN/PFC state in `struct ocrdma_dev`, and AH ID export to userspace via `uctx->ah_tbl`.
- Integration role: translates RDMA AH attributes into RoCE Ethernet encapsulation metadata consumed by hardware send path.
- Risks: protocol/header selection is sensitive to `rdma_gid_attr_network_type`; VLAN fallback behavior may silently force VLAN 0 when PFC is enabled; `ocrdma_query_ah()` reconstructs attributes from packed AV contents and assumes exact header placement depending on VLAN-valid bit.
- Study notes: for IPv4 encapsulation, SGID/DGID are converted through `rdma_gid2ip`; otherwise a custom GRH-like structure is written after the Ethernet header.

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_ah.h`
- Purpose: AH-specific constants and function declarations for `ocrdma`.
- Important symbols: AH ID and userspace-encoding masks/shifts (`OCRDMA_AH_ID_MASK`, VLAN-valid and L3-type bit positions), prototypes for create/destroy/query/process_mad.
- Dependencies: consumers need matching interpretation of AH table entries written in `ocrdma_create_ah()`.
- Integration role: lightweight public interface between AH code and other `ocrdma` compilation units.
- Risks: bitfield constants encode userspace-visible packed metadata; any mismatch with readers would break AH lookup semantics.
- Study notes: `OCRDMA_AH_L3_TYPE_SHIFT` at bit 29 leaves the high bits of a 32-bit exported value for metadata rather than pure AH ID.
