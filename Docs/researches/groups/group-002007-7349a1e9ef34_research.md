## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.c`
Purpose: interval-set management for uSNIc UIO mappings, built on Linux `INTERVAL_TREE_DEFINE` over `struct usnic_uiom_interval_node`. It computes uncovered subranges, inserts overlapping ranges by splitting/merging nodes, and decrements/removes ranges via reference counts.

Important symbols: `usnic_uiom_get_intervals_diff()`, `usnic_uiom_insert_interval()`, `usnic_uiom_remove_interval()`, `find_intervals_intersection_sorted()`, and the generated `usnic_uiom_interval_tree_*` API. Nodes carry `start`, `last`, `flags`, and `ref_cnt`; overlap matching can be filtered with `FLAGS_EQUAL(..., flag_mask)`.

Dependencies/integration: relies on Linux rbtree/list helpers, `interval_tree_generic.h`, and the node layout from the companion header. The implementation removes intersecting nodes from the tree, replaces them with split fragments, then reinserts the new pieces.

Risks/study notes: no locking is present, so callers must serialize tree access. The code allocates with `GFP_ATOMIC`, suggesting it may run in constrained contexts. `last + 1` arithmetic appears in multiple paths, so boundary behavior at maximum `unsigned long` deserves attention.

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_uiom_interval_tree.h`
Purpose: public API and node definition for the uSNIc interval tree helper. It exposes the generated interval-tree primitives plus higher-level set operations.

Important symbols: `struct usnic_uiom_interval_node`, with embedded `rb_node`, `list_head`, `start/last`, cached `__subtree_last`, `ref_cnt`, and `flags`. Public helpers are `usnic_uiom_insert_interval()`, `usnic_uiom_remove_interval()`, `usnic_uiom_get_intervals_diff()`, and `usnic_uiom_put_interval_set()`.

Dependencies/integration: includes `<linux/rbtree.h>` and assumes the generated symbols from `INTERVAL_TREE_DEFINE` exist in the C file. The comments document ownership: callers freeing `removed`/`diff_set` nodes is part of the contract.

Risks/study notes: this header defines behavior in comments that the C file depends on, especially sorted diff results and caller-managed frees. It is a small ABI surface for the uSNIc memory-mapping subsystem.

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_vnic.c`
Purpose: resource discovery/allocation layer for Cisco usNIC virtual NICs. It wraps `vnic_dev`, PCI BAR mappings, and per-resource ownership tracking for WQ/RQ/CQ/interrupt resources.

Important symbols: `struct usnic_vnic`, `_to_vnic_res_type()`, `usnic_vnic_get_resources()`, `usnic_vnic_put_resources()`, `usnic_vnic_alloc()`, `usnic_vnic_free()`, and resource-spec helpers such as `usnic_vnic_res_spec_satisfied()`. Resource chunks track total/free counts and individual `usnic_vnic_res` objects with `owner` pointers.

Dependencies/integration: depends on PCI helpers, `vnic_dev`/`vnic_resource` APIs, and the enum/table macros from `usnic_vnic.h`. Discovery maps MMIO BARs, registers the vNIC device, queries firmware resource counts, and exposes them to higher usNIC layers.

Risks/study notes: concurrency is limited to `res_lock` around resource ownership, so higher-level object lifetime still matters. Error unwinding is manual and spans BAR mappings, `vnic_dev`, and per-resource allocations. `usnic_vnic_get_index()` uses `devfn - 1`, which is device-layout-specific and worth validating against surrounding driver assumptions.

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_vnic.h`
Purpose: type definitions and public interface for the usNIC vNIC resource manager. It defines the usNIC-to-vNIC resource taxonomy and the allocation/query API.

Important symbols: macro-generated `enum usnic_vnic_res_type`, `struct usnic_vnic_res`, `struct usnic_vnic_res_chunk`, `struct usnic_vnic_res_spec`, and the allocation/query functions declared below. `USNIC_VNIC_RES_TYPES` is the key configuration macro tying local resource kinds to underlying `vnic_res_type` values and human-readable descriptions.

Dependencies/integration: includes PCI and `vnic_dev.h`. Other driver code uses these declarations to reason about available queue, completion, and interrupt resources and to dump/debug them.

Risks/study notes: the enum ordering and macro expansion are effectively part of the internal ABI; `chunks[type]` indexing in the C file assumes they stay aligned. `USNIC_VNIC_RES_TYPE_EOL` acts as a sentinel and is used specially in loops.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/Kconfig`
Purpose: build-time enablement for the VMware paravirtual RDMA driver. It creates `CONFIG_INFINIBAND_VMWARE_PVRDMA` as a tristate.

Important configuration: depends on `NETDEVICES`, `ETHERNET`, `PCI`, `INET`, and `VMXNET3`, reflecting the driver’s pairing with VMware’s virtual NIC. The help text states the RDMA adapter relies on VMXNet3 for Ethernet capabilities.

Integration role: gates compilation of the `vmw_pvrdma` module in the enclosing RDMA hardware tree.

Risks/study notes: dependency on `VMXNET3` is substantive, not incidental; the driver later locates a paired vmxnet3 PCI function at runtime.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/Makefile`
Purpose: kernel build wiring for the VMware PVRDMA module.

Important configuration: `obj-$(CONFIG_INFINIBAND_VMWARE_PVRDMA) += vmw_pvrdma.o` and `vmw_pvrdma-y := ...` list the compilation units. The object list shows the subsystem split: command transport, CQ, doorbell/UAR, probe/main, misc/page-dir helpers, MR, QP, SRQ, and verbs glue.

Integration role: ties Kconfig enablement to the final linked module.

Risks/study notes: the file list is a useful map of code ownership boundaries; missing source here would silently drop functionality from the module.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma.h`
Purpose: central private header for the PVRDMA driver. It defines core device/object structs, inline MMIO helpers, ring/page-dir helpers, and many enum-conversion shims between Linux RDMA types and VMware wire/ABI types.

Important symbols: `struct pvrdma_dev`, `pvrdma_cq`, `pvrdma_qp`, `pvrdma_srq`, `pvrdma_user_mr`, `pvrdma_ucontext`, `pvrdma_page_dir`, plus `to_vdev()`/`to_vcq()`/`to_vqp()` accessors. Inline helpers include register and UAR writes, page-directory pointer calculation, bitmasking via `PVRDMA_MASK()`, and verb enum translations such as `ib_wr_opcode_to_pvrdma()` and `pvrdma_wc_opcode_to_ib()`.

Dependencies/integration: includes RDMA core headers, the userspace ABI header `vmw_pvrdma-abi.h`, and internal headers `pvrdma_ring.h`, `pvrdma_dev_api.h`, and `pvrdma_verbs.h`. Nearly every `.c` file includes this header, so it is the main internal contract.

Risks/study notes: many enum conversions are raw casts, so compatibility assumes Linux and VMware enum numbering stay aligned. Fallback mappings often default to a valid-looking value rather than failing, which can hide backend/API drift.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cmd.c`
Purpose: serialized command submission path from driver to device firmware/backend. It writes requests into a shared command slot, rings a register, waits for a completion interrupt, and validates the response code.

Important symbols: `PVRDMA_CMD_TIMEOUT`, `pvrdma_cmd_post()`, and `pvrdma_cmd_recv()`. `cmd_sema` enforces single in-flight command semantics; `cmd_lock` protects shared command/response slots.

Dependencies/integration: uses the slot pointers and completion in `struct pvrdma_dev`, plus register offsets from `pvrdma_dev_api.h`. All object-management code funnels backend RPCs through this file.

Risks/study notes: timeout and `-ERESTARTSYS` both become `-ETIMEDOUT`, which simplifies callers but loses detail. `BUILD_BUG_ON(sizeof(union pvrdma_cmd_req) != sizeof(struct pvrdma_cmd_modify_qp))` shows the union size assumption depends on `modify_qp` being the largest request.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cq.c`
Purpose: completion queue creation, destruction, notification arming, polling, and CQE flushing for QP teardown/reset.

Important symbols: `pvrdma_req_notify_cq()`, `pvrdma_create_cq()`, `pvrdma_destroy_cq()`, `pvrdma_poll_cq()`, `_pvrdma_flush_cqe()`, and internal `pvrdma_poll_one()`. The code supports both kernel and userspace CQs, with a page-directory-backed ring and optional user `umem`.

Dependencies/integration: depends on the command layer, page-directory helpers, ring helpers from `pvrdma_ring.h`, and CQ tables in `struct pvrdma_dev`. Completion interrupts in `pvrdma_main.c` dispatch to `ibcq.comp_handler`, while active polling reads CQEs directly here.

Risks/study notes: indexing into `dev->cq_tbl` is inconsistent: insertion uses `% max_cq`, but destruction clears `dev->cq_tbl[vcq->cq_handle]` directly. Refcount/completion-based teardown is carefully arranged to race safely with interrupt paths; that is the main lifecycle logic to study.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_dev_api.h`
Purpose: device-facing ABI and hardware contract definitions for PVRDMA. It contains register offsets, capability/version macros, command/response structures, event structures, shared-region layout, and page-directory format.

Important symbols: `PVRDMA_VERSION`, `PVRDMA_SUPPORTED()`, `struct pvrdma_device_shared_region`, `struct pvrdma_device_caps`, `enum pvrdma_device_ctl`, command enums, and `union pvrdma_cmd_req/resp`. `#pragma pack(push, 1)` on the shared region makes layout stability explicit.

Dependencies/integration: included by the private header and consumed throughout the driver for MMIO, firmware negotiation, and command marshaling. This is the closest thing here to a device ABI definition.

Risks/study notes: version/capability checks are narrow and encode specific supported transitions, especially around RoCE v1/v2 and 64-bit UAR PFNs. Because the command structs are shared-memory ABI, field ordering and packing are critical.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_doorbell.c`
Purpose: user access region (UAR) index allocation and release. It maintains a bitmap-backed ID table for doorbell pages.

Important symbols: `pvrdma_uar_table_init()`, `pvrdma_uar_table_cleanup()`, `pvrdma_uar_alloc()`, `pvrdma_uar_free()`, and `struct pvrdma_id_table`. The implementation reserves UAR index 0 for the device.

Dependencies/integration: uses device capability `max_uar` and PCI BAR2 start address to compute a per-context PFN. User contexts obtain a UAR through this file and then expose it via `mmap`.

Risks/study notes: `max_uar` must be a power of two or initialization fails. The `top`/`last` rotation logic is subtle and is worth checking if ID reuse or starvation bugs are suspected.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_main.c`
Purpose: driver entrypoint, PCI probe/remove, interrupt handling, device registration, shared-region setup, paired-netdev handling, and async event dispatch.

Important symbols: `pvrdma_pci_probe()`, `pvrdma_pci_remove()`, `pvrdma_register_device()`, interrupt handlers `pvrdma_intr0_handler()`/`pvrdma_intr1_handler()`/`pvrdma_intrx_handler()`, and the `ib_device_ops` tables. It also exposes sysfs attributes `hca_type`, `hw_rev`, and `board_id`.

Dependencies/integration: ties together PCI/MMIO, DMA-coherent shared structures, ring/page-dir helpers, UAR management, command transport, netdevice notifier flow, and the RDMA core registration path. Runtime pairing with vmxnet3 is done by matching bus/slot and looking up function 0.

Risks/study notes: probe/remove unwind paths are large and order-sensitive. CQ/QP/SRQ event dispatch uses refcounts to tolerate concurrent destruction. The driver refuses unsupported backend versions via `PVRDMA_SUPPORTED()`, so version negotiation is central to bring-up.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_misc.c`
Purpose: utility implementations for page-directory management and RDMA/ABI structure conversion.

Important symbols: `pvrdma_page_dir_init()`, `pvrdma_page_dir_cleanup()`, `pvrdma_page_dir_insert_dma()`, `pvrdma_page_dir_insert_umem()`, `pvrdma_page_dir_insert_page_list()`, and conversion helpers such as `pvrdma_qp_cap_to_ib()`, `rdma_ah_attr_to_pvrdma()`, and `ib_gid_type_to_pvrdma()`.

Dependencies/integration: the page-directory helpers underpin CQs, QPs, SRQs, MRs, and the async/CQ notification rings. The conversion helpers are shared by verbs and command-building code.

Risks/study notes: `pvrdma_page_dir_init()` collapses all failures to `-ENOMEM`, even when the initial cause is range validation. The page-directory format is two-level but currently fixed to one directory page; comments in the ABI header explain the addressing math.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_mr.c`
Purpose: memory region lifecycle for DMA MRs, user-registered MRs, and fast-reg/alloc MRs.

Important symbols: `pvrdma_get_dma_mr()`, `pvrdma_reg_user_mr()`, `pvrdma_alloc_mr()`, `pvrdma_dereg_mr()`, `pvrdma_map_mr_sg()`, and the internal `pvrdma_set_page()` callback. Each MR is represented as `struct pvrdma_user_mr`, even for kernel/DMA cases.

Dependencies/integration: uses `ib_umem`, page-directory helpers, the command path, and PD handles from `pvrdma_verbs.c`. Fast registration later consumes the page list written into `mr->pdir`.

Risks/study notes: `pvrdma_map_mr_sg()` only fills `mr->pages`; hardware publication happens later through QP send WQEs. Teardown always returns success after logging backend errors, so upper layers cannot distinguish partial cleanup failures.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_qp.c`
Purpose: queue pair creation, destruction, state transitions, kernel WQE layout, and send/receive posting.

Important symbols: `pvrdma_create_qp()`, `pvrdma_destroy_qp()`, `pvrdma_modify_qp()`, `pvrdma_query_qp()`, `pvrdma_post_send()`, `pvrdma_post_recv()`, and helpers for CQ locking/flush/reset. Kernel QPs use page-directory-backed SQ/RQ rings; user QPs pin supplied buffers via `ib_umem`.

Dependencies/integration: consumes CQs, optional SRQs, MRs for fast-reg WQEs, ring helpers, page-dir helpers, and the device command API. QP handles are stored in `dev->qp_tbl` for completion and async-event lookup.

Risks/study notes: table indexing is again mixed between `% max_qp` and direct handle indexing on free, mirroring the CQ code. The posting path validates opcodes and SGE counts but otherwise trusts the device/backend to reject state/semantic errors beyond local checks. CQ lock ordering is deliberately handle-based to avoid deadlock during flush/reset.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_ring.h`
Purpose: small ring-index helper library shared by PVRDMA producer/consumer queues.

Important symbols: `struct pvrdma_ring`, `struct pvrdma_ring_state`, `pvrdma_idx_valid()`, `pvrdma_idx()`, `pvrdma_idx_ring_inc()`, `pvrdma_idx_ring_has_space()`, and `pvrdma_idx_ring_has_data()`. The scheme uses a generation bit by allowing indices in `[0, 2*max_elems)`.

Dependencies/integration: used by CQ polling, QP SQ/RQ posting, and async/CQ notification ring processing.

Risks/study notes: correctness assumes `max_elems` is a power of two because masking relies on `max_elems - 1`. This header is performance-critical and encodes the queue semantics the rest of the driver assumes.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_srq.c`
Purpose: shared receive queue support for userspace clients.

Important symbols: `pvrdma_create_srq()`, `pvrdma_query_srq()`, `pvrdma_modify_srq()`, `pvrdma_destroy_srq()`, and `pvrdma_free_srq()`. Creation pins a user buffer, builds a page directory, sends a backend create command, and records the SRQ in `dev->srq_tbl`.

Dependencies/integration: gated by `max_srq` capability and by `pvrdma_main.c` conditionally adding SRQ ops. QPs can reference these SRQs during creation.

Risks/study notes: kernel SRQs are explicitly unsupported. Like CQ/QP code, destruction uses refcount/completion handoff to race with event delivery. Table clearing uses direct `srq_handle` indexing rather than modulo, matching the CQ/QP inconsistency.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.c`
Purpose: RDMA verbs glue outside CQ/QP/SRQ/MR-specific files: device/port queries, GID/P_Key access, ucontext/UAR handling, mmap, PD lifecycle, and address-handle management.

Important symbols: `pvrdma_query_device()`, `pvrdma_query_port()`, `pvrdma_query_gid()`, `pvrdma_query_pkey()`, `pvrdma_alloc_ucontext()`, `pvrdma_dealloc_ucontext()`, `pvrdma_mmap()`, `pvrdma_alloc_pd()`, `pvrdma_dealloc_pd()`, `pvrdma_create_ah()`, and `pvrdma_destroy_ah()`.

Dependencies/integration: speaks both to RDMA core and to the backend command path, while also consuming doorbell/UAR state and the cached `sgid_tbl`. This file fills many entries in `ib_device_ops` registered from `pvrdma_main.c`.

Risks/study notes: `pvrdma_query_device()` rejects any non-empty udata lengths, so its ABI is intentionally strict. GID table management is software-cached and updated via bind/unbind commands, so consistency depends on notifier flow and successful command completion.

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.h`
Purpose: VMware-side verb and attribute definitions plus function prototypes for the driver’s verbs implementation.

Important symbols: `union pvrdma_gid`, enums for link layer, MTU, port state, port flags, QP state/type, send/access flags, and structs like `pvrdma_port_attr`, `pvrdma_ah_attr`, `pvrdma_qp_attr`, and `pvrdma_srq_attr`. The function declarations mirror the implementation split across the PVRDMA source files.

Dependencies/integration: included by both the device ABI header and private driver header. It formalizes the data structures exchanged in commands and used in conversions.

Risks/study notes: bit enums such as `PVRDMA_QP_ATTR_MASK_MAX` and `PVRDMA_ACCESS_FLAGS_MAX` are used for mask truncation in inline helpers, so extending them changes runtime masking behavior.

## `sources/bpf-next/drivers/infiniband/sw/Makefile`
Purpose: top-level build wiring for software RDMA providers.

Important configuration: conditionally builds `rdmavt/`, `rxe/`, and `siw/` based on their Kconfig symbols.

Integration role: places `rdmavt` alongside other software providers in the RDMA subsystem.

Risks/study notes: useful only as build topology; it shows `rdmavt` is a shared library-style provider rather than a hardware-specific driver.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/Kconfig`
Purpose: Kconfig entry for the RDMA verbs transport library (`rdmavt`).

Important configuration: tristate, depends on `INFINIBAND_VIRT_DMA`, `X86_64`, and `PCI`. The help text frames it as a common software verbs provider.

Integration role: enables the reusable transport library used by drivers such as Intel software-backed or hybrid RDMA implementations.

Risks/study notes: the `X86_64` dependency is explicit here; consumers outside that architecture are excluded at build time.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/Makefile`
Purpose: kernel build file for `rdmavt`.

Important configuration: links `vt.o ah.o cq.o mad.o mcast.o mmap.o mr.o pd.o qp.o rc.o srq.o trace.o` into `rdmavt.o`, and adds `CFLAGS_trace.o = -I$(src)` for trace definitions.

Integration role: reveals the subsystem decomposition and that tracing is a first-class part of the library.

Risks/study notes: this is the best quick map of implemented library areas even though several listed files are not in the provided subset.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/ah.c`
Purpose: generic address-handle validation and lifecycle for `rdmavt`.

Important symbols: `rvt_check_ah()`, `rvt_create_ah()`, `rvt_destroy_ah()`, `rvt_modify_ah()`, `rvt_query_ah()`. The code validates port, rate, and GRH SGID index, then optionally defers to a driver callback.

Dependencies/integration: uses `struct rvt_dev_info` callbacks (`driver_f.check_ah`, `notify_new_ah`) and RDMA core AH helpers. This is reusable library logic layered over per-driver policy hooks.

Risks/study notes: allocation accounting is just a protected counter; the AH object itself is supplied by the RDMA core allocation path. Validation is intentionally shallow unless the lower driver overrides it.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/ah.h`
Purpose: public prototypes for the `rdmavt` AH helpers.

Important symbols: declarations for create/destroy/modify/query AH.

Dependencies/integration: includes `<rdma/rdma_vt.h>` and is consumed by the library and its drivers.

Risks/study notes: minimal surface; behavior lives entirely in `ah.c`.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/cq.c`
Purpose: generic completion queue implementation for `rdmavt`, supporting both kernel and userspace queues, notification, resize, and deferred completion callbacks.

Important symbols: `rvt_cq_enter()`, `rvt_create_cq()`, `rvt_destroy_cq()`, `rvt_req_notify_cq()`, `rvt_resize_cq()`, `rvt_poll_cq()`, `rvt_driver_cq_init()`, and `rvt_cq_exit()`. Completion callbacks run on a dedicated high-priority per-CPU workqueue via `send_complete()`.

Dependencies/integration: uses RDMA UAPI atomic head/tail accessors for user queues, `rvt_mmap_info` for mmap exposure, and driver params in `rvt_dev_info`. It is shared infrastructure for providers built on `rdmavt`.

Risks/study notes: user head/tail are treated as potentially corrupted and sanitized on every path. CQ overflow triggers an async CQ error event and latches `cq_full`. Resize carefully copies live entries while holding the CQ lock.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/cq.h`
Purpose: prototypes for the `rdmavt` CQ subsystem.

Important symbols: declarations for create/destroy/notify/resize/poll and global init/exit.

Dependencies/integration: includes `rdma_vt.h` and `rdmavt_cq.h`, so it bridges internal and exported queue types.

Risks/study notes: a small API surface over a relatively stateful implementation.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mad.c`
Purpose: MAD-agent support and default MAD-processing behavior for `rdmavt`.

Important symbols: `rvt_process_mad()`, `rvt_create_mad_agents()`, `rvt_free_mad_agents()`, and `rvt_send_mad_handler()`. The default `rvt_process_mad()` returns failure, intentionally requiring real drivers to provide class-specific MAD behavior if needed.

Dependencies/integration: uses `ib_register_mad_agent()`/`ib_unregister_mad_agent()` and optional driver callbacks for agent lifecycle notification. Each port gets an SMI MAD agent.

Risks/study notes: this file is mostly framework glue; the important observation is that MAD support is opt-in/driver-specific beyond agent creation.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mad.h`
Purpose: prototypes for MAD handling and MAD-agent lifecycle.

Important symbols: declarations matching `mad.c`.

Dependencies/integration: included by the library and likely driver registration code.

Risks/study notes: minimal, purely declarative.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mcast.c`
Purpose: multicast membership tracking for QPs in `rdmavt`, using a per-port RB tree of multicast groups and RCU-protected QP lists.

Important symbols: `rvt_driver_mcast_init()`, `rvt_attach_mcast()`, `rvt_detach_mcast()`, `rvt_mcast_find()`, `rvt_mcast_tree_empty()`, and internal alloc/free helpers. `struct rvt_mcast` entries are keyed by MGID plus MLID.

Dependencies/integration: depends on `rvt_qp` lifetime helpers, per-port state in `rvt_ibport`, and device limits like `max_mcast_grp` and `max_mcast_qp_attach`. It is shared library code used by drivers exposing multicast-capable verbs.

Risks/study notes: detach waits on a refcounted grace condition in addition to RCU list deletion, so teardown logic is subtle. Return codes from `rvt_mcast_add()` are semantic (`EEXIST`, `ESRCH`, `EINVAL`, `ENOMEM`) and drive nuanced attach behavior.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mcast.h`
Purpose: prototypes for the `rdmavt` multicast helpers.

Important symbols: init, attach, detach, and tree-empty queries.

Dependencies/integration: included wherever the transport library manages multicast state.

Risks/study notes: small API; the concurrency model is entirely in `mcast.c`.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mmap.c`
Purpose: shared mmap infrastructure for `rdmavt` objects exposed to userspace, such as CQs and possibly other queue objects.

Important symbols: `rvt_mmap_init()`, `rvt_mmap()`, `rvt_create_mmap_info()`, `rvt_update_mmap_info()`, `rvt_release_mmap_info()`, and VMA callbacks `rvt_vma_open()`/`rvt_vma_close()`. Offsets below `MMAP_OFFSET_START` are reserved for driver-specific mappings.

Dependencies/integration: uses per-device pending mmap lists and mmap-offset allocation stored in `struct rvt_dev_info`. `rvt_create_cq()` in this subset is a direct consumer.

Risks/study notes: mmap offsets are allocated one page apart regardless of object size; the actual mapped size lives in `ip->size`. Pending mmap list ownership and kref lifetime are central to avoiding use-after-free between object destruction and VMA close.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mmap.h`
Purpose: declarations for the generic `rdmavt` mmap support.

Important symbols: init, release, mmap, create, and update helpers.

Dependencies/integration: tied to `struct rvt_mmap_info` and `struct rvt_dev_info` from `rdma_vt.h`.

Risks/study notes: no standalone logic; it exposes the user-mapping control plane used by several object types.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mr.c`
Purpose: generic memory-region implementation for `rdmavt`, including lkey/rkey allocation, DMA MR support, user MR registration, FRMR-like alloc/map flow, and SGE/rkey validation.

Important symbols: `rvt_driver_mr_init()`, `rvt_get_dma_mr()`, `rvt_reg_user_mr()`, `rvt_dereg_mr()`, `rvt_alloc_mr()`, `rvt_map_mr_sg()`, `rvt_fast_reg_mr()`, `rvt_invalidate_rkey()`, `rvt_lkey_ok()`, and `rvt_rkey_ok()`. The lkey table is RCU-protected and indexed by high bits of the 32-bit key.

Dependencies/integration: uses `ib_umem`, scatterlist iteration, RCU, per-CPU refs, and `rvt_qp_iter()` cleanup callbacks to invalidate lingering QP references during deregistration. This is central reusable transport logic for memory access validation.

Risks/study notes: key publication/freeing is carefully ordered with `rcu_assign_pointer()` and `lkey_published` checks. Deregistration can return `-EBUSY` after timeout if references remain, unlike PVRDMA which tends to hide cleanup failures. Zero `lkey/rkey` is a special unrestricted DMA MR path for kernel PDs only.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/mr.h`
Purpose: `rdmavt` MR type wrapper and MR-related function prototypes.

Important symbols: `struct rvt_mr`, `to_imr()`, and the exported MR operations.

Dependencies/integration: wraps `struct rvt_mregion` from `rdma_vt.h` and is used by the MR implementation and callers.

Risks/study notes: `struct rvt_mregion mr` must be last, which is a layout constraint worth preserving.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/pd.c`
Purpose: generic protection-domain allocation accounting for `rdmavt`.

Important symbols: `rvt_alloc_pd()` and `rvt_dealloc_pd()`. Allocation enforces the device-advertised `max_pd` limit and tags the PD as user or kernel based on `udata`.

Dependencies/integration: uses `struct rvt_dev_info` counters and the `rvt_pd` wrapper from `rdma_vt.h`.

Risks/study notes: intentionally simple; the main state is just the protected allocation counter and `pd->user`.

## `sources/bpf-next/drivers/infiniband/sw/rdmavt/pd.h`
Purpose: prototypes for `rdmavt` PD allocation/deallocation.

Important symbols: `rvt_alloc_pd()` and `rvt_dealloc_pd()` declarations.

Dependencies/integration: included by the transport library and drivers using its PD helpers.

Risks/study notes: no independent behavior; serves as a small public interface for the PD accounting layer.
