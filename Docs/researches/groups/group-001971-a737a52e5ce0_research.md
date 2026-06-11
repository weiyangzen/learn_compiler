## `sources/bpf-next/drivers/infiniband/core/verbs.c`
Purpose: RDMA core verbs glue layer. It exports generic helpers and lifecycle wrappers for PDs, AHs, SRQs, QPs, CQs, MRs, WQs, multicast, XRC domains, port/speed conversion, and drain/query/modify helpers that drivers plug into through `ib_device->ops`.

Important symbols/configuration: string tables `ib_events[]` and `wc_statuses[]`; rate conversion helpers `ib_rate_to_mult`, `mult_to_ib_rate`, `ib_rate_to_mbps`; link/speed helpers `ib_port_attr_to_speed_info`, `rdma_port_get_link_layer`, `ib_get_eth_speed`; resource constructors/destructors like `__ib_alloc_pd`, `rdma_create_ah`, `ib_create_qp_user`, `__ib_create_cq`, `ib_alloc_mr`; QP transition policy table `qp_state_table` checked by `ib_modify_qp_is_ok`; drain helpers `ib_drain_sq/rq/qp`.

Dependencies: heavy use of `rdma/ib_verbs.h`, `ib_cache.h`, `ib_addr.h`, `ib_umem.h`, `rw.h`, `lag.h`, Linux net/IP helpers, security hooks, restrack, and provider callbacks in `device->ops`. Many functions depend on GID reference helpers (`rdma_hold_gid_attr`, `rdma_put_gid_attr`) and LAG/MAC resolution paths.

Integration role: this is the contract boundary between RDMA core and HW drivers. It normalizes object allocation, reference counting, SGID handling, protocol checks, RoCE MAC resolution, security hooks, restrack bookkeeping, and common fallback behavior when drivers do not implement optional ops.

Risks: dense ownership rules around `sgid_attr` and internal refs make leaks/use-after-put easy if callers skip `rdma_destroy_ah_attr` or misuse fill/unfill helpers; many wrappers optimistically update cached state after provider ops and rely on provider correctness; QP modify path mixes protocol validation, automatic counter binding, LAG slave lookup, and security hooks, so subtle ordering bugs would be hard to isolate; destroy paths often require zero `usecnt`, making refcount imbalance a common failure mode.

Study notes: follow object patterns by pairings such as alloc/dealloc and create/destroy; trace `rdma_fill_sgid_attr`/`rdma_unfill_sgid_attr`/`rdma_update_sgid_attr` first, then `_ib_modify_qp`; `qp_state_table` is the core policy matrix for legal state transitions; for RoCE behavior, focus on `ib_init_ah_attr_from_wc`, `ib_resolve_eth_dmac`, and header/GID parsing helpers.

## `sources/bpf-next/drivers/infiniband/hw/Makefile`
Purpose: top-level build dispatch for InfiniBand/RDMA hardware drivers under `drivers/infiniband/hw/`.

Important symbols/configuration: `obj-$(CONFIG_...) += subdir/` entries gate each vendor driver; this patchset adds `obj-$(CONFIG_INFINIBAND_BNG_RE) += bng_re/`.

Dependencies: Kbuild config symbols from each driver’s `Kconfig`.

Integration role: makes `bng_re` part of the hardware-driver build when `CONFIG_INFINIBAND_BNG_RE` is enabled.

Risks: none in logic; only build inclusion ordering/visibility.

Study notes: this confirms `bng_re` is integrated at peer level with mlx5, bnxt_re, qedr, etc., not as a staging/experimental subtree.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/Kconfig`
Purpose: Kconfig entry for the Broadcom next-generation RoCE HCA driver.

Important symbols/configuration: `config INFINIBAND_BNG_RE`; `tristate`; hard dependencies on `64BIT`, `INET`, `DCB`, and `BNGE`; module name documented as `bng_re`.

Dependencies: requires the Broadcom Ethernet stack/config symbol `BNGE` plus networking/DCB support.

Integration role: controls whether the driver builds in or as a module, and constrains it to supported platform/network prerequisites.

Risks: tight dependency on `BNGE` means this RDMA driver is auxiliary to the Ethernet driver and cannot stand alone.

Study notes: useful to read alongside `bng_dev.c`, which uses the auxiliary bus and `bnge_*` APIs, explaining why `BNGE` is a hard dependency.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/Makefile`
Purpose: Kbuild rules for compiling the `bng_re` driver.

Important symbols/configuration: `ccflags-y := -I $(srctree)/drivers/net/ethernet/broadcom/bnge`; module target `bng_re.o`; object list `bng_dev.o bng_fw.o bng_res.o bng_sp.o bng_debugfs.o`.

Dependencies: explicitly reaches into the Broadcom Ethernet driver include tree.

Integration role: defines the minimal object composition of the driver; `bng_sp.o` is referenced but not visible here, implying slow-path/provider logic lives there.

Risks: cross-subsystem include path couples buildability and header layout to the Ethernet driver tree.

Study notes: object list shows rough architecture split: device lifecycle, firmware channel, resource allocators, slow path, debugfs.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_debugfs.c`
Purpose: very small debugfs registration layer for per-device and global `bng_re` directories.

Important symbols/configuration: global `bng_re_debugfs_root`; `bng_re_debugfs_add_pdev`, `bng_re_debugfs_rem_pdev`, `bng_re_register_debugfs`, `bng_re_unregister_debugfs`.

Dependencies: `debugfs`, PCI `dev_name`, and `struct bng_re_dev` fields `aux_dev->pdev` and `dbg_root`.

Integration role: `bng_dev.c` calls these during module init/exit and per-device init/uninit to expose a directory scaffold for future debugging nodes.

Risks: no error handling if `debugfs_create_dir()` returns `NULL`/error-style dentry; currently creates only directories, so debug value is limited.

Study notes: this file is infrastructure only; actual debug entries are not implemented in the visible subset.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_debugfs.h`
Purpose: declarations for the debugfs helpers.

Important symbols/configuration: prototypes for global registration/unregistration and per-device add/remove.

Dependencies: implicitly depends on `struct bng_re_dev` being visible before inclusion.

Integration role: keeps debugfs support optional and isolated from main lifecycle code.

Risks: header guard name is short but serviceable; otherwise trivial.

Study notes: presence of only four prototypes reinforces that debugfs support is intentionally minimal in this snapshot.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_dev.c`
Purpose: module entry, auxiliary-bus probe/remove, device object allocation, netdev registration, chip-context setup, firmware-channel bring-up/teardown, stats-context provisioning, and debugfs wiring for the Broadcom RoCE device.

Important symbols/configuration: `bng_re_dev_add`; `bng_re_setup_chip_ctx`/`bng_re_destroy_chip_ctx`; HWRM helpers `bng_re_init_hwrm_hdr`, `bng_re_fill_fw_msg`, `bng_re_net_ring_alloc/free`, `bng_re_stats_ctx_alloc/free`, `bng_re_query_hwrm_version`; lifecycle cores `bng_re_dev_init` and `bng_re_dev_uninit`; auxiliary driver hooks `bng_re_probe`, `bng_re_remove`, `bng_re_mod_init`, `bng_re_mod_exit`; flags `BNG_RE_FLAG_NETDEV_REGISTERED` and `BNG_RE_FLAG_RCFW_CHANNEL_EN`.

Dependencies: RDMA core `ib_alloc_device`/`ib_dealloc_device`; auxiliary bus; Broadcom Ethernet auxiliary structures and messaging (`bnge_auxr_dev`, `bnge_register_dev`, `bnge_send_msg`, HWRM structs/opcodes); debugfs helpers; firmware channel helpers from `bng_fw.*`; resource allocators from `bng_res.*`.

Integration role: this is the top-level driver orchestrator. It binds to an auxiliary device named `bng_en.rdma`, acquires MSI-X/topology info from the Ethernet side, allocates CREQ/NQ and stats resources, boots the RoCE firmware channel, and stores the resulting state in `struct bng_re_dev`.

Risks: unwind paths are long and stateful, so flag ordering matters; some cleanup calls assume partial init state is coherent; `bng_re_remove_device()` ignores its `aux_dev` argument; error logging sometimes uses objects after failure-prone setup; `bng_re_unregister_debugfs()` uses non-recursive remove while per-device cleanup uses recursive removal.

Study notes: start with `bng_re_dev_init()` as the canonical bring-up sequence; it reveals the dependency chain: register with BNGE, verify MSI-X, setup chip context, query HWRM version, allocate/enable RCFW channel, allocate stats context, initialize firmware. Cross-reference `bng_re_dev_uninit()` to confirm intended reverse teardown.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_fw.c`
Purpose: firmware communication layer for Broadcom RoCE, centered on CMDQ submission, CREQ completion processing, IRQ/tasklet handling, MMIO mailbox/doorbell mapping, and firmware initialize/deinitialize commands.

Important symbols/configuration: `bng_re_alloc_fw_channel`/`bng_re_free_rcfw_channel`; CREQ service path `bng_re_service_creq`; command path `__send_message_basic_sanity`, `__send_message`, `__wait_for_resp`, `bng_re_rcfw_send_message`; MMIO setup `bng_re_map_cmdq_mbox`, `bng_re_map_creq_db`; IRQ control `bng_re_rcfw_start_irq`, `bng_re_rcfw_stop_irq`; channel enable/disable `bng_re_enable_fw_channel`, `bng_re_disable_rcfw_channel`; firmware state commands `bng_re_init_rcfw`, `bng_re_deinit_rcfw`; timeout fallback mapper `bng_re_map_rc`.

Dependencies: PCI BAR mapping, Linux IRQ/tasklet APIs, Broadcom RoCE HSI command/event structures, hardware queue utilities from `bng_res.h`, and response helper macros from TLV/HSI headers.

Integration role: this is the slow-path transport between driver and device firmware. `bng_dev.c` uses it for initial bootstrap, while later provider operations likely use `bng_re_rcfw_send_message()` to create/modify/destroy RDMA objects.

Risks: command completion depends on cookie-indexed shared state and tasklet-based CREQ draining, so lock discipline is critical; timeout handling marks waiter dead and may map some destroy-like failures to success, which is convenient but can hide partial cleanup; `__wait_for_resp()` loops forever around timed waits until the entry clears, so true permanent stalls rely on underlying wake/error behavior; BAR/IRQ disable paths must match enable paths exactly.

Study notes: follow the state machine in order: allocate queues, map mailbox/doorbell, start IRQ/tasklet, `bng_re_start_rcfw()`, `INITIALIZE_FW`; then inspect how cookies and `crsqe_tbl` bridge synchronous callers to asynchronous CREQ completions.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_fw.h`
Purpose: firmware-channel constants, state structures, and inline helpers shared by `bng_fw.c` and higher layers.

Important symbols/configuration: BAR/doorbell constants like `BNG_FW_COMM_BASE_OFFSET`, `BNG_FW_COMM_TRIG_OFFSET`, `BNG_FW_CREQ_DB_LEN`; queue sizes `BNG_FW_CREQE_MAX_CNT`, `BNG_FW_CMDQE_MAX_CNT`; `struct bng_re_cmdq_ctx`, `bng_re_creq_ctx`, `bng_re_crsqe`, `bng_re_rcfw`, `bng_re_cmdqmsg`; helper inlines `bng_re_rcfw_cmd_prep`, `bng_re_fill_cmdqmsg`, `bng_re_get_cmd_slots`, `bng_re_set_cmd_slots`.

Dependencies: HSI/TLV definitions (`cmdq_base`, `creq_base`, `roce_tlv`, event structs), queue/resource structures from `bng_res.h`.

Integration role: defines the firmware ABI-facing bookkeeping used for every command and completion. It is the structural contract between device lifecycle code and firmware transport code.

Risks: duplicated macro `BNG_FW_CREQ_ENTRY_POLL_BUDGET` appears twice; `bng_re_set_cmd_slots()` mutates `req->cmd_size`, so callers must understand it is destructive and use `bng_re_get_cmd_slots()` before mutation if needed.

Study notes: worth reading before `bng_fw.c` because the field layout explains cookie tracking, command sizing, and the meaning of `FIRMWARE_*` flags.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_re.h`
Purpose: primary driver-private header for the Broadcom RoCE device model.

Important symbols/configuration: identity constants `BNG_RE_ADEV_NAME`, `BNG_RE_DESC`; MSI-X sizing `BNG_RE_MIN_MSIX`, `BNG_RE_MAX_MSIX`, `BNG_RE_CREQ_NQ_IDX`; core structs `bng_re_nq`, `bng_re_nq_record`, `bng_re_en_dev_info`, `bng_re_ring_attr`, and especially `bng_re_dev`.

Dependencies: `bng_res.h`, plus external Broadcom auxiliary and netdev/MSI-X types referenced in fields.

Integration role: centralizes shared device state passed across probe, firmware, resource, and debugfs code. `struct bng_re_dev` is the anchor object containing `ib_device`, BNGE linkage, chip/fw/resource state, debugfs root, and stats context.

Risks: visible flag usage is sparse, so field lifetime depends on conventions spread across files; `bng_re_nq` support appears only partially implemented in this subset.

Study notes: use `struct bng_re_dev` as the roadmap for the subsystem: every major file fills a different subset of its members.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_res.c`
Purpose: low-level memory/resource allocation helpers for stats contexts, page-based lists (PBLs), and hardware queues (HWQs).

Important symbols/configuration: stats DMA helpers `bng_re_alloc_stats_ctx_mem`, `bng_re_free_stats_ctx_mem`; PBL internals `bng_alloc_pbl`, `bng_free_pbl`; HWQ lifecycle `bng_re_alloc_init_hwq`, `bng_re_free_hwq`.

Dependencies: PCI DMA coherent allocation, `vmalloc`, page-size math/macros, HSI PTE flags like `PTU_PTE_VALID`, `PTU_PTE_LAST`, `PTU_PTE_NEXT_TO_LAST`, and resource/layout constants from `bng_res.h`.

Integration role: backs the firmware channel queues and likely other queue/table resources. `bng_fw.c` uses it to allocate CREQ/CMDQ memory with the correct multi-level page indirection expected by firmware.

Risks: multi-level PBL construction is complex and highly hardware-format-specific; pointer casting when filling PBL/PDE pages is subtle; failure unwinds are manual; queue depth/stride are rounded to powers of two, which can diverge from requested sizes and matters for consumers.

Study notes: `bng_re_alloc_init_hwq()` is the key algorithm here. Read it by the three addressing modes: direct level-0, one-level indirection, two-level indirection. Pair it with `bng_re_get_qe()` from the header to see how software indexes the resulting structure.

## `sources/bpf-next/drivers/infiniband/hw/bng_re/bng_res.h`
Purpose: shared resource-layout header for doorbells, chip context, PBL/HWQ structures, stats DMA, and helper macros/inlines.

Important symbols/configuration: queue math macros `HWQ_CMP`, `HWQ_FREE_SLOTS`; PBL sizing constants `MAX_PBL_LVL_*`; doorbell encoding constants and `BNG_RE_INIT_DBHDR`; structs `bng_re_reg_desc`, `bng_re_db_info`, `bng_re_chip_ctx`, `bng_re_pbl`, `bng_re_sg_info`, `bng_re_hwq_attr`, `bng_re_hwq`, `bng_re_stats`, `bng_re_res`; helper inlines `bng_re_get_qe`, `bng_re_ring_db`, `bng_re_ring_nq_db`, `bng_re_hwq_incr_cons`.

Dependencies: RoCE HSI constants for doorbell formats and capability flags.

Integration role: foundational internal ABI for the driver. Firmware transport and device init both depend on these structures to describe DMA-backed queues, doorbells, and per-device chip attributes.

Risks: `HWQ_FREE_SLOTS` assumes power-of-two queue sizing and correct producer/consumer discipline; `bng_re_get_qe()` does raw pointer arithmetic against `void *` page bases, so correctness depends on queue initialization invariants; doorbell epoch/toggle tracking is easy to misuse.

Study notes: this header is the best entry point for understanding the driver’s internal memory model. Read macros first, then `struct bng_re_hwq`, then see how `bng_res.c` populates it and how `bng_fw.c` consumes it.
