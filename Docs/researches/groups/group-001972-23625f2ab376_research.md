## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_sp.c`
- Purpose: slow-path device attribute discovery for the newer `bng_re` driver. It queries firmware for function capabilities and version, and derives whether PCIe atomic requests are enabled.
- Important symbols: `bng_re_is_atomic_cap()` reads `PCI_EXP_DEVCTL2_ATOMIC_REQ`; `bng_re_query_version()` issues `CMDQ_BASE_OPCODE_QUERY_VERSION`; `bng_re_get_dev_attr()` issues `CMDQ_BASE_OPCODE_QUERY_FUNC`, allocates a DMA side buffer, and fills `struct bng_re_dev_attr`.
- Dependencies: Linux PCI/DMA APIs, `bng_re_rcfw_*` command helpers, firmware response structs from `bng_fw.h`, TLV-aware request accessors via `bng_tlv.h`, and capability helpers like `_is_max_srq_ext_supported()`.
- Integration role: this is the bridge from firmware/HW-reported limits into the driver’s in-memory capability table used by upper layers. It clamps several values to software limits such as `BNG_RE_MAX_OUT_RD_ATOM`, `BNG_VAR_MAX_WQE`, `BNG_VAR_MAX_SGE`, and doubles HW GID count up to `BNG_RE_NUM_GIDS_SUPPORTED`.
- Risks: `fw_ver` is stored as four raw bytes, not a C string; `max_qp_wr`/`max_srq_wr` are decremented by one and assume FW reports at least 1; the TQM allocation byte unpacking is endian-sensitive but explicitly normalizes through `le32_to_cpu()`.
- Study notes: the side-buffer pattern is central here. The primary response object is small, while real capability fields live in `creq_query_func_resp_sb`, DMA-backed and sized in firmware “CMDQE units”.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_sp.h`
- Purpose: declares the `bng_re` slow-path device attribute container and the public entrypoint `bng_re_get_dev_attr()`.
- Important symbols: `BNG_VAR_MAX_WQE`, `BNG_VAR_MAX_SGE`, `BNG_RE_NUM_GIDS_SUPPORTED`, `BNG_RE_MAX_OUT_RD_ATOM`, and `struct bng_re_dev_attr`.
- Dependencies: includes `bng_fw.h` for `BNG_MAX_TQM_ALLOC_REQ` and FW-facing types used indirectly by the implementation.
- Integration role: this header defines the capability contract populated by `bng_sp.c` and consumed later by verbs/resource-management code.
- Risks: field set is partly FW-derived and partly software policy-derived; `max_mrw` and `l2_db_size` appear declared here but are not populated in the visible `bng_sp.c` snippet.
- Study notes: the struct is deliberately close to RDMA device-limit concepts: QP/CQ/MR/SRQ capacities, inline data, GIDs, atomic support, and firmware version.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_tlv.h`
- Purpose: TLV encapsulation helpers for command queue messages that may either begin with a plain `cmdq_base` or with a TLV wrapper followed by a nested `cmdq_base`.
- Important symbols: `struct roce_tlv`, `TLV_SIZE`, `TLV_BYTES`, `HAS_TLV_HEADER()`, `GET_TLV_DATA()`, and the `__get/__set_cmdq_base_*` inline accessors.
- Dependencies: `bng_roce_hsi.h` for `struct tlv`, `struct cmdq_base`, and discriminator/opcode field definitions.
- Integration role: normalizes command access for callers so slow-path command code can work against both plain and TLV-encapsulated firmware request layouts.
- Risks: correctness depends on caller-provided `size`; a malformed size or misdetected TLV header would redirect field reads/writes into the wrong memory location.
- Study notes: `__get_cmdq_base_cmd_size()` is slightly asymmetric: TLV mode reads `total_size` from `struct roce_tlv`, while the setter writes `cmd_size` into the nested `cmdq_base`. That reflects two layered size fields, not a typo in this file alone.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/Kconfig`
- Purpose: build-time enablement for the legacy/current `bnxt_re` Broadcom RoCE driver.
- Important configuration: `CONFIG_INFINIBAND_BNXT_RE` is `tristate`, depends on `64BIT`, `INET`, `DCB`, and `BNXT`, and builds module `bnxt_re`.
- Dependencies: hard-couples RDMA support to the Broadcom Ethernet stack (`BNXT`) and to networking/DCB support.
- Integration role: gates the entire `drivers/infiniband/hw/bnxt_re` subtree in kernel configuration.
- Risks: the `64BIT` dependency is absolute here; 32-bit kernels cannot build this driver from this Kconfig alone.
- Study notes: the help text still names “NetXtreme-E 10/25/40/50 gigabit RoCE HCAs”, which frames the supported hardware generation for this subtree.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/Makefile`
- Purpose: compilation wiring for the `bnxt_re` module.
- Important configuration: `ccflags-y := -I $(srctree)/drivers/net/ethernet/broadcom/bnxt`; object list includes `main.o`, `ib_verbs.o`, `qplib_*`, `hw_counters.o`, `debugfs.o`, and `uapi.o`.
- Dependencies: explicitly pulls headers from the Ethernet driver tree, confirming tight cross-subsystem coupling with `bnxt`.
- Integration role: `ib_verbs.o`, `hw_counters.o`, and `debugfs.o` are just part of a larger module assembled around `qplib`.
- Risks: include-path dependence on the Ethernet tree makes this module sensitive to internal header layout changes outside the RDMA subtree.
- Study notes: `qplib_*` objects are the hardware/firmware abstraction layer; the files in this work item sit above that layer.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/bnxt_re.h`
- Purpose: core driver-wide header defining device state, resource limits, pacing knobs, helper macros, and cross-file interfaces.
- Important symbols: `struct bnxt_re_dev` is the central object. Key embedded subsystems are `ib_device`, `bnxt_qplib_rcfw`, `bnxt_qplib_res`, `bnxt_qplib_dev_attr *dev_attr`, NQ records, pacing state, debugfs dentries, resource hashes, and recovery/status flags.
- Dependencies: RDMA core, kernel networking, Broadcom `bnxt` Ethernet support, and the local `hw_counters.h`. Many helpers depend on `qplib` capability predicates like `bnxt_qplib_is_chip_gen_p5_p7()`.
- Integration role: this is the shared state contract for verbs, debugfs, stats, and control-path code. Constants such as `BNXT_RE_MAX_MR_SIZE`, `BNXT_RE_DEFAULT_ACK_DELAY`, and per-chip context sizes shape user-visible verbs behavior.
- Risks: heavy feature branching by chip generation, virtualization state, and firmware interface version means subtle behavior differences are spread through consumers. Bitflag indexes in `flags` are ABI-like internal contracts and must stay consistent.
- Study notes: `bnxt_re_read_context_allowed()` and the context-size macros show explicit support for firmware-assisted context reads on newer chips; `BNXT_RE_HWRM_CMD_TIMEOUT()` exposes chip-driven timeout policy.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/debugfs.c`
- Purpose: debugfs exposure for per-device info, per-QP summaries, congestion-control tuning, and CQ coalescing configuration.
- Important symbols: `qp_info_read()`, `bnxt_re_debug_add_qpinfo()`, `bnxt_re_cc_config_get/set()`, `info_show()`, `cq_coal_cfg_show/write()`, `bnxt_re_debugfs_add_pdev()`, and root registration helpers.
- Dependencies: Linux `debugfs`, `seq_file`, PCI access, and the `qplib` query/modify functions for CC parameters. Feature gating uses capability helpers such as `_is_cq_coalescing_supported()`.
- Integration role: operational introspection and limited runtime tuning surface for driver internals. It mirrors live `rdev` state rather than maintaining separate debug-only copies.
- Risks: `bnxt_re_configure_cc()` ignores the return value of `bnxt_qplib_modify_cc()`, so userspace may see a successful debugfs write even if HW update fails. `bnxt_re_debugfs_add_pdev()` allocates `cc_config_params` without a visible NULL check before dereference. CQ-coalescing debugfs writes only mutate cached `rdev->cq_coalescing` fields here; no visible immediate FW push occurs in this file.
- Study notes: per-QP files are named by hexadecimal QP number; CC parameters are exposed as one file per modify-mask bit/offset, which makes the debugfs layout effectively mirror firmware command fields.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/debugfs.h`
- Purpose: declarations and small type definitions for the debugfs subsystem.
- Important symbols: `CC_CONFIG_GEN_EXT()`, `CC_CONFIG_GEN0_EXT0`, `BNXT_RE_CC_PARAM_GEN0`, `struct bnxt_re_cc_param`, `struct bnxt_re_dbg_cc_config_params`, CQ coalescing enum/types, and add/remove/register/unregister APIs.
- Dependencies: uses `struct bnxt_re_dev` and `struct bnxt_re_qp` from other headers.
- Integration role: defines the per-file private-data shapes passed into debugfs callbacks in `debugfs.c`.
- Risks: `BNXT_RE_CC_PARAM_GEN0` must stay in sync with the `bnxt_re_cc_gen0_name[]` table and the mapping switches in `debugfs.c`.
- Study notes: the file shows two debugfs feature families: congestion control (`cc_config`) and CQ coalescing (`cq_coal_cfg`).

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/hw_counters.c`
- Purpose: RDMA hardware statistics publication and PMA MAD counter translation.
- Important symbols: `bnxt_re_stat_descs[]` names the exported counters; `bnxt_re_ib_get_hw_stats()` fills `rdma_hw_stats`; `bnxt_re_assign_pma_port_counters()` and `_ext_counters()` translate internal stats into IB PMA reply formats.
- Dependencies: RDMA MAD/PMA headers, PCI function extraction, `qplib` stat-query routines (`bnxt_qplib_get_roce_stats()`, `bnxt_qplib_qext_stat()`), and DMA-backed context stats from `rdev->qplib_ctx.stats.dma`.
- Integration role: bridges three stats sources: generic traffic counters from context memory, RoCE error counters from firmware, and extended RoCE packet counters when supported.
- Risks: `bnxt_re_ib_get_hw_stats()` returns the number of counters, not `rc`, even after query failures; failures instead clear `BNXT_RE_FLAG_ISSUE_ROCE_STATS`. Counter semantics vary by chip generation and VF/PF mode, especially PMA packet/data sourcing.
- Study notes: some exported counters are aggregates rather than direct HW fields, e.g. `BNXT_RE_REQ_CQE_ERROR`, `BNXT_RE_RESP_CQE_ERROR`, and `BNXT_RE_RESP_REMOTE_ACCESS_ERRS`.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/hw_counters.h`
- Purpose: declares the stats index space, resource watermark/counter structs, and public stats APIs.
- Important symbols: `enum bnxt_re_hw_stats`, `BNXT_RE_NUM_STD_COUNTERS`, `struct bnxt_re_res_cntrs`, `struct bnxt_re_rstat`, and `struct bnxt_re_stats`.
- Dependencies: expects `bnxt_qplib_roce_stats` and `bnxt_qplib_ext_stat` from the qplib layer, and RDMA core types for allocator/query prototypes.
- Integration role: provides the shared layout stored in `rdev->stats` and indexed by `hw_counters.c` and debugfs.
- Risks: enum ordering is part of the exported stats table contract; any insertion in the middle would renumber later counters unless all users update in lockstep.
- Study notes: resource counters and watermarks are tracked alongside hardware stats, which explains why `debugfs.c` can report “watermark” values without querying hardware.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/ib_verbs.c`
- Purpose: the main verbs implementation for `bnxt_re`: device/port queries, GID management, PD/AH/SRQ/QP/CQ/MR/MW/ucontext lifecycle, send/recv posting, CQ polling, mmap, flow steering, and MAD processing.
- Important symbols: device query helpers (`bnxt_re_query_device`, `bnxt_re_query_port`), resource constructors/destructors (`bnxt_re_alloc_pd`, `bnxt_re_create_qp`, `bnxt_re_create_cq`, `bnxt_re_reg_user_mr`, etc.), WQE builders (`bnxt_re_build_send_wqe`, `_rdma_wqe`, `_atomic_wqe`, `_reg_wqe`), completion translators, and QP1 shadow-path handlers for GSI traffic.
- Dependencies: broad RDMA core surface, Linux networking/address utilities, heavy `qplib` reliance for all HW objects, and local debugfs/stats/device headers. Behavior is strongly conditioned by chip generation, firmware capability flags, and user-context capabilities.
- Integration role: this is the user/kernel ABI implementation layer for `bnxt_re`. It translates IB verbs semantics into `qplib` structures and hardware commands, manages user memory mappings, and converts CQEs/MADs back to RDMA core formats.
- Risks: several visible error-path sharp edges exist. `bnxt_re_create_user_cq()` returns after toggle-page allocation failure without visibly destroying the already-created HW CQ or decrementing NQ load. `bnxt_re_resize_cq()` mutates `qplib_cq.sg_info` and `dpi` transiently and depends on careful rollback. Debug/compatibility behavior differs substantially for GSI, raw Ethernet, legacy chips, and variable-WQE users. The QP1 shadow-QP path is intricate and tightly coupled to CQE header formats.
- Study notes: the file is organized by verbs object class. Two recurring patterns matter when studying it: capability-driven branching (`_is_*_supported`, chip-gen checks) and “shadow” resources for special cases such as QP1/GSI and fence MWs on older hardware.

## `sources/bpf-next/drivers/infiniband/hw/bnxt_re/ib_verbs.h`
- Purpose: type definitions and prototypes for the verbs layer.
- Important symbols: wrapper structs for all verbs objects (`bnxt_re_pd`, `bnxt_re_ah`, `bnxt_re_srq`, `bnxt_re_qp`, `bnxt_re_cq`, `bnxt_re_mr`, `bnxt_re_mw`, `bnxt_re_ucontext`, `bnxt_re_flow`), fence support structs, mmap entry types, and helpers like `bnxt_re_init_depth()` and `bnxt_re_is_var_size_supported()`.
- Dependencies: depends on qplib structure definitions such as `bnxt_qplib_qp`, `bnxt_qplib_cq`, `bnxt_qplib_mrw`, and on RDMA core object types.
- Integration role: defines the in-memory overlay between RDMA core objects and Broadcom-specific state. Every verbs callback in `ib_verbs.c` relies on these container layouts.
- Risks: helper semantics are user-visible. `bnxt_re_init_depth()` rounds to power-of-two unless the ucontext opted out, and `bnxt_re_is_var_size_supported()` changes queue layout selection for both user and kernel consumers.
- Study notes: the header makes the layering explicit: each RDMA object embeds the generic `ib_*` object first, then the driver-private `qplib_*` object, plus driver bookkeeping like locks, mmap entries, or shadow/QP1 state.
