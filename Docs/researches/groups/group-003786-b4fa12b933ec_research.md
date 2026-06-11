## `sources/bpf-next/include/linux/mlx5/mlx5_ifc_fpga.h`
- Purpose: layout header for MLX5 FPGA-related firmware/register interface objects. The `*_bits` structs are PRM-style bitfield maps, not normal C data models.
- Important symbols: `mlx5_ifc_fpga_cap_bits`, nested `mlx5_ifc_fpga_shell_caps_bits`, `mlx5_ifc_fpga_ctrl_bits`, `mlx5_ifc_fpga_access_reg_bits`, `mlx5_ifc_fpga_qpc_bits`, and the create/modify/query/destroy QP command in/out structs.
- Configuration/ABI details: all fields are width-encoded `u8` arrays, so offsets and reserved regions are part of the ABI. `MLX5_FPGA_ACCESS_REG_SIZE_MAX` caps register payloads at 64 bytes. `data[0][0x8]` is a flexible trailing payload.
- Dependencies: relies on MLX5 command packing/unpacking conventions defined elsewhere, plus kernel integer types. It is clearly meant to be consumed by `MLX5_GET/SET`-style macros rather than direct field access.
- Integration role: defines firmware-visible contracts for FPGA capability discovery, control operations (`LOAD`, `RESET`, `FLASH_SELECT`, sandbox controls), FPGA register access, FPGA QP lifecycle, QP counters, and async error/QP error events.
- Risks: any change to field widths, reserved gaps, or enum values breaks hardware/firmware compatibility. The header exposes only one FPGA QP service type (`RC`), so consumers must not assume broader transport coverage. Address and counter fields are wide and layout-sensitive.
- Study notes: read this together with MLX5 command builders/parsers. The command structs mirror standard mailbox input/output framing, while `field_select` in modify-QP likely controls partial updates and deserves attention in call sites.

## `sources/bpf-next/include/linux/mlx5/mlx5_ifc_vdpa.h`
- Purpose: PRM layout for MLX5 vDPA/virtio queue objects and queue counters.
- Important symbols: queue event mode enums, split/packed virtio queue type enums and capability masks, `mlx5_ifc_virtio_q_bits`, `mlx5_ifc_virtio_net_q_object_bits`, modify-mask constants such as `MLX5_VIRTQ_MODIFY_MASK_*`, object states, and `mlx5_ifc_virtio_q_counters_bits`.
- Configuration/ABI details: `modify_field_select[0x40]` and the 64-bit `MLX5_VIRTQ_MODIFY_MASK_*` values are the key update protocol. Queue feature bits are split across `queue_feature_bit_mask_12_3` and `queue_feature_bit_mask_2_0`, which is easy to mishandle.
- Dependencies: depends on `BIT()`, `u64`, and general-object command header structs defined elsewhere (`mlx5_ifc_general_obj_*`). This file is an extension of the generic MLX5 object-command framework.
- Integration role: used to create/query/modify/destroy virtio net queue objects, represent virtio descriptor ring addresses and mkeys, configure dirty-page logging, and expose hardware queue counters for telemetry/debugging.
- Risks: the header is layout-critical and mixes queue transport state, memory registration IDs/offsets, dirty bitmap state, and feature negotiation fields. Bugs here are likely silent firmware command failures or guest I/O corruption.
- Study notes: focus on how `event_qpn_or_msix`, `full_emulation`, `virtio_version_1_0`, descriptor addresses, and dirty bitmap fields are populated. The `NONE = 0xffffffff` sentinel is explicitly out-of-band and meant for software-side state tracking.

## `sources/bpf-next/include/linux/mlx5/mpfs.h`
- Purpose: tiny feature gate for MPFS MAC programming support.
- Important symbols: `mlx5_mpfs_add_mac()` and `mlx5_mpfs_del_mac()`.
- Configuration details: behavior is controlled entirely by `CONFIG_MLX5_MPFS`. When disabled, both APIs compile to inline no-op success stubs returning `0`.
- Dependencies: only a forward declaration of `struct mlx5_core_dev` plus `u8 *mac`.
- Integration role: gives callers a uniform API regardless of build configuration, avoiding `#ifdef` at call sites.
- Risks: the stubbed success path can hide missing feature support if callers interpret `0` as “MAC definitely programmed” rather than “feature unavailable but ignored”.
- Study notes: check callers for whether MPFS is optional or security/forwarding-critical. The API uses mutable `u8 *mac`, though it likely semantically consumes a 6-byte address.

## `sources/bpf-next/include/linux/mlx5/port.h`
- Purpose: public MLX5 port-management declarations for link capabilities, module IDs, and MTU/PTYS queries.
- Important symbols: module IDs (`SFP`, `QSFP`, `QSFP28`, `DSFP`), auto-negotiation status enum, EEPROM/I2C constants, `mlx5e_link_mode`, `mlx5e_ext_link_mode`, connector types, PTYS width flags, `MLX5E_PROT_MASK()`, and `MLX5_GET_ETH_PROTO()`.
- Dependencies: includes `<linux/mlx5/driver.h>` and expects MLX5 register helpers such as `MLX5_GET`.
- Integration role: bridges higher-level drivers to low-level port capability queries and port configuration commands, especially for Ethernet link mode decoding and Infiniband operational queries.
- Risks: the link-mode enums are ordinal indices used with bitmasks, so reordering would break protocol masks. `MLX5_GET_ETH_PROTO()` conditionally switches between extended and legacy field names; users must know which register view they queried.
- Study notes: treat the enums as firmware-defined catalog values, not arbitrary software enums. The function surface suggests read/modify operations are split between PTYS, IB port state, MTU, and VL hardware capabilities.

## `sources/bpf-next/include/linux/mlx5/qp.h`
- Purpose: central MLX5 queue-pair/WQE header covering transport states, op parameters, work queue element layout, address vectors, memory registration segments, and core QP objects.
- Important symbols: `enum mlx5_qp_optpar`, `enum mlx5_qp_state`, QP service types (`RC`, `UC`, `UD`, raw Ethernet, UMR, PTP, etc.), WQE sizing constants, control/fence bits, and the many wire-layout structs like `mlx5_wqe_ctrl_seg`, `mlx5_wqe_eth_seg`, `mlx5_av`, `mlx5_wqe_data_seg`, `mlx5_wqe_umr_ctrl_seg`, `mlx5_bsf`, `mlx5_mtt/klm/ksm`.
- Configuration/ABI details: these structs are hardware-facing descriptors with explicit endianness types (`__be32`, `__be64`). `struct_group(trailer, ...)` in `mlx5_wqe_ctrl_seg` preserves grouping/offset semantics. Inline helpers stringify QP types/states and compute default timestamp mode.
- Dependencies: includes MLX5 device/driver headers and indirectly IB types (`struct ib_ah`). Also depends on capability helpers like `mlx5_get_roce_state()`, `MLX5_CAP_ROCE()`, and timestamp-format constants defined elsewhere.
- Integration role: this is the shared contract between MLX5 core, RDMA/Ethernet paths, and firmware-facing send/receive queue construction. `mlx5_core_qp` and `mlx5_core_dct` are the software resource wrappers around these transport objects.
- Risks: this header mixes many unrelated transport and offload modes, so consumers must select only valid segment combinations. Layout or endian mistakes here become device command/data-path bugs. There is at least one user-visible typo-like mapping: `MLX5_QP_ST_UC` stringifies to `"C"`, which is worth verifying in callers/tests.
- Study notes: study it in layers: state/option enums first, then WQE segment formats, then software wrapper structs. Pay attention to which segments are normal data-path descriptors versus mailbox/query object representations.

## `sources/bpf-next/include/linux/mlx5/rsc_dump.h`
- Purpose: interface for MLX5 resource-dump iteration.
- Important symbols: `enum mlx5_sgmt_type`, `struct mlx5_rsc_key`, opaque `struct mlx5_rsc_dump_cmd`, and the API trio `mlx5_rsc_dump_cmd_create()`, `mlx5_rsc_dump_cmd_destroy()`, `mlx5_rsc_dump_next()`.
- Configuration/ABI details: the segment-type enum covers hardware contexts, buffers, PRM query snapshots, menu, and terminate marker. `mlx5_rsc_key` carries a dump selector plus object indices/counts and requested size.
- Dependencies: includes `<linux/mlx5/driver.h>` and uses `struct page` in the iteration API.
- Integration role: provides a paged iterator over firmware/resource dump data, likely for diagnostics, crash analysis, or devlink-style introspection.
- Risks: callers must manage the opaque command lifetime and iterate until termination correctly. The semantic meaning of `index1/index2/num_of_obj1/num_of_obj2/size` is entirely type-dependent.
- Study notes: inspect implementation/callers for how `MLX5_SGMT_TYPE_MENU` is used to discover supported dump items and how `size` is negotiated across `mlx5_rsc_dump_next()` calls.

## `sources/bpf-next/include/linux/mlx5/transobj.h`
- Purpose: prototypes for MLX5 transport-object lifecycle management plus hairpin abstractions.
- Important symbols: alloc/dealloc transport domain APIs, create/modify/query/destroy functions for RQ/SQ/TIR/TIS/RQT, `struct mlx5_hairpin_params`, `struct mlx5_hairpin`, and hairpin create/destroy helpers.
- Dependencies: includes `<linux/mlx5/driver.h>`, uses `u32/u16/bool`, and depends on `struct mlx5_core_dev`.
- Integration role: this is the software-facing control plane for transport objects used by netdev/RDMA subsystems. The `u32 *in/out` command buffers show that call sites construct raw MLX5 command mailboxes externally.
- Risks: buffer ownership and sizing are caller-managed for most APIs, so misuse is easy. Hairpin state spans two devices (`func_mdev`, `peer_mdev`) and explicitly tracks `peer_gone`, which implies teardown races matter.
- Study notes: follow the hairpin path separately from basic SQ/RQ/TIR/TIS flows. The header suggests a thin wrapper over firmware commands rather than rich type-safe object builders.

## `sources/bpf-next/include/linux/mlx5/vport.h`
- Purpose: public API for MLX5 vport management across PF/VF/ECPF/uplink contexts.
- Important symbols: `MLX5_VPORT_MANAGER()` capability macro, inline-mode enum, fixed vport-number enum, and a broad set of query/modify APIs for admin state, MAC, MTU, GUIDs, VLANs, promiscuous mode, RoCE enablement, counters, local loopback, multiport affiliation, other-function caps, and VHCA ID.
- Dependencies: includes MLX5 driver/device headers and uses types like `union ib_gid`, `struct mlx5_hca_vport_context`, `enum mlx5_list_type`, and `ETH_ALEN` from elsewhere.
- Integration role: central control surface for NIC virtualization and management-plane features. The macro constrains “vport manager” behavior to Ethernet PFs with the relevant capability bit.
- Risks: many APIs take both `vport` and `other_vport`/`opmod` style selectors, so call-site confusion is plausible. The fixed vport numbering is ABI-relevant and must remain stable. Some helpers return raw `u64` values while most return error codes, so call patterns differ.
- Study notes: separate NIC-vport functions from HCA-vport functions when tracing usage. The multiport affiliation APIs imply cross-device coordination beyond simple per-vport state mutation.

## `sources/bpf-next/include/linux/mm.h`
- Purpose: the primary core-MM public header. It defines MM/VMA flags, page-fault structures and ops, folio/page helpers, pinning/refcount rules, page-table allocation helpers, mapping/unmapping APIs, and a large amount of configuration-dependent inline behavior.
- Important symbols/configuration: `_totalram_pages` helpers; `mm_zero_struct_page()` size-specialized clearing; the new typed `vma_flag_t`/`vma_flags_t` bitmap machinery and legacy `VM_*` bridges; `struct vm_fault`; `struct vm_operations_struct`; VMA iterator helpers; folio/page refcount, mapcount, pinning, and DMA-pin tests; GUP APIs; mmap/remap helpers; pagetable alloc/free/lock helpers; debug-pagealloc, memory-failure, and vmemmap interfaces.
- Dependencies: this is a nexus header pulling in most MM, scheduler, page-table, slab, cache, NUMA, and arch headers. Many visible helpers only make sense with types/macros from those includes (`folio`, maple tree, pgtable, userfaultfd, memcg, KASAN, etc.).
- Integration role: it is the contract layer between generic MM, arch page-table code, filesystems, drivers doing mmap/PFN remap/GUP, memory hotplug, debug tooling, and performance-sensitive inline page/folio operations.
- Risks: extremely configuration-sensitive. Many semantics change under `CONFIG_MMU`, `CONFIG_NUMA_BALANCING`, `CONFIG_DEBUG_PAGEALLOC`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_SPLIT_PTE_PTLOCKS`, and others. The typed VMA flag system coexists with legacy `vm_flags`, so mixed usage must preserve locking and conversion rules. Many helpers are safe only under stated locking/refcount assumptions.
- Study notes: read in slices rather than linearly: VMA flags and locking first, then `vm_fault`/`vm_operations_struct`, then folio refcount/mapcount/pinning helpers, then mmap/GUP interfaces, then pagetable allocation/locking. This file is as much about invariants and concurrency contracts as about APIs.
- ABI/binary-tooling angle: while not a stable userspace ABI, many structs and inline layouts are cross-subsystem contracts. Changes here can alter inlining, locking, page-table accounting, and memory-management behavior in subtle ways.

## `sources/bpf-next/include/linux/mm_api.h`
- Purpose: compatibility/convenience wrapper exposing `mm.h`.
- Important symbols: none beyond the include itself.
- Dependencies: directly includes `<linux/mm.h>`.
- Integration role: a stable include shim for code that wants MM APIs without naming the heavier core header directly, or for header layering cleanup.
- Risks: almost none locally, but it inherits the full compile-time surface and transitive cost of `mm.h`.
- Study notes: there is no independent logic here; treat it as an alias include.

## `sources/bpf-next/include/linux/mm_inline.h`
- Purpose: performance-sensitive MM inline helpers kept separate from `mm.h`, mainly around LRU handling, anon-vma names, TLB flush pending state, userfaultfd marker copying, and contiguous-page detection.
- Important symbols/configuration: `folio_is_file_lru()`, `update_lru_size()`, `folio_lru_list()`, the `CONFIG_LRU_GEN` block with generation/tier/ref helpers and add/del operations, anon-vma-name ref helpers under `CONFIG_ANON_VMA_NAME`, `init/inc/dec/mm_tlb_flush_pending()`, `copy_pte_marker()`, `pte_install_uffd_wp_if_needed()`, `vma_has_recency()`, and `num_pages_contiguous()`.
- Dependencies: includes `huge_mm.h`, `swap.h`, `userfaultfd_k.h`, `leafops.h`, and MM core types. Much of it assumes folio flags, memcg, lruvec, and pte-marker infrastructure from elsewhere.
- Integration role: supplies hot-path helpers for reclaim/LRU accounting, multi-gen LRU state transitions, VMA metadata lifetime, TLB-flush coordination around PTE updates, and UFFD marker propagation during page-table copying/zapping.
- Risks: heavily concurrency-sensitive. Comments around `tlb_flush_pending` are part of the correctness argument and should be treated as required semantics, not commentary. `CONFIG_LRU_GEN` changes both data placement and list-accounting behavior. `pte_install_uffd_wp_if_needed()` must only run with the exact preconditions stated.
- Study notes: the most valuable parts are the lock/order comments and the LRU-gen state machine. `num_pages_contiguous()` is a small but telling helper: “contiguous PFNs” and “contiguous `struct page` pointers” are not always equivalent across configurations.
