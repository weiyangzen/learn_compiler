## `sources/bpf-next/include/uapi/misc/xilinx_sdfec.h`
Defines the userspace ABI for the Xilinx SD-FEC char device: mode/state enums, config/status/stats structs, LDPC/Turbo parameter payloads, and the `XSDFEC_*` ioctl numbers. Important symbols are the LDPC table address/depth macros, `xsdfec_ldpc_params` pointer-bearing layout, and state-gated operations like `XSDFEC_SET_TURBO`, `XSDFEC_ADD_LDPC_CODE_PARAMS`, and `XSDFEC_SET_DEFAULT_CONFIG`; dependency is only `<linux/types.h>` plus ioctl macros assumed from surrounding kernel headers. Integration role is stable cross-boundary control of a hardware codec block; main risks are ABI sensitivity of mixed-size structs, raw user pointers in LDPC tables, and behavioral coupling to documented state-machine preconditions.

## `sources/bpf-next/include/uapi/mtd/inftl-user.h`
Exports packed on-flash metadata layouts for INFTL media: OOB/BCl/unit headers, unit tail, partition records, and media header constants like `OSAK_VERSION`, `PERCENTUSED`, and `SECTORSIZE`. Dependencies are minimal (`<linux/types.h>`), but `__attribute__((packed))` is critical because these structs map directly to persistent flash bytes. Study this as a disk-format header, not an ioctl ABI; risks are endianness/packing assumptions and ambiguity between `inftl_unithead1` and `inftl_unithead2` variants inside the `union inftl_uci`.

## `sources/bpf-next/include/uapi/mtd/mtd-abi.h`
Core MTD userspace ABI: erase/OOB/read-write request structs, device capability flags, OTP modes, obsolete NAND ECC layouts, and the main `MEM*`, `OTP*`, `ECC*`, and `MTDFILEMODE` ioctls. Important symbols are `mtd_write_req`, `mtd_read_req` with ECC stats, legacy `mtd_oob_buf` vs 64-bit `mtd_oob_buf64`, and `mtd_type_is_nand_user()`; it depends on `<linux/types.h>` and ioctl macros, and references types declared later in the same header. Integration role is the canonical char-device contract for MTD tooling; risks are legacy/modern ioctl coexistence, mixed 32/64-bit layouts, raw userspace address fields encoded as integers, and mode interactions between `MTD_OPS_*` and per-fd `MTD_FILE_MODE_*`.

## `sources/bpf-next/include/uapi/mtd/mtd-user.h`
Thin userspace-facing wrapper that includes `mtd/mtd-abi.h` and provides legacy typedef aliases such as `mtd_info_t` and `erase_info_t`. Its purpose is compatibility and simpler inclusion, with no new ABI content of its own. Risk is mostly historical inertia: consumers may keep using older typedef names and miss newer structures defined only in `mtd-abi.h`.

## `sources/bpf-next/include/uapi/mtd/nftl-user.h`
Defines packed on-media NFTL metadata: block control info, three UCI variants, media header, and sentinel constants such as `ERASE_MARK`, `SECTOR_*`, `FOLD_MARK_IN_PROGRESS`, and zone state markers. Like the INFTL header, it depends only on `<linux/types.h>` and is layout-sensitive because it mirrors flash OOB/header bytes exactly. Integration role is binary interpretation of old NFTL media formats; risks are strict packing, fixed magic values, and format fragility across endian or compiler differences.

## `sources/bpf-next/include/uapi/mtd/ubi-user.h`
Userspace ABI for UBI control, device, and volume ioctls: attach/detach, mkvol/rmvol/rsvol/rnvol, update, LEB map/unmap/change, property set, and block-device creation. Key structs are `ubi_attach_req`, `ubi_mkvol_req`, `ubi_rnvol_req`, `ubi_ecinfo_req` with a flexible array, and various packed request structs; the header depends on `<linux/types.h>` and ioctl macros. Integration role is full lifecycle management of UBI devices/volumes; risks are ABI permanence around packed layouts, caller-zeroed padding requirements, flexible-array sizing for erase counters, and subtle semantics like atomic rename and compatibility-only `dtype` fields.

## `sources/bpf-next/include/uapi/rdma/bnxt_re-abi.h`
Broadcom NetXtreme-E RoCE provider ABI for uverbs extensions: context/CQ/QP/SRQ request-response structs, capability masks, and driver-namespace object/method/attribute IDs built on `UVERBS_ID_NS_SHIFT`. Dependencies are `<linux/types.h>` and `<rdma/ib_user_ioctl_cmds.h>`. Integration role is vendor-specific expansion on top of generic RDMA verbs; risks are comp-mask-driven extensibility, packed/aligned struct requirements (`bnxt_re_pd_resp`), and the need to keep enum IDs stable because they are part of ioctl object namespaces.

## `sources/bpf-next/include/uapi/rdma/cxgb4-abi.h`
Chelsio cxgb4 userspace ABI exposes compact create/alloc responses for CQ/QP/SRQ/ucontext/PD plus feature flags like `C4IW_64B_CQE` and `C4IW_QPF_*`. The file emphasizes 32/64-bit identical packing and uses `__aligned_u64` instead of pointers. Its integration role is provider-private payload appended to generic uverbs commands; risks are binary layout drift and consumers assuming more semantics than the few exposed flags actually guarantee.

## `sources/bpf-next/include/uapi/rdma/efa-abi.h`
Amazon EFA provider ABI: alloc-ucontext/pd, create CQ/QP/AH, extended query-device response, and a driver-specific MR query method namespace. Important symbols are capability bits (`EFA_QUERY_DEVICE_CAPS_*`, `EFA_ALLOC_UCONTEXT_CMD_SUPP_CAPS_*`), strict reserved-field naming/alignment guidance, and the `efa_query_mr_attrs`/`efa_mr_methods` enums that extend object-method IDs. Integration role is exposing EFA queue memory mapping and device capabilities through uverbs; risks are comp-mask/version negotiation, reserved-field zeroing expectations, and correct interpretation of provider-specific capability masks.

## `sources/bpf-next/include/uapi/rdma/erdma-abi.h`
Alibaba ERDMA ABI is intentionally small: CQ/QP create request/response payloads and alloc-context response fields for doorbell bases. Dependencies are only `<linux/types.h>`. Integration role is a minimal provider-private supplement to generic verbs, with the main risk being that sparse documentation leaves semantics attached mostly to field names (`db_record_va`, `qbuf_va`, `sdb/rdb/cdb`), so callers must match kernel expectations exactly.

## `sources/bpf-next/include/uapi/rdma/hfi/hfi1_ioctl.h`
Defines Intel HFI1 char-device ioctl payload layouts for context assignment, context/base info, and TID programming. The key structs (`hfi1_user_info`, `hfi1_ctxt_info`, `hfi1_tid_info`, `hfi1_base_info`) are explicitly ABI-frozen and heavily pointer-like via `__aligned_u64`. Integration role is low-level device/context bootstrap outside generic uverbs; risks are fixed-offset compatibility promises, shared-context coordination fields, and extensive mmap-address exchange between kernel and userspace.

## `sources/bpf-next/include/uapi/rdma/hfi/hfi1_user.h`
Companion HFI1 userspace contract with software versioning, capability/status/event bitmasks, packet/header layouts, SDMA request formats, and user-register indices. Important symbols include `HFI1_USER_SWMAJOR/MINOR`, `HFI1_CAP_*`, `hfi1_status`, `sdma_req_info`, `hfi1_pkt_header`, and `enum hfi1_ureg`; it depends on `<rdma/rdma_user_ioctl.h>` for surrounding ioctl infrastructure. Integration role is protocol/runtime metadata shared after context setup; risks are bitfield interpretation, packed wire-header structs, and reliance on stable register numbering and version negotiation.

## `sources/bpf-next/include/uapi/rdma/hns-abi.h`
Hisilicon HNS RoCE provider ABI includes create CQ/SRQ/QP payloads, alloc-ucontext/pd responses, AH response, and multiple flag enums for queue features and congestion modes. The file uses `__aligned_u64` extensively for shared buffers and comp-mask/create-flag extensibility for QP creation. Risks are capability flag proliferation, dual request/response flag namespaces, and underdocumented meaning of some feature bits beyond the names.

## `sources/bpf-next/include/uapi/rdma/ib_user_ioctl_cmds.h`
Defines the generic object/method/attribute ID namespace for modern RDMA uverbs ioctls. Important symbols are `UVERBS_ID_NS_MASK`, `UVERBS_ID_NS_SHIFT`, the default object enums (`UVERBS_OBJECT_*`), and many attribute-ID enums for create/destroy/query flows across device, CQ, QP, SRQ, WQ, MR, DM, DMAH, counters, and GID queries. Integration role is the shared numbering contract that vendor files extend; risk is extremely high ABI sensitivity because reordering enums or reusing IDs breaks ioctl decoding.

## `sources/bpf-next/include/uapi/rdma/ib_user_ioctl_verbs.h`
Builds higher-level generic uverbs semantics on top of the command namespace: access flags, QP/WQ/SRQ types, flow-action ESP structs, query-port extensions, driver IDs, GID entry layouts, and related enums. Dependencies are `<linux/types.h>` and `<rdma/ib_user_verbs.h>`, with `RDMA_UAPI_PTR` abstracting pointer transport as `__aligned_u64`. Integration role is feature vocabulary for modern ioctl-based verbs; risks center on overlapping legacy/new APIs, optional access-flag ranges, and variable semantics controlled by comp-mask or feature bits.

## `sources/bpf-next/include/uapi/rdma/ib_user_mad.h`
Userspace MAD ABI: packet headers (`ib_user_mad_hdr_old` and `ib_user_mad_hdr`), variable-length MAD container, and registration request formats (`ib_user_mad_reg_req`, `ib_user_mad_reg_req2`). Important details are the old/new header split around `pkey_index`, the `packed_ulong` workaround for method-mask compatibility, and the `IB_USER_MAD_USER_RMPP` registration flag. Integration role is low-level management datagram send/receive through `/dev/infiniband/umad`; risks are big-endian field handling, compat-ioctl complexity, and subtle layout constraints preserved for historical binaries.

## `sources/bpf-next/include/uapi/rdma/ib_user_sa.h`
Defines SA-related query payloads shared with userspace: path flags, `ib_path_rec_data`, `ib_user_path_rec`, and `ib_user_service_rec`. Purpose is representing path and service records returned through CM/SA query flows rather than direct device control. Risks are endianness in IB-addressed fields and the fact these structs are transport payloads whose semantics depend on external SA rules not restated here.

## `sources/bpf-next/include/uapi/rdma/ib_user_verbs.h`
Legacy write()-based uverbs ABI: command IDs, core request/response structs for device/port/CQ/QP/SRQ/MR/AH/flow/WQ operations, work request and completion layouts, and many generic capability enums. Important symbols include `IB_USER_VERBS_ABI_VERSION`, `ib_uverbs_cmd_hdr`, `ib_uverbs_query_device_resp`, `ib_uverbs_wc`, `ib_uverbs_create_qp[_resp]`, and `ib_uverbs_flow_attr`; it is the base dependency for many provider ABIs. Integration role is the historical main userspace/kernel verbs contract; risks are enormous ABI surface, 32/64-bit layout constraints, flexible-array command payloads, and coexistence with newer ioctl-based uverbs.

## `sources/bpf-next/include/uapi/rdma/ionic-abi.h`
AMD/Pensando Ionic RDMA ABI: context, address-handle, CQ/QP/SRQ request-response structs plus feature macros for expanded doorbells (`IONIC_EXPDB_*`) and CMB behavior (`IONIC_CMB_*`). The `ionic_qdesc` abstraction concentrates queue address/size/mask/stride parameters reused by CQ/QP/SRQ requests. Integration role is queue and doorbell description for the provider; risks are compact bitmask-driven behavior and that several fields are opaque hardware contract values rather than self-describing protocol elements.

## `sources/bpf-next/include/uapi/rdma/irdma-abi.h`
Intel iRDMA ABI version 5 preserves compatibility with older i40iw user/kernel combinations while adding feature negotiation via `feature_flags` and `comp_mask`. Important structs are alloc-ucontext request/response, create/resize CQ/SRQ/QP payloads, memory registration request metadata, and modify-QP response fields for push WQE doorbells. Integration role is a transitional provider ABI across hardware generations; main risks are compatibility layering, many size/limit fields that must match mmaped queue formats, and feature bits changing interpretation of queue sizing.

## `sources/bpf-next/include/uapi/rdma/mana-abi.h`
Microsoft MANA ABI provides compact CQ/QP/WQ/RSS create payloads and responses, plus an RC-QP variant. Dependencies include `<rdma/ib_user_ioctl_verbs.h>` for generic verbs context. Integration role is queue provisioning and RSS setup for the provider; risks are fixed-size RSS response arrays (`entries[64]`), provider-specific meaning of queue IDs/ports, and sparse documentation around reserved fields and flag evolution.

## `sources/bpf-next/include/uapi/rdma/mlx4-abi.h`
Mellanox mlx4 provider ABI exposes ucontext versions, CQ/SRQ/QP/WQ/RSS payloads, RSS capability structs, and extended query-device additions like TSO/core-clock offset support. Important symbols are `MLX4_IB_UVERBS_ABI_VERSION`, `MLX4_USER_DEV_CAP_LARGE_CQE`, `mlx4_ib_create_qp_rss`, and `mlx4_uverbs_ex_query_device_resp`. Integration role is provider-private queue/mmap metadata layered on generic verbs; risks are supporting multiple historical ABI versions and maintaining exact packed/aligned layouts across architectures.

## `sources/bpf-next/include/uapi/rdma/mlx5-abi.h`
Large mlx5 provider ABI covering ucontext allocation v1/v2, device-query extensions, CQ/SRQ/QP/WQ/AH payloads, packet pacing, CQ compression, RSS/TSO/striding RQ/sw parsing/tunnel-offload capability reports, mmap command IDs, clock-info layout, and flow-counter export data. It depends on generic verbs and mlx5-specific ioctl-verbs headers, and uses many comp-masks/flags for forward extension. Integration role is one of the richest provider-private ABIs in the tree; risks are high complexity, multiple extension points, many opaque hardware-tuned parameters, and strict stability requirements for both packed structs and enum values.

## `sources/bpf-next/include/uapi/rdma/mlx5_user_ioctl_cmds.h`
Defines mlx5 driver-namespace object, method, and attribute IDs for modern ioctl uverbs, including DevX, device memory, VAR/UAR/PP objects, flow matchers, steering anchors, flow actions, PD query, and device-specific query methods. It extends the generic `UVERBS_ID_NS_SHIFT` scheme from `ib_user_ioctl_cmds.h`. Integration role is the command-number vocabulary for mlx5-specific ioctl objects; risk is pure namespace ABI fragility, especially because userspace libraries hardcode these IDs.

## `sources/bpf-next/include/uapi/rdma/mlx5_user_ioctl_verbs.h`
Holds mlx5-specific data types used by ioctl verbs: flow-action flags/table/reformat enums, dmabuf registration flags, DevX async headers, DM/UAR/PP/VAR config enums, and `mlx5_ib_uapi_query_port`/`mlx5_ib_uapi_reg`. Purpose is semantic payload definition for the ioctl command IDs declared in the companion file. Risks are mostly around opaque hardware concepts exposed directly to userspace and the need to preserve exact field layouts for async/event channels and query responses.

## `sources/bpf-next/include/uapi/rdma/mthca-abi.h`
Old Mellanox mthca ABI with small ucontext/PD responses, optional MR DMA-sync attribute, and CQ/SRQ/QP create payloads carrying lkeys and doorbell page/index info. The file explicitly warns about cross-arch packing and avoids native pointers. Integration role is legacy provider-private setup data for verbs consumers; risk is mostly historical ABI preservation with minimal room for extension.

## `sources/bpf-next/include/uapi/rdma/ocrdma-abi.h`
Emulex/ocrdma ABI versioned separately for generic and BE RoCE, with alloc-ucontext/PD, create CQ/QP/SRQ requests and large responses containing page lists, DB page mappings, DPP metadata, firmware version, and various reserved extension slots. Fixed maxima like `MAX_CQ_PAGES` and `MAX_QP_PAGES` shape array sizes. Integration role is detailed queue memory handoff between kernel and userspace; risks are large fixed-size response structs, multiple page-address arrays, and opaque reserved fields intended for future growth.

## `sources/bpf-next/include/uapi/rdma/qedr-abi.h`
QLogic qedr ABI defines ucontext flags for EDPM/DB-record modes, alloc-ucontext response limits, CQ/QP/SRQ create payloads, and a userspace-populated `qedr_user_db_rec` for doorbell recovery. Important symbols are `QEDR_ABI_VERSION`, `QEDR_DPM_TYPE_*`, and the various DB offset/ICID fields returned per queue. Integration role is exposing queue memory and doorbell-recovery plumbing; risks are dependence on provider-specific DPM modes and the shared-kernel/userspace ownership of DB recovery records.

## `sources/bpf-next/include/uapi/rdma/rdma_netlink.h`
Defines RDMA netlink families, groups, type helpers, iWARP port mapper opcodes/attributes, local service headers/attributes, and the large `rdma_nldev_*` command/attribute enum space for RDMA device/resource/stat management. Important symbols are `RDMA_NL_GET_*` macros, `IWPM_UABI_VERSION[_MIN]`, `rdma_ls_resolve_header`, and the many `RDMA_NLDEV_ATTR_*` IDs. Integration role is netlink-based discovery/control/monitoring outside char-device ioctls; risks are enum-value ABI permanence, nested-attribute contract complexity, and mixed endianness expectations across attribute payloads.

## `sources/bpf-next/include/uapi/rdma/rdma_user_cm.h`
Userspace RDMA CM ABI: command IDs, command header, create/destroy/bind/resolve/connect/listen/accept/reject/disconnect/query/join-mcast/get-event/set-option payloads, and event response unions. Dependencies include socket headers plus `ib_user_verbs.h` and `ib_user_sa.h` because CM exposes AH attrs, path/service records, and private data blocks. Integration role is connection-management control plane for RDMA apps; risks are many variable-size sockaddr/private-data paths, event union interpretation, and ABI pressure from command numbering and fixed `RDMA_MAX_PRIVATE_DATA`.

## `sources/bpf-next/include/uapi/rdma/rdma_user_ioctl.h`
Top-level ioctl header for RDMA misc char-device interfaces, aggregating `ib_user_mad.h`, `hfi1_ioctl.h`, and `rdma_user_ioctl_cmds.h`. Important symbols are the legacy alias `IB_IOCTL_MAGIC`, UMAD ioctls (`IB_USER_MAD_*`), and HFI1-specific ioctls (`HFI1_IOCTL_*`) all keyed off `RDMA_IOCTL_MAGIC`. Integration role is the classic ioctl entry surface for non-uvverbs RDMA devices; risk is multiplexing unrelated subsystems under one magic with permanently assigned command numbers.

## `sources/bpf-next/include/uapi/rdma/rdma_user_ioctl_cmds.h`
Defines the generic modern RDMA ioctl transport format itself: `RDMA_IOCTL_MAGIC`, `RDMA_VERBS_IOCTL`, attribute flags, `ib_uverbs_attr`, and `ib_uverbs_ioctl_hdr`. This is the low-level serialization contract underpinning object/method/attribute-based uverbs. Risks are fundamental: any layout or flag semantic change breaks every modern ioctl consumer, and attributes overload `data` for pointers, inline values, IDs, arrays, and FDs.

## `sources/bpf-next/include/uapi/rdma/rdma_user_rxe.h`
RXE soft-RDMA userspace ABI exposes address-vector, work-request, SGE, DMA, queue-buffer, and mmap-info structures shared between kernel and userspace. Important symbols are `rxe_send_wr`, `rxe_send_wqe`, `rxe_recv_wqe`, `rxe_queue_buf`, and the union-heavy `rxe_av`; dependencies include socket/IP headers because addresses are stored directly. Integration role is shared-memory queue format for the RXE software provider; risks are flexible-array usage, kernel-only conditional fields inside unions, and cache-line-sensitive queue-buffer layout assumptions.

## `sources/bpf-next/include/uapi/rdma/rvt-abi.h`
RVT ABI defines minimal shared-memory queue layouts for completion queues and receive work queues, plus `rvt_wqe_sge` and an atomic-wrapper macro `RDMA_ATOMIC_UAPI`. It depends on `ib_user_verbs.h` for `ib_uverbs_wc`. Integration role is a compact reusable ABI for RVT-style software/hardware drivers; main risks are flexible-array queue parsing and implicit atomic-access assumptions encoded by wrapper structs rather than explicit synchronization APIs.

## `sources/bpf-next/include/uapi/rdma/siw-abi.h`
Software iWARP ABI with queue/create responses, MR registration request/response, alloc-context response, queue element formats (`siw_sqe`, `siw_rqe`), CQE/status/opcode enums, and CQ control flags. Important details are the fixed `SIW_MAX_SGE`, derived `SIW_MAX_INLINE`, and compile-time guard requiring at least two SGEs. Integration role is shared-memory queue definition for the siw provider; risks are tight compile-time coupling to queue element sizes and semantic overload of flags/opcodes between kernel and userspace.

## `sources/bpf-next/include/uapi/rdma/vmw_pvrdma-abi.h`
VMware PVRDMA ABI exposes ucontext/PD/CQ/SRQ/QP payloads, doorbell/UAR bit definitions, work-request opcodes and completion statuses, address-vector and SGE formats, and the provider’s CQE layout. Important symbols are the `PVRDMA_UAR_*` constants and the queue element header structs that mirror verbs concepts in provider-specific binary form. Integration role is virtualization-friendly RDMA queue/control ABI; risks are precise doorbell bit encoding, many unioned WQE payloads, and close semantic alignment required with generic verbs despite separate provider structs.

## `sources/bpf-next/include/uapi/regulator/regulator.h`
Userspace regulator event UAPI: event bit masks, `reg_genl_event`, generic netlink attribute/command enums, and family/group naming constants. Purpose is event notification rather than configuration, with warnings explicitly grouped by `REGULATOR_EVENT_WARN_MASK`. Integration role is a small netlink-facing ABI for regulator state changes; risks are bitwise OR combinations requiring careful consumer decoding and fixed-size `reg_name[32]` truncation/identity assumptions.
