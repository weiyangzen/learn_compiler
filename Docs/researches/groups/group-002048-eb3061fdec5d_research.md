## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom-debug.c`
- Purpose: Qualcomm debug-side extension for Arm SMMU, mainly to diagnose TLB sync deadlocks and enrich context-fault handling with TBU/ATOS-based hardware translation checks.
- Important symbols/config: `struct qcom_tbu`, global `tbu_list`, `atos_lock`, `qcom_smmu_tlb_sync_debug()`, `qcom_tbu_halt()/resume()`, `qcom_tbu_trigger_atos()`, `qcom_iova_to_phys()`, `qcom_smmu_context_fault()`, `qcom_tbu_probe()`. Most register programming is via `DEBUG_*` constants and `TBU_DBG_TIMEOUT_US`.
- Dependencies: core Arm SMMU helpers from `arm-smmu.h`, Qualcomm extension metadata from `arm-smmu-qcom.h`, SCM register reads (`qcom_scm_io_readl`), clocks/interconnect votes, io-pgtable TLB flush helpers, DT phandles for `"qcom,stream-id-range"`.
- Integration role: hooked from the Qualcomm impl for threaded context-fault handling and post-timeout TLB diagnostics; `qcom_tbu_probe()` populates a side registry of TBUs matched later by stream ID and parent SMMU DT node.
- Risks: global mutable TBU registry and ATOS serialization are coarse-grained; debug flows temporarily disable fault reporting and halt the bus; the function `qcom_iova_to_phys()` returns `phys_addr_t` but propagates some negative error codes directly; behavior depends on debug config and TBU DT nodes being present.
- Study notes: the interesting path is `qcom_smmu_context_fault()` -> software walk -> optional ATOS verification -> special `-EBUSY/-EAGAIN` stall handling; `halt_count` is a nested halt reference count, not just a boolean.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.c`
- Purpose: Qualcomm-specific Arm SMMU implementation layer selecting SoC quirks, Adreno behavior, bypass workarounds, reset hooks, and the optional TBU helper driver.
- Important symbols/config: `qcom_smmu_actlr_client_of_match`, `qcom_smmu_tlb_sync()`, Adreno helpers (`qcom_adreno_smmu_write_sctlr`, `*_set_stall`, `*_set_ttbr0_cfg`, `*_alloc_context_bank`), `qcom_smmu_cfg_probe()` for S2CR/bypass quirks, `qcom_smmu_write_s2cr()`, `qcom_smmu_create()`, SoC match tables and `qcom_smmu_impl_of_match[]`.
- Dependencies: generic Arm SMMU `impl` hook surface, Qualcomm SCM availability, Adreno private interface (`adreno_smmu_priv`), OF/ACPI matching, and `qcom_tbu_probe()` from the debug file.
- Integration role: instantiated by `qcom_smmu_impl_init()` from the generic Arm SMMU probe path; supplies alternative `struct arm_smmu_impl` tables for generic Qualcomm, SMMU-500, and Adreno variants.
- Risks: many behaviors are DT-compatible gated; bypass emulation consumes a context bank and rewrites S2CR meaning; GPU TTBR0/TTBR1 switching is stateful and rejects repeated misuse; `devm_krealloc()` changes the concrete object layout from `arm_smmu_device` to `qcom_smmu`.
- Study notes: the two main themes are ACTLR tuning per client and firmware/hypervisor workarounds, especially the “BYPASS writes become FAULT” quirk handled in `qcom_smmu_cfg_probe()` and `qcom_smmu_write_s2cr()`.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.h`
- Purpose: shared Qualcomm Arm SMMU definitions for the main Qualcomm impl and optional debug/TBU support.
- Important symbols/config: `struct qcom_smmu`, `enum qcom_smmu_impl_reg_offset`, `struct qcom_smmu_config`, `struct qcom_smmu_match_data`, and the exported debug hooks `qcom_smmu_context_fault()`, `qcom_smmu_tlb_sync_debug()`, `qcom_tbu_probe()`.
- Dependencies: generic Arm SMMU types (`struct arm_smmu_device`, `struct arm_smmu_impl`), OF match types, platform device types.
- Integration role: carries Qualcomm per-instance metadata (`data`, bypass quirk state, stall bitmap) and compile-time debug stubs so the main Qualcomm file can call into debug helpers unconditionally.
- Risks: `stall_enabled` is a `u32` bitmap keyed by context-bank index, so the tracking surface is narrower than the generic core’s maximum context-bank count.
- Study notes: `cfg` in `qcom_smmu_match_data` is optional and only used by debug/TLB-timeout reporting for implementation-defined register offsets.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu.c`
- Purpose: the generic Arm SMMUv1/v2 driver implementing probe/reset, context-bank setup, stream-map management, attach/detach, fault handling, TLB maintenance, and IOMMU core integration.
- Important symbols/config: module params `force_stage` and `disable_bypass`; runtime-PM helpers; `__arm_smmu_tlb_sync()` plus S1/S2 flush ops; `arm_smmu_read/print_context_fault_info()` and default fault handlers; `arm_smmu_init_domain_context()`; `arm_smmu_write_context_bank()`; stream-map allocation (`arm_smmu_find_sme`, `arm_smmu_master_alloc_smes`); `arm_smmu_device_probe()/reset()`, and `arm_smmu_ops`.
- Dependencies: io-pgtable backends, IOMMU core, OF/ACPI/IORT, PCI/FSL MC grouping, runtime PM, `dma-iommu.c`, and vendor impl entry points such as `qcom_smmu_impl_init()`.
- Integration role: this is the framework driver. Vendor files plug in via `struct arm_smmu_impl` callbacks for config probe, reset, TLB sync, context fault policy, context-bank allocation, S2CR writes, and SCTLR programming.
- Risks: large quirk surface across DT, ACPI, legacy bindings, and vendor hooks; domain initialization is delicate because IRQs are requested only after page tables and context banks are ready; hard translation (`arm_smmu_iova_to_phys_hard`) is only used for stage-1 domains with `ARM_SMMU_FEAT_TRANS_OPS`.
- Study notes: good anchor points are `arm_smmu_device_cfg_probe()` for capability discovery, `arm_smmu_init_domain_context()` for stage/format selection, and `arm_smmu_attach_dev()` for how per-device stream mappings become context-bank translations.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/arm-smmu.h`
- Purpose: core register map, bitfields, feature flags, internal structs, and inline helpers for the Arm SMMU driver family.
- Important symbols/config: all `ARM_SMMU_*` register/bit macros, `struct arm_smmu_device`, `arm_smmu_domain`, `arm_smmu_cfg`, `arm_smmu_cb`, `arm_smmu_impl`, helper macros for GR0/GR1/CB addressing, `arm_smmu_lpae_tcr()/tcr2()/vtcr()`, and `__arm_smmu_alloc_bitmap()`.
- Dependencies: Linux IOMMU/io-pgtable infrastructure and relaxed MMIO helpers.
- Integration role: shared ABI between the generic driver and vendor backends; Qualcomm and older Qualcomm secure-IOMMU code both reuse these register definitions.
- Risks: duplicated `ARM_SMMU_RESUME_TERMINATE` macro definition is visible here; `ARM_SMMU_MAX_CBS` statically caps tracked context banks at 128; many helpers assume correct `pgshift/numpage` initialization from probe.
- Study notes: understanding `ARM_SMMU_CB(s, n)` and the `impl` callback table is key, since most vendor specialization happens by overriding these otherwise-generic access paths.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu/qcom_iommu.c`
- Purpose: older Qualcomm secure-IOMMU driver, separate from the Arm SMMU path, with explicit per-context-bank child devices and secure monitor interactions.
- Important symbols/config: `struct qcom_iommu_dev`, `qcom_iommu_ctx`, `qcom_iommu_domain`, `qcom_flush_ops`, `qcom_iommu_fault()`, `qcom_iommu_init_domain()`, `qcom_iommu_of_xlate()`, secure helpers `qcom_iommu_sec_ptbl_init()` and `qcom_scm_restore_sec_cfg()`, plus `qcom_iommu_ctx_probe()` and `qcom_iommu_device_probe()`.
- Dependencies: Qualcomm SCM secure APIs, reused Arm SMMU register macros, OF child-platform population, runtime PM, and device links.
- Integration role: registers `qcom-iommu` and `qcom-iommu-ctx` platform drivers; device-tree `iommus` args name a context-bank ASID directly, and attachment programs each referenced child context.
- Risks: stage/page-table model is fixed to `ARM_32_LPAE_S1` with 32-bit IOVA and 40-bit output assumptions; secure page-table initialization is guarded by a global static `allocated`; several PM paths use `pm_runtime_get_sync()`/`put_sync()` without explicit error checks.
- Study notes: secured contexts are intentionally not programmed by Linux (`secured_ctx` short-circuits setup), but still carry a `domain` pointer so faults can be routed and identity detach can clear state.

## `sources/bpf-next/drivers/iommu/dma-iommu.c`
- Purpose: generic DMA-API glue for IOMMU-backed devices, covering IOVA management, deferred flush queues, MSI remapping, SWIOTLB interaction, SG handling, and DMA allocation helpers.
- Important symbols/config: `struct iommu_dma_cookie`, `iommu_dma_msi_cookie`, flush-queue code (`queue_iova`, `fq_flush_iotlb`, `iommu_dma_init_fq()`), cookie lifecycle (`iommu_get_dma_cookie()`/`iommu_put_dma_cookie()`), domain setup (`iommu_dma_init_domain()`), map/unmap paths for linear and SG DMA, noncontiguous allocation helpers, and the explicit DMA-IOVA API (`dma_iova_try_alloc/link/sync/unlink/destroy`).
- Dependencies: IOMMU core, IOVA allocator, SWIOTLB, PCI P2PDMA, ACPI IORT / OF reserved-region helpers, memory-management helpers, MSI descriptors.
- Integration role: used by IOMMU drivers to back DMA domains and reserved-region handling; `arm-smmu.c` and `exynos-iommu.c` consume exported helpers from this file.
- Risks: the SG map path temporarily rewrites `scatterlist` offsets/lengths in-place; deferred flush mode can silently downgrade to strict DMA mode if queue setup fails; bounce-buffer handling for untrusted or unaligned devices adds several corner cases.
- Study notes: the core mental model is “IOVA allocation + iommu_map/unmap + optional queued free”; `iova_offset()`/`iova_align()` drive nearly every boundary calculation.

## `sources/bpf-next/drivers/iommu/dma-iommu.h`
- Purpose: small internal header exposing the dma-iommu service surface and disabled-feature stubs.
- Important symbols/config: `iommu_setup_dma_ops()`, DMA/MSI cookie management, `iommu_dma_init_fq()`, `iommu_dma_get_resv_regions()`, `iommu_dma_sw_msi()`, and `iommu_dma_forcedac`.
- Dependencies: only `linux/iommu.h` at the header level; actual functionality is conditional on `CONFIG_IOMMU_DMA`.
- Integration role: shared by IOMMU drivers that need DMA-domain wiring or generic reserved-region/MSI helpers.
- Risks: when `CONFIG_IOMMU_DMA` is off, helpers compile to stubs returning `-EINVAL`/`-ENODEV` or doing nothing, so callers must be written to tolerate absence.
- Study notes: this file is interface-only; all operational detail is in `dma-iommu.c`.

## `sources/bpf-next/drivers/iommu/exynos-iommu.c`
- Purpose: Samsung Exynos SYSMMU driver with its own page-table format, versioned hardware abstraction, runtime-PM-aware controller attachment, and explicit page-table/TLB management.
- Important symbols/config: custom PTE/page-size macros, `struct exynos_iommu_owner`, `exynos_iommu_domain`, `sysmmu_drvdata`, `sysmmu_variant`; version-specific fault decoders; control helpers such as `__sysmmu_enable()`, `sysmmu_tlb_invalidate_entry()`, domain ops `exynos_iommu_map()/unmap()/iova_to_phys()`, and OF binding via `exynos_iommu_of_xlate()`.
- Dependencies: generic IOMMU core, DMA sync helpers for page-table memory, runtime PM, multiple clocks, and `iommu_dma_get_resv_regions()` from dma-iommu.
- Integration role: each master can own multiple SYSMMU controllers; attaching a domain pushes the same page-table base into all controllers on the owner list and invalidates their TLBs as mappings change.
- Risks: hardware-version quirks are central, especially SYSMMU v3.x FLPD-cache bugs and v5 36-bit entry encoding; globals `PG_ENT_SHIFT`, `LV1_PROT/LV2_PROT`, and `dma_dev` are initialized from probe order; the IRQ path panics on faults not recovered by `report_iommu_fault()`.
- Study notes: the unusual mechanism is `ZERO_LV2LINK` plus zero level-2 table sharing, then replacing it with real L2 tables while invalidating FLPD/TLB state to avoid speculative cached-fault behavior.
