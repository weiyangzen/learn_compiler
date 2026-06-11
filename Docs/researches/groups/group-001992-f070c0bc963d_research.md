## `sources/bpf-next/drivers/infiniband/hw/irdma/hmc.c`
- Purpose: implements Host Memory Cache object lifecycle: map resource ranges to segment/page descriptors, allocate DMA-backed backing pages, program/clear SDs through CQP, and tear them down.
- Important symbols: `irdma_find_sd_index_limit()` / `irdma_find_pd_index_limit()` translate HMC object index ranges into SD/PD ranges using `IRDMA_HMC_DIRECT_BP_SIZE` and `IRDMA_HMC_PAGED_BP_SIZE`; `irdma_hmc_sd_one()` and `irdma_hmc_sd_grp()` build `irdma_update_sds_info` batches; `irdma_sc_create_hmc_obj()` / `irdma_sc_del_hmc_obj()` are the main public entry points.
- Dependencies: relies on `struct irdma_hmc_info` / SD/PD structures from `hmc.h`, register bitfields from `irdma.h`, DMA alloc/free APIs, and `dev->cqp->process_cqp_sds` plus helpers like `irdma_add_sd_table_entry()`, `irdma_add_pd_table_entry()`, `irdma_remove_pd_bp()`.
- Integration role: this is the allocator/programmer layer underneath device bring-up in `hw.c`; PBLE setup in `pble.c` also reuses the SD/PD table primitives here.
- Risks/study notes: several paths mutate refcounts and validity bits separately from hardware programming, so unwind correctness matters. `irdma_remove_pd_bp()` invalidates PF PD cache using `idx` instead of `rel_pd_idx`, which is worth double-checking against register semantics. `irdma_hmc_sd_one()` writes into `sdinfo.entry` without zeroing `sdinfo`, so structure layout assumptions matter.

## `sources/bpf-next/drivers/infiniband/hw/irdma/hmc.h`
- Purpose: declares HMC constants, resource enums, in-memory SD/PD/HMC bookkeeping structures, and public HMC APIs.
- Important symbols: `enum irdma_hmc_rsrc_type` defines all tracked object classes; `enum irdma_sd_entry_type` separates paged vs direct backing; `struct irdma_hmc_info` is the top-level HMC state including `sd_table` and `sd_indexes`.
- Configuration constants: `IRDMA_HMC_MAX_BP_COUNT`, `IRDMA_HMC_PD_CNT_IN_SD`, `IRDMA_HMC_DIRECT_BP_SIZE`, `IRDMA_HMC_PAGED_BP_SIZE`, `IRDMA_HMC_MAX_SD_COUNT` drive sizing and descriptor math across the implementation.
- Dependencies: pulls in `defs.h`; exposed APIs are consumed by bring-up/teardown (`hw.c`) and PBLE management (`pble.c`).
- Risks/study notes: `sd_indexes` is a large fixed array used as a temporary worklist for add/remove operations, so callers must keep `add_sd_cnt`/`del_sd_cnt` bounded. `mem_loc` in `irdma_hmc_obj_info` is important because several code paths skip allocation when the object lives in local device memory.

## `sources/bpf-next/drivers/infiniband/hw/irdma/hw.c`
- Purpose: central hardware control/runtime orchestration for queue creation, interrupt handling, HMC object setup, resource bitmap initialization, CQP/AEQ/CEQ/CCQ lifecycles, and several CQP-based control operations.
- Important symbols: `rsrc_limits_table` selects QP-scale profiles; `iw_hmc_obj_types[]` defines HMC creation/destruction order; `irdma_ctrl_init_hw()` / `irdma_ctrl_deinit_hw()` manage control-plane init; `irdma_rt_init_hw()` / `irdma_rt_deinit_hw()` manage runtime networking/CM resources.
- Interrupt/event flow: `irdma_process_ceq()` dispatches normal vs reserved CQ completions; `irdma_process_aeq()` handles async QP/CQ/SRQ/CQP events and drives disconnect/terminate/reset behavior; tasklets `irdma_dpc()` and `irdma_ceq_dpc()` re-enable MSI-X after draining.
- Dependencies: heavy user of `main.h` types, HMC APIs from `hmc.c`, PBLE APIs from `pble.c`, low-level `irdma_sc_*`/`irdma_cqp_*` entry points from `protos.h`, and generation-specific `irq_ops` / hardware init.
- Risks/study notes: init-state unwinding is explicit and order-sensitive; failures after partial setup rely on `init_state` transitions being exact. Event handlers mix multiple lock domains (`ce_lock`, qptable/cqtable locks, per-QP locks), so race reasoning is important. `irdma_del_hmc_objects()` checks `dev->hmc_info` counts even when passed another `hmc_info`, so shared/non-shared HMC teardown deserves scrutiny.

## `sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_hw.c`
- Purpose: generation-1 hardware description and glue for register addresses, stat offsets, masks/shifts, IRQ programming, and capability limits.
- Important symbols: `i40iw_regs[]`, `i40iw_stat_offsets[]`, `i40iw_masks[]`, `i40iw_shifts[]` populate the generic `irdma_sc_dev` tables; `i40iw_irq_ops` provides gen1 CEQ/AEQ/IRQ callbacks; `i40iw_init_hw()` installs everything into `dev`.
- Dependencies: uses register constants/macros from `i40iw_hw.h`, common register indexes from `irdma.h`, and `irdma_cfg_aeq` from shared code.
- Integration role: `irdma_sc_dev_init()` can call this generation-specific initializer so the generic paths in `hw.c` can use `dev->hw_regs`, `dev->irq_ops`, and capability fields without per-gen branching.
- Risks/study notes: `dev->hw_regs[i]` is filled as `i40iw_regs[i] + hw_addr`, except the DB region entry which uses `NULL`; callers must treat that slot as an offset base, not a real MMIO pointer. Capability caps here are the hard upper bounds before HMC/FPM further constrains them.

## `sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_hw.h`
- Purpose: declares gen1 i40iw register addresses, field masks/shifts, device capability constants, and `i40iw_init_hw()`.
- Important symbols/configuration: PF/VF BAR offsets for CQP/CQ/AEQ/WQE registers, interrupt control registers such as `I40E_PFINT_CEQCTL(_INTPF)`, HMC invalidation registers, and gen1 limits like `I40IW_MAX_WQ_ENTRIES`, `I40IW_MAX_PDS`, `I40IW_FIRST_VF_FPM_ID`.
- Dependencies: paired directly with `i40iw_hw.c`; common code consumes the masks/shifts via the `dev->hw_masks` / `dev->hw_shifts` tables.
- Integration role: acts as the ABI-ish description layer for gen1 MMIO and queue/resource encoding.
- Risks/study notes: this file hardcodes many hardware bit positions used indirectly through generic index tables, so index ordering between arrays and `enum irdma_*` in `irdma.h` must stay synchronized.

## `sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_if.c`
- Purpose: generation-1 LAN-client integration with the `i40e` auxiliary/client interface: open/close the RDMA function, propagate L2 changes, and request resets through the LAN driver.
- Important symbols: `i40iw_open()` allocates `irdma_device`/`irdma_pci_f`, fills gen1 identity, runs `irdma_ctrl_init_hw()` then `irdma_rt_init_hw()`, and registers the IB device; `i40iw_close()` unregisters on shutdown/reset; `i40iw_l2param_change()` forwards MTU updates.
- Dependencies: depends on `main.h`, `i40iw_hw.h`, and `<linux/net/intel/i40e_client.h>`; calls shared init/teardown and IB registration helpers.
- Integration role: this is the gen1 entrypoint that binds the generic irdma stack to the i40e LAN driver's device model.
- Risks/study notes: resource unwind is conventional but manual. `i40iw_open()` sets `rf` only after `i40iw_fill_device_info()` populates `iwdev->rf`; reviewing that indirection is useful when tracing ownership. QoS handling only infers `dcb_vlan_mode` by comparing qset handles, so semantics come from the LAN interface contract.

## `sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_hw.c`
- Purpose: generation-2 hardware descriptor setup for register maps, masks/shifts, IRQ ops, stat layout, and capability defaults.
- Important symbols: `icrdma_regs[]`, `icrdma_masks[]`, `icrdma_shifts[]`, `icrdma_hw_stat_map[]`; `icrdma_irq_ops` adds CEQ programming and interrupt enable/disable; `icrdma_init_hw()` fills `irdma_sc_dev`.
- Dependencies: uses `icrdma_hw.h` constants and common generic enums from `irdma.h`.
- Integration role: provides the gen2 implementation detail layer consumed by shared queue, interrupt, and stats paths.
- Risks/study notes: IRQ MMIO indexing differs between gen1 and later hardware, and the code branches on `hw_rev` inside `icrdma_ena_irq()` / `icrdma_disable_irq()`. The stat map encodes split-field placement (`lo`/`hi` bit offsets) and is easy to misuse if readers assume linear counters.

## `sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_hw.h`
- Purpose: declares gen2 register offsets, bitfields, DB region layout, and a small set of capability constants.
- Important symbols/configuration: PF/VF queue registers, `GLINT_DYN_CTL`, `GLINT_CEQCTL`, `PFHMC_PDINV`, `GLINT_RATE`, and bit encodings such as `ICRDMA_CQPSQ_CQ_CQID`.
- Dependencies: included by `icrdma_hw.c`; also includes common `irdma.h`.
- Integration role: hardware description header for the ice-based gen2 implementation.
- Risks/study notes: `VFPE_CQARM1` appears duplicated, which is harmless if identical but worth noting. Capability constants here are intentionally sparse compared with gen1/gen3 because more attributes are generic or filled elsewhere.

## `sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_if.c`
- Purpose: generation-2/ice auxiliary-driver integration, including QoS extraction, TC-change preparation, reset handling, MSI-X allocation through ICE, probe/remove, and IIDC event processing.
- Important symbols: `icrdma_fill_qos_info()` translates ICE QoS into `irdma_l2params`; `icrdma_iidc_event_handler()` handles MTU/TC/critical-error events; `icrdma_probe()` allocates the device, initializes interrupts, runs shared HW init, and registers the IB device.
- Dependencies: uses `main.h` plus `<linux/net/intel/iidc_rdma_ice.h>` and ICE helper APIs like `ice_alloc_rdma_qvector()`, `ice_add_rdma_qset()`, `ice_rdma_request_reset()`.
- Integration role: this is the gen2 platform binding. It also supplies `register_qset` / `unregister_qset` callbacks used by shared QoS/work-scheduler logic.
- Risks/study notes: TC change handling suspends all QPs and waits on `suspend_wq`, so event ordering and timeout behavior matter. MSI-X allocation is best-effort and can shrink `rf->msix_count`, which directly changes CEQ topology later.

## `sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_hw.c`
- Purpose: generation-3+ hardware setup for interrupt ops, capability flags, stat map installation, and MMIO region address resolution across multiple mapped regions.
- Important symbols: `ig3rdma_irq_ops` only provides generic enable/disable hooks; `ig3rdma_hw_stat_map[]` defines gen3 stats indices; `ig3rdma_init_hw()` fills feature flags such as `IRDMA_FEATURE_64_BYTE_CQE`, `IRDMA_FEATURE_SRQ`, and page-size/device-page limits; `ig3rdma_get_reg_addr()` resolves register offsets to actual mapped regions.
- Dependencies: depends on `ig3rdma_hw.h`, `protos.h`, and generic `irdma` types.
- Integration role: abstracts newer IDPF-style hardware where MMIO space is split into a core RDMA region plus auxiliary mapped regions, unlike simple base+offset generations.
- Risks/study notes: IRQ register spacing differs for PF vs VF (`0x400` stride vs dense indexing), so callers must pass the correct `is_pf`. `ig3rdma_get_reg_addr()` warns once if a register offset misses all regions, making bad region metadata a likely hard failure.

## `sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_hw.h`
- Purpose: declares gen3 region geometry, capability constants, and the public MMIO/virtual-channel helpers.
- Important symbols/configuration: PF/VF RDMA region offsets and lengths, push-page limits, inline data size, IRD/ORD caps, and `ig3rdma_get_reg_addr()` / `ig3rdma_vchnl_send_sync()`.
- Dependencies: shared by `ig3rdma_hw.c` and `ig3rdma_if.c`.
- Integration role: small hardware contract for IDPF-backed gen3 operation where register lookup is no longer a trivial BAR offset.
- Risks/study notes: `IG3_MAX_APFS`/`IG3_MAX_AVFS` feed function-count limits in `ig3rdma_init_hw()`. Region constants are critical because the probe path ioremaps based on them directly.

## `sources/bpf-next/drivers/infiniband/hw/irdma/ig3rdma_if.c`
- Purpose: generation-3 core auxiliary-driver binding for IDPF/IIDC devices, including virtual-channel setup, MMIO region mapping, reset/event handling, and control-plane-only probe/remove.
- Important symbols: `ig3rdma_vchnl_init()` initializes shared virtual-channel state and may downgrade/adjust `hw_rev`; `ig3rdma_cfg_regions()` maps the RDMA region and records extra memory windows; `ig3rdma_core_probe()` sets up `irdma_pci_f`, runs `irdma_ctrl_init_hw()`, and enables the vport device.
- Dependencies: uses `main.h`, `ig3rdma_hw.h`, and `<linux/net/intel/iidc_rdma_idpf.h>`; relies on shared virtual-channel helpers like `irdma_sc_vchnl_init()`.
- Integration role: unlike gen1/gen2, this path only brings up the core RDMA control function. Runtime per-vport device creation is handled separately in `main.c`.
- Risks/study notes: cleanup order matters because region mappings, workqueues, and vchnl mutexes are created before shared control-plane init. `ig3rdma_vchnl_send_sync()` marks `vchnl_up = false` on timeout, which likely cascades through many later control operations.

## `sources/bpf-next/drivers/infiniband/hw/irdma/irdma.h`
- Purpose: common hardware-facing definitions shared across generations: register-index enums, masks/shifts enum ordering, capability structs, multicast context structs, and generation init prototypes.
- Important symbols: `enum irdma_registers`, `enum irdma_shifts`, `enum irdma_masks` are the index contracts used by per-generation register/mask arrays; `struct irdma_uk_attrs` and `struct irdma_hw_attrs` hold negotiated hardware capabilities.
- Dependencies: consumed by all generation-specific hardware files and generic code in `hw.c`.
- Integration role: this is the cross-generation ABI layer inside the driver, allowing generic code to use indexed tables instead of hardcoding per-device registers.
- Risks/study notes: array order must stay synchronized with all per-generation `*_regs`, `*_masks`, and `*_shifts` initializers. `enum irdma_vers` drives many feature/branch decisions across bring-up and teardown.

## `sources/bpf-next/drivers/infiniband/hw/irdma/main.c`
- Purpose: module entry/exit, notifier registration, and generation-3 vport auxiliary-driver support layered on top of the core RDMA function.
- Important symbols: `irdma_register_notifiers()` / `irdma_unregister_notifiers()` hook IPv4/IPv6/netdevice events; `ig3rdma_vport_probe()` creates an `irdma_device` for a vport and runs runtime init only; `irdma_init_module()` registers the gen1/gen2/gen3 auxiliary drivers.
- Dependencies: uses `main.h` and `<linux/net/intel/iidc_rdma_idpf.h>`; references auxiliary driver objects declared in other files.
- Integration role: top-level module orchestrator and the missing half of gen3 device composition, where core control state comes from `ig3rdma_if.c` and per-vport runtime state comes from this file.
- Risks/study notes: `irdma_exit_module()` unregisters drivers in a different order than registration but still covers all of them. `irdma_log_invalid_mtu()` has a visible `"\\n"` in the IPv6 warning string, suggesting an escaped newline typo in log output.

## `sources/bpf-next/drivers/infiniband/hw/irdma/main.h`
- Purpose: master internal header for the Linux driver half: includes subsystem headers, driver constants, init-state enum, major runtime structs (`irdma_pci_f`, `irdma_device`, queue wrappers), and many helper prototypes.
- Important symbols: `enum init_completion_state` controls unwind sequencing; `struct irdma_pci_f` aggregates almost all control-plane state; `struct irdma_device` is the IB-facing runtime object; `irdma_alloc_rsrc()` / `irdma_free_rsrc()` are inline bitmap allocators.
- Dependencies: includes nearly every local header plus RDMA/net/kernel headers; all C files in this subset depend on it directly or indirectly.
- Integration role: canonical ownership/model definition for the driver. Many fields established here are filled by generation-specific `*_if.c` and consumed by generic `hw.c`.
- Risks/study notes: `irdma_pci_f` is large and spans both control-plane and runtime ownership, so understanding lifetime requires tracking `init_state`, `iwdev`, and gen-specific setup paths. Resource bitmaps and table pointers are colocated in one `mem_rsrc` allocation, making layout functions like `irdma_set_hw_rsrc()` important.

## `sources/bpf-next/drivers/infiniband/hw/irdma/osdep.h`
- Purpose: OS abstraction header for Linux-specific DMA/memory structs and platform service prototypes.
- Important symbols: `struct irdma_dma_mem`, `struct irdma_virt_mem`, and wrappers/prototypes for MMIO (`wr32`, `rd32`, `rd64`), VM page mapping, CQP/HMC helpers, termination helpers, and refcount helpers.
- Dependencies: imported by low-level implementation files such as `hmc.c`, `pble.c`, and generation-specific HW code.
- Integration role: bridges generic/sc-layer code to Linux kernel primitives without exposing all Linux details in every shared header.
- Risks/study notes: many helpers declared here are central to hidden code paths not included in this prompt, so this header is a good index for what platform functions exist outside this subset.

## `sources/bpf-next/drivers/infiniband/hw/irdma/pble.c`
- Purpose: manages PBLE (page-based list entry) resource memory, including carving FPM space into chunks, choosing direct vs paged SD backing, and allocating/freeing level-1/level-2 PBLE tables.
- Important symbols: `irdma_hmc_init_pble()` initializes PBLE accounting from the HMC PBLE object; `add_pble_prm()` grows available PBLE memory; `irdma_get_pble()` / `irdma_free_pble()` allocate/free PBLEs; `get_lvl1_pble()` / `get_lvl2_pble()` build single-level or root+leaf PBLE structures.
- Dependencies: tightly coupled to HMC primitives from `hmc.c`, PBLE metadata from `pble.h`, and generic device state from `osdep.h` / `protos.h`.
- Integration role: PBLE backing is set up after CEQs during `irdma_ctrl_init_hw()` and underpins memory registration / page list features elsewhere.
- Risks/study notes: PBLE growth can allocate new SDs on-demand while holding `pble_mutex_lock`, so failure paths must unwind both PBLE bookkeeping and HMC state. Direct-vs-paged policy changes with hardware generation and privilege. `add_pble_prm()` decides whether to program the SD based on `sd_entry->valid`, but also mutates that flag at the end, so ordering is subtle.

## `sources/bpf-next/drivers/infiniband/hw/irdma/pble.h`
- Purpose: declares PBLE constants, allocation levels, chunk metadata, allocator state, and PBLE public APIs.
- Important symbols: `enum irdma_pble_level`, `struct irdma_pble_alloc`, `struct irdma_chunk`, `struct irdma_hmc_pble_rsrc`, and helper structs `sd_pd_idx` / `irdma_add_page_info`.
- Configuration constants: `PBLE_PER_PAGE`, `PBLE_SHIFT`, `HMC_PAGED_BP_SHIFT`, `PBLE_512_SHIFT` define PBLE geometry and chunk math.
- Dependencies: consumed by `pble.c` and by callers needing PBLE handles such as AEQ virtual mapping in `hw.c`.
- Integration role: the struct layout here is the contract for both PBLE PRM bookkeeping and higher-level users that need FPM indices or page lists.
- Risks/study notes: `enum irdma_alloc_type` names direct backing as `PBLE_SD_CONTIGOUS` (typo preserved in API). `struct irdma_hmc_pble_rsrc` exposes many debug counters that are useful when tracing allocator behavior.

## `sources/bpf-next/drivers/infiniband/hw/irdma/protos.h`
- Purpose: declaration hub for the lower-level shared “sc” and CQP/HMC/stat/VSI interfaces used by this driver layer.
- Important symbols: bring-up (`irdma_sc_dev_init`, `irdma_cfg_fpm_val`, `irdma_sc_static_hmc_pages_allocated`), queue/event ops (`irdma_cqp_ceq_cmd`, `irdma_cqp_aeq_cmd`), stats/QoS helpers, QP suspend/resume, and connection termination hooks.
- Dependencies: included by generic control code (`hw.c`), HMC/PBLE code, and likely hidden source files implementing the hardware-specific command engine.
- Integration role: this header defines most of the boundary between the Linux-facing driver half and the shared hardware control logic.
- Risks/study notes: many functions here are the real side-effecting primitives behind the wrappers in this subset; tracing initialization requires correlating `hw.c` calls with these declarations.
