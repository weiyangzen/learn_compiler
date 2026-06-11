# Research: sources/bpf-next/include/rdma/ib_verbs.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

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
