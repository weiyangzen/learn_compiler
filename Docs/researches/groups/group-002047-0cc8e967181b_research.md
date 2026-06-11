## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.c`

- `Purpose:` Main ARM SMMUv3 Linux IOMMU driver implementation. It covers hardware discovery/reset, queue management, stream/context descriptor programming, domain attach/detach, ATS/PASID/SVA flows, invalidation/TLB maintenance, interrupt handling, and platform probe/remove.
- `Important symbols/config:` `disable_msipolling` module param controls MSI-based `CMD_SYNC` completion. `arm_smmu_options[]` maps DT/ACPI quirks into `ARM_SMMU_OPT_*`. Static string tables (`event_str`, `event_class_str`) drive fault reporting. `arm_smmu_ops` and `arm_smmu_dirty_ops` expose the IOMMU core interface.
- `Queue core:` Low-level helpers (`queue_*`) manage producer/consumer state, overflow, polling, and endian-safe entry IO. The command queue path is the core concurrency hotspot: `arm_smmu_cmdq_issue_cmdlist()` allocates queue space locklessly, uses a per-entry `valid_map`, orders publication with `dma_wmb()`, optionally injects `CMD_SYNC`, and supports secondary queues via `impl_ops->get_secondary_cmdq`.
- `Descriptor programming:` `arm_smmu_write_entry()` is the central hitless-update mechanism for STE/CD writes. It computes used bits (`arm_smmu_get_ste_used()`, `arm_smmu_get_cd_used()`), safe transitions (`arm_smmu_get_ste_update_safe()`), and chooses between single-qword hitless updates and disruptive `V=0` rewrites. `arm_smmu_make_*_ste()` and `arm_smmu_make_s1_cd()` build hardware-visible formats from io-pgtable/domain state.
- `Invalidation model:` The driver maintains per-domain RCU invalidation arrays (`arm_smmu_invs_*`) describing ASID/VMID/ATS invalidations to emit on map/unmap. Attach/detach sequences splice masters into or out of those arrays before/after STE updates so invalidations reach both old and new domains during transitions. `arm_smmu_domain_inv_range()` is the fast path from IOTLB sync into CMDQ TLBI/ATC_INV batches.
- `Attach/ATS/PASID integration:` `arm_smmu_attach_prepare()` and `arm_smmu_attach_commit()` coordinate STE/CD changes with PCI ATS enable/disable ordering, PASID-backed CD allocation, IOPF registration, nested-vSMMU handling, and invalidation-array updates. `arm_smmu_set_pasid()` extends this to per-PASID CDs while keeping SID-level STE semantics consistent.
- `Interrupts/events:` `arm_smmu_evtq_thread()` decodes faults into `iommu_fault`/IOPF or nested-vmaster reports, `arm_smmu_priq_thread()` handles PRI requests, and `arm_smmu_gerror_handler()` handles global errors including command queue recovery via `arm_smmu_cmdq_skip_err()`.
- `Probe/reset path:` `arm_smmu_device_hw_probe()` derives features from IDR/IIDR, applies errata/firmware overrides, sizes queues/tables, and enables SVA/nesting features. `arm_smmu_device_reset()` programs CR0/CR1/CR2, installs stream/event/PRI queues, invalidates config/TLB state, sets up IRQs/MSIs, and enables the interface.
- `Dependencies/integration role:` Depends heavily on Linux IOMMU core, io-pgtable, DMA API, PCI ATS/PASID/PRI helpers, ACPI IORT / DT firmware plumbing, and optional iommufd/vSMMU hooks declared in the header. Vendor hooks enter through `impl_ops`.
- `Risks:` This file is concurrency-heavy and barrier-sensitive; correctness depends on subtle ordering between queue publication, hardware visibility, invalidation-array RCU updates, and ATS config changes. Queue error recovery rewrites commands in place. Memory leaks or stale invalidation targets are possible if attach sequencing is modified without preserving the documented ordering.
- `Study notes:` Read in this order: queue/CMDQ helpers, `arm_smmu_write_entry()`, invalidation-array functions, attach prepare/commit, domain map/unmap hooks, then probe/reset. The large block comments are important design documentation, not filler.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3.h`

- `Purpose:` Public/private header for the SMMUv3 driver family. It defines MMIO register layouts, hardware bitfields, queue/descriptor formats, core data structures, feature flags, and cross-file APIs.
- `Important symbols/config:` Register/bit macros cover IDR/CR/IRQ/GERROR/STRTAB/CMDQ/EVTQ/PRIQ spaces. Feature flags live in `ARM_SMMU_FEAT_*`; quirks/options in `ARM_SMMU_OPT_*`. Queue sizing and layout are controlled by `Q_*`, `CMDQ_*`, `EVTQ_*`, `PRIQ_*`.
- `Descriptor and queue ABI:` `struct arm_smmu_ste`, `struct arm_smmu_cd`, `struct arm_smmu_cmdq_ent`, and related masks are the hardware-facing binary contract. `CMDQ_OP_*`, `STRTAB_STE_*`, and `CTXDESC_CD_*` definitions are what the C file packs into little-endian qwords.
- `Core state structs:` `arm_smmu_device` owns features, queues, stream table config, VMID allocator, and implementation hooks. `arm_smmu_master` tracks per-device SIDs/CD table/ATS state. `arm_smmu_domain` tracks io-pgtable ops, invalidation arrays, attached devices, and stage-specific IDs.
- `Invalidation representation:` `arm_smmu_inv` and `arm_smmu_invs` encode the driver’s per-domain invalidation plan, including ATS-specific entries and `users` reference counts used during attach/detach merging and purging.
- `Implementation extensibility:` `struct arm_smmu_impl_ops` is the v3 vendor extension seam. It supports secondary command queues, implementation-specific reset/setup/removal, iommufd hardware info, and virtual IOMMU initialization.
- `Conditional integration:` Multiple APIs are compiled behind `CONFIG_ARM_SMMU_V3_SVA`, `CONFIG_TEGRA241_CMDQV`, and `CONFIG_ARM_SMMU_V3_IOMMUFD`; stub fallbacks make the main C file simpler by preserving call sites.
- `Risks:` Many constants are architectural ABI; changing masks or struct layout would silently break HW programming. The header mixes driver-private policy with externally visible KUnit/iommufd interfaces, so refactors have broad blast radius.
- `Study notes:` Treat this as the map for the `.c` file. Understanding `arm_smmu_cmdq_ent`, `arm_smmu_device`, `arm_smmu_master`, `arm_smmu_domain`, and `arm_smmu_impl_ops` makes the implementation much easier to follow.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/tegra241-cmdqv.c`

- `Purpose:` NVIDIA Tegra241 SMMUv3 extension providing CMDQ virtualization (`CMDQV`): multiple virtual interfaces (`VINTF`) and virtual command queues (`VCMDQ/LVCMDQ`) for both in-kernel use and iommufd-managed userspace acceleration.
- `Important symbols/config:` Module params `disable_cmdqv` and `bypass_vcmdq` control fallback/debug behavior. Register definitions describe the CMDQV global block, per-VINTF state, per-VCMDQ state, and VINTF-local logical queue windows.
- `Key structs:` `tegra241_cmdqv` embeds `arm_smmu_device`; `tegra241_vintf` embeds `arm_vsmmu`; `tegra241_vcmdq` embeds `iommufd_hw_queue` plus an `arm_smmu_cmdq`; `tegra241_vintf_sid` embeds `iommufd_vdevice` for virtual SID replacement.
- `Kernel integration role:` `tegra241_cmdqv_impl_ops` plugs into v3 via `get_secondary_cmdq`, `device_reset`, `device_remove`, `hw_info`, `get_viommu_size`, and `vsmmu_init`. For kernel traffic, `tegra241_cmdqv_get_cmdq()` load-balances supported TLBI/ATC commands across enabled VINTF0 logical queues instead of the base SMMU CMDQ.
- `Userspace integration:` The file exposes a viommu model to iommufd. Userspace can allocate VINTFs, mmap their register page, create logical VCMDQs backed by user-provided physical queue memory, and program virtual SID mappings. The ops tables (`tegra241_cmdqv_viommu_ops`) are the userspace entry point.
- `Error handling/reset:` `tegra241_cmdqv_isr()` reports per-VINTF/LVCMDQ errors; VINTF0 errors are recovered in-kernel by reusing `__arm_smmu_cmdq_skip_err()`, while user VINTFs emit viommu events. Reset/init paths carefully deinit/map/unmap queues in required HW order and flush stale ATC timeout state with a fallback `CMD_SYNC`.
- `Dependencies:` Depends on the v3 header and common queue helpers, iommufd viommu/hw-queue abstractions, platform resources/IRQs, and optional debugfs.
- `Risks:` The file assumes strict hardware ordering rules for mapping/unmapping LVCMDQs and serializes user operations with `lvcmdq_mutex`; violating these rules can strand hardware state. The queue selection logic for kernel-issued commands is explicitly temporary/load-balancing oriented, not a strong scheduling policy. Userspace paths trust physical queue backing/alignment checks to prevent invalid hardware programming.
- `Study notes:` Read probe/setup first, then `tegra241_cmdqv_get_cmdq()`, then VINTF/VCMDQ init/deinit ordering, then iommufd-specific VINTF/LVCMDQ/SID creation.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/Makefile`

- `Purpose:` Build recipe for the older non-v3 `drivers/iommu/arm/arm-smmu` driver family.
- `Important symbols/config:` `CONFIG_ARM_SMMU` builds `arm_smmu.o` from `arm-smmu.o arm-smmu-impl.o arm-smmu-nvidia.o`. Qualcomm-specific pieces are added behind `CONFIG_ARM_SMMU_QCOM` and `CONFIG_ARM_SMMU_QCOM_DEBUG`. `CONFIG_QCOM_IOMMU` separately builds `qcom_iommu.o`.
- `Integration role:` Shows that `arm-smmu-impl.c` and `arm-smmu-nvidia.c` are part of the legacy Arm SMMU driver object, not the v3 driver. This separation matters when comparing vendor-hook structure between generations.
- `Risks:` Kconfig combinations control object composition; missing a config guard here would create link errors or dead code.
- `Study notes:` Use this file to keep the v2/v3 codepaths mentally separate. The preceding `arm-smmu-v3/*` files are not built through this Makefile.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-impl.c`

- `Purpose:` Vendor/platform quirk layer for the legacy Arm SMMU driver. It overrides register access, reset, context setup, and module init/exit behavior for specific implementations.
- `Important symbols/config:` `calxeda_impl` remaps secure GR0 registers into non-secure aliases. `cavium_impl` works around CN88xx erratum 27704 by globally offsetting ASID/VMID allocation across SMMUs. `arm_mmu500_impl` and `mrvl_mmu500_impl` handle MMU-500-specific reset and Marvell 64-bit access quirks.
- `Key logic:` `arm_mmu500_reset()` clears cache lock, enables TLB bypass behavior for unmatched stream IDs, and optionally disables the next-page prefetcher under `CONFIG_ARM_SMMU_MMU_500_CPRE_ERRATA`. Marvell’s path hides AArch64 page-table format support to avoid broken 64-bit interconnect accesses.
- `Integration role:` `arm_smmu_impl_init()` is the legacy driver’s quirk dispatcher. It selects model-specific behavior first, then DT-compatible integration quirks, then chains into NVIDIA and Qualcomm helpers.
- `Dependencies:` Uses the legacy `arm-smmu.h` API surface and optional Qualcomm/NVIDIA helpers linked by the Makefile.
- `Risks:` These quirks change architectural assumptions such as ASID/VMID numbering and supported page-table formats. Ordering in `arm_smmu_impl_init()` matters because later platform overrides may depend on earlier model selection.
- `Study notes:` This file is useful for contrast with v3’s `impl_ops`: same idea, different extension surface. Focus on how errata are localized into alternate register accessors and init hooks.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-nvidia.c`

- `Purpose:` NVIDIA integration layer for the legacy Arm SMMU driver, mainly for Tegra194/Tegra234 MMU-500-based systems with multiple synchronized SMMU instances and memory-controller SID override coordination.
- `Important symbols/config:` `MAX_SMMU_INSTANCES` caps mirrored instances at 2. `struct nvidia_smmu` extends the legacy device with extra MMIO bases and a `tegra_mc` handle. Two impl tables exist: full mirrored behavior and a single-instance fallback.
- `Key logic:` Register writes (`nvidia_smmu_write_reg*`) broadcast across all participating instances, while reads come from instance 0. `nvidia_smmu_tlb_sync()` waits until all mirrored instances quiesce. Fault handlers iterate across instances and all context banks.
- `Integration role:` `nvidia_smmu_probe_finalize()` hands devices to the Tegra memory controller for SID override programming after probe/attach. `nvidia_smmu_init_context()` restricts `pgsize_bitmap` to `PAGE_SIZE` on Tegra194/234 to avoid walk-cache errata with large mappings.
- `Dependencies:` Relies on the Tegra memory controller API (`soc/tegra/mc.h`), DT compatibles, platform resources, and the legacy `arm-smmu.h` driver hooks.
- `Risks:` Multi-instance mirroring means every register/TLB path must stay symmetric; a missed broadcast can desynchronize translation hardware. The page-size restriction is a functional workaround with performance implications.
- `Study notes:` This file is a good example of platform integration beyond simple register quirks: it couples multiple SMMU instances and an external memory-controller programming model into the generic legacy driver.
