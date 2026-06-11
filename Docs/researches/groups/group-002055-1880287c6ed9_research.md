## `sources/bpf-next/drivers/iommu/omap-iommu.c`
- Purpose: full OMAP IOMMU driver implementation covering HW enable/disable, TLB programming, software page-table management, runtime PM, fault handling, domain attach/map/unmap, DT probe, and IOMMU core registration.
- Important symbols: `omap_iommu_probe/remove`, `omap_iommu_attach/detach`, `omap_iommu_map/unmap`, `omap_iommu_iova_to_phys`, `omap_iopgtable_store_entry`, `iopgtable_clear_entry[_all]`, `load_iotlb_entry`, `flush_iotlb_page/all`, `omap_iommu_runtime_suspend/resume`, `omap_iommu_domain_activate/deactivate`.
- Configuration and behavior: supports 4K/64K/1M/16M page sizes via `OMAP_IOMMU_PGSIZES`; optional `PREFETCH_IOTLB` path preloads TLB entries; DT properties include `ti,#tlb-entries`, `ti,iommu-bus-err-back`, and DRA7 DSP-only `ti,syscon-mmuconfig`; runtime PM is the real hardware on/off boundary.
- Dependencies: relies on `omap-iommu.h` register helpers and data structures, `omap-iopgtable.h` descriptor/page-table macros, Linux IOMMU core, DMA mapping APIs, OF/platform plumbing, regmap/syscon, and optional platform callbacks from `iommu_platform_data`.
- Integration role: bridges generic `iommu_ops` to mirrored programming of one or more OMAP MMUs attached to a client device; allocates one L1 page table per attached IOMMU instance and keeps all attached MMUs programmed identically.
- Risks: `omap_iommu_attach()` maps the L1 table before `iommu_enable()` and does not unmap on the error path; `omap_iommu_iova_to_phys()` dereferences `omap_domain->iommus` without guarding empty/unattached state; several flows assume DMA and physical addresses are identical for page tables; locking and PM interplay is subtle because TLB flushes can happen around page-table locks.
- Study notes: the fault path first asks the generic fault handler (`report_iommu_fault`) and only logs raw PGD/PTE state if the fault was not handled; attach/detach order is intentionally reversed on teardown to respect potential multi-IOMMU hardware dependencies.

## `sources/bpf-next/drivers/iommu/omap-iommu.h`
- Purpose: OMAP driver-private header defining runtime structures, register layout, page-size encoding helpers, debugfs hooks, and raw MMIO accessors.
- Important symbols: `struct omap_iommu`, `struct omap_iommu_domain`, `struct omap_iommu_device`, `struct omap_iommu_arch_data`, `struct iotlb_entry`, `struct cr_regs`, `struct iotlb_lock`, `for_each_iotlb_cr`.
- Configuration constants: register offsets (`MMU_*`), IRQ bit masks, CAM/RAM field encodings, DSP syscfg offsets, and conversion macros `bytes_to_iopgsz`, `iopgsz_to_bytes`, `get_cam_va_mask`.
- Dependencies: includes Linux IOMMU core types and bit helpers; debugfs support is compiled out unless `CONFIG_OMAP_IOMMU_DEBUG` is enabled.
- Integration role: shared contract between `omap-iommu.c` and related debug/page-table code; `dev_iommu_priv_*` uses `omap_iommu_arch_data` to bind client devices to one or more OMAP IOMMU instances.
- Risks: raw accessors use `__raw_readl/__raw_writel`, so ordering guarantees depend on caller discipline; many helpers encode hardware semantics directly, so incorrect page-size or bit use propagates into bad translations quickly.
- Study notes: `iotlb_cr_valid()` returns `-EINVAL` on NULL rather than `false`, so callers treat it as truthy/falsy only when non-NULL is guaranteed.

## `sources/bpf-next/drivers/iommu/omap-iopgtable.h`
- Purpose: defines OMAP software page-table geometry and descriptor-format helpers for L1/L2 entries and IOVA translation.
- Important symbols: shifts/masks for `IOPGD`, `IOPTE`, `IOSECTION`, `IOSUPER`, `IOLARGE`; descriptor tags `IOPGD_TABLE/SECTION/SUPER`, `IOPTE_SMALL/LARGE`; indexing helpers `iopgd_index`, `iopte_index`, `iopgd_offset`, `iopte_offset`.
- Dependencies: minimal header, only bitops plus architecture memory helpers used via macros such as `phys_to_virt`.
- Integration role: consumed by `omap-iommu.c` to allocate, populate, clear, and walk OMAP two-level page tables.
- Risks: `iopgd_page_vaddr()` assumes page-table physical memory is directly CPU-addressable with `phys_to_virt`; this matches the `.c` file’s strong assumption that DMA and physical addresses are identical.
- Study notes: `omap_iommu_translate()` is a simple mask/splice helper reused by `iova_to_phys`; large/super mappings are represented by repeating the same descriptor across 16 adjacent entries.

## `sources/bpf-next/drivers/iommu/riscv/Kconfig`
- Purpose: build-time enablement for the RISC-V IOMMU subsystem and its PCI transport.
- Important symbols/configuration: `CONFIG_RISCV_IOMMU` depends on `GENERIC_MSI_IRQ` and `(RISCV || COMPILE_TEST) && 64BIT`; selects `IOMMU_API`, `GENERIC_PT`, `IOMMU_PT`, and `IOMMU_PT_RISCV64`. `CONFIG_RISCV_IOMMU_PCI` is `def_bool y` when `RISCV_IOMMU && PCI_MSI`.
- Dependencies: generic IOMMU page-table framework is mandatory, not optional.
- Integration role: ties the driver to the generic page-table backend used by `iommu.c`; PCI support is compiled automatically when MSI-capable PCI is present.
- Risks: base config defaults to `y` on RISC-V, so broken firmware or partial platform enablement could expose the driver broadly unless runtime probing is strict.
- Study notes: the PCI transport requires MSI specifically; wired interrupts are handled only by the platform driver path.

## `sources/bpf-next/drivers/iommu/riscv/Makefile`
- Purpose: object composition for the RISC-V IOMMU driver family.
- Important symbols/configuration: always builds `iommu.o` and `iommu-platform.o`; conditionally builds `iommu-pci.o` under `CONFIG_RISCV_IOMMU_PCI`.
- Dependencies: reflects the architecture split between common core, platform transport, and optional PCI transport.
- Integration role: confirms `iommu.c` is the shared implementation layer and transport files only supply discovery/IRQ setup.
- Risks: none in logic; main value is showing which source files participate in every build.

## `sources/bpf-next/drivers/iommu/riscv/iommu-bits.h`
- Purpose: authoritative register, bitfield, in-memory structure, queue format, and command-builder definitions for the RISC-V IOMMU spec.
- Important symbols: register offsets `RISCV_IOMMU_REG_*`, capability bits, DDTP/queue CSR fields, `struct riscv_iommu_dc`, `struct riscv_iommu_pc`, `struct riscv_iommu_command`, `struct riscv_iommu_fq_record`, `struct riscv_iommu_pq_record`, `struct riscv_iommu_msipte`, plus inline command constructors like `riscv_iommu_cmd_inval_vma()` and `riscv_iommu_cmd_iofence()`.
- Dependencies: Linux `bitfield.h`, `bits.h`, page macros, and 64-bit register access conventions.
- Integration role: shared ABI header for all RISC-V IOMMU code paths; `iommu.c`, `iommu-pci.c`, and `iommu-platform.c` all depend on these encodings matching hardware exactly.
- Risks: this file mixes architectural layout and software convenience helpers, so any field mismatch would corrupt queue traffic or device contexts silently; helper builders often mutate `cmd->dword0` incrementally, so caller must start from a known command initializer.
- Study notes: the header already exposes future-facing features not fully used in `iommu.c` yet, especially PASID/PDT/MSI virtualization and page-request queues.

## `sources/bpf-next/drivers/iommu/riscv/iommu-pci.c`
- Purpose: PCI transport driver for RISC-V IOMMU devices.
- Important symbols: `riscv_iommu_pci_probe/remove/shutdown`, PCI IDs for QEMU Red Hat and Rivos hardware, and `builtin_pci_driver`.
- Dependencies: PCI managed resource helpers (`pcim_*`), MSI allocation, common core interfaces in `iommu.h`, and register definitions from `iommu-bits.h`.
- Integration role: performs PCI-specific BAR validation/mapping, IRQ vector allocation, interrupt-mode sanity checks, then hands off to `riscv_iommu_init()`.
- Risks: probe hard-requires MSI-capable interrupt generation (`IGS_MSI` or `IGS_BOTH`) and will not fall back to wire-signaled mode; `iommu->fctl` is locally toggled to clear `FCTL_WSI`, so the core assumes the transport established the final interrupt policy correctly.
- Study notes: the driver stores virqs with `msi_get_virq(dev, vec)` rather than using PCI IRQ helpers later; shutdown only disables translation, while full queue/sysfs teardown happens in remove.

## `sources/bpf-next/drivers/iommu/riscv/iommu-platform.c`
- Purpose: platform/ACPI transport driver for non-PCI RISC-V IOMMU devices, including MSI-table programming support.
- Important symbols: `riscv_iommu_write_msi_msg`, `riscv_iommu_platform_probe/remove/shutdown`, OF match `"riscv,iommu"`, ACPI match `"RSCV0004"`.
- Dependencies: OF IRQ/MSI helpers, ACPI IMSIC lookup, platform MSI allocation APIs, and common core initialization in `riscv_iommu_init()`.
- Integration role: chooses between MSI and WSI based on hardware capability bits and available firmware interrupt domains, then populates `iommu->irqs[]` for the common core.
- Risks: MSI path masks unsupported MSI address bits and logs only once before truncating the address; fallback logic is asymmetric, since pure-MSI hardware errors out when MSI domain setup fails, while `IGS_BOTH` falls through to WSI.
- Study notes: `fctl.WSI` is treated as the mode selector bit and is actively flipped to match the chosen transport interrupt scheme.

## `sources/bpf-next/drivers/iommu/riscv/iommu.c`
- Purpose: main RISC-V IOMMU implementation: queue management, command/fault handling, device-directory allocation, IOMMU core domain ops, generic page-table integration, and device attach/invalidation sequencing.
- Important symbols: queue helpers `riscv_iommu_queue_alloc/enable/disable/send/wait`, DDTP management `riscv_iommu_iodir_alloc/set_mode`, bond/invalidation logic `riscv_iommu_bond_link/unlink`, `riscv_iommu_iotlb_inval`, domain alloc/attach functions, `riscv_iommu_probe_device`, `riscv_iommu_init/remove/disable`.
- Configuration and behavior: uses `GENERIC_PT` via `pt_iommu_riscv_64_*`; allocates PSCIDs from a global `ida`; currently enables command and fault queues only, not page-request queue; chooses highest supported first-stage page-table mode from SV39/SV48/SV57.
- Dependencies: strongly coupled to `iommu-bits.h` encodings and `iommu.h` device/queue structs; uses ACPI RIMT registration, Linux generic PT namespace, RCU, atomics, and DMA/MMIO barriers.
- Integration role: common engine behind both PCI and platform transports; transport files populate registers/IRQs, then this file brings up DDTP, queues, sysfs, iommu core registration, and per-device context programming.
- Risks: queue submission uses local IRQ disabling plus atomic shadow indices but no lock, so correctness depends on the carefully ordered producer/tail protocol; `riscv_iommu_queue_alloc()` may map fixed queue memory with `devm_ioremap` or allocate normal pages, so queue access semantics vary; device-context invalidation flow is intentionally best-effort and several comments note missing future work for SVA/PASID/second-stage support.
- Study notes: the most important design idea is the `bond` list, which groups attached devices by IOMMU so invalidations are sent once per IOMMU per PSCID rather than once per device; range invalidation is currently approximated by page-wise commands for small ranges and whole-PSCID invalidation for larger ones.

## `sources/bpf-next/drivers/iommu/riscv/iommu.h`
- Purpose: shared internal header for the RISC-V IOMMU driver core and transports.
- Important symbols: `struct riscv_iommu_queue`, `struct riscv_iommu_device`, prototypes for `riscv_iommu_init/remove/disable`, and relaxed MMIO accessor/polling macros.
- Dependencies: Linux IOMMU/types/iopoll plus `iommu-bits.h`.
- Integration role: defines the in-memory state that transport drivers populate before passing control to `iommu.c`; queue fields mirror the producer/consumer model implemented there.
- Risks: `struct riscv_iommu_queue` contains both `irq` and `qid`, but the core mostly uses `iommu->irqs[]` plus `qid`; relaxed accessors mean ordering must come from explicit barriers in the `.c` file.
- Study notes: only command and fault queues are embedded in `struct riscv_iommu_device`; page-request queue support is visible in the spec header but not yet modeled here.

## `sources/bpf-next/drivers/iommu/rockchip-iommu.c`
- Purpose: Rockchip IOMMU driver implementing a two-level 4K-page page table, multi-MMU fanout, fault handling, runtime PM, and IOMMU core integration.
- Important symbols: `struct rk_iommu_domain`, `struct rk_iommu`, hardware ops table `struct rk_iommu_ops`, page-table helpers (`rk_dte_*`, `rk_pte_*`), control paths `rk_iommu_enable/disable`, domain ops `rk_iommu_map/unmap/iova_to_phys/attach_device`, and IRQ handler `rk_iommu_irq`.
- Configuration and behavior: supports mapping sizes up to one full page table (`RK_IOMMU_PGSIZE_BITMAP` = 4K..4M); supports two hardware descriptor formats via `iommu_data_ops_v1` and `_v2`, including 32-bit vs 40-bit DMA masks and different address packing.
- Dependencies: Linux DMA APIs, runtime PM, clocks, OF match data, `iommu-pages.h`; driver-private `rk_ops` determines descriptor encoding and allocation flags globally.
- Integration role: each domain owns a shared directory table and list of attached hardware instances; each IOMMU instance can expose multiple register bases and IRQs and mirrors TLB shootdowns across all active MMUs in the domain.
- Risks: `rk_ops` is a global singleton chosen from the first probed compatible and later validated with `WARN_ON(rk_ops != ops)`, so mixed hardware generations in one system are effectively rejected; `rk_iommu_map()` appears to compute `pte_dma` from the raw DTE value variable `dte_index` instead of the page-table physical address, which is worth close review; many address walks use `phys_to_virt`, assuming direct CPU access to DMA memory.
- Study notes: the driver keeps an explicit identity domain and physically disables paging when detached; TLB invalidation is selective on map/unmap and limited to powered-on MMUs only.

## `sources/bpf-next/drivers/iommu/s390-iommu.c`
- Purpose: s390 PCI IOMMU backend using zPCI multi-level translation tables, IOAT registration, reserved aperture management, and per-device refresh commands.
- Important symbols: `struct s390_domain`, table alloc/walk/update helpers (`dma_walk_*`, `dma_update_cpu_trans`), attach flows `s390_iommu_attach_device` and `blocking_domain_attach_device`, flush paths `s390_iommu_flush_iotlb_all`, `s390_iommu_iotlb_sync`, `s390_iommu_iotlb_sync_map`, and init helpers `zpci_init_iommu`, `s390_iommu_init`.
- Configuration and behavior: only 4K mappings are supported; domain origin type is chosen among `RTX`, `RSX`, `RFX` based on aperture size and device capabilities; supports blocked domain always, and identity domain only for RTR-capable devices (`s390_iommu_rtr_ops`).
- Dependencies: deep coupling to `asm/pci_dma.h` zPCI primitives (`zpci_register_ioat`, `zpci_refresh_trans`, etc.), DMA-IOMMU helpers, RCU lists, and PCI-only devices.
- Integration role: unlike the other drivers, a device-local hardware object (`zpci_dev`) already exists and this file mainly manages translation tables plus registration of their physical root in the platform/hypervisor.
- Risks: table creation uses lockless `cmpxchg` races heavily and requires exact understanding of entry validity/type bits; failure modes around IOAT registration intentionally suppress some hardware/device removal errors and leave recovery to later device reset or teardown; aperture handling mutates `zdev->end_dma` during domain allocation.
- Study notes: the blocked-domain-first attach pattern is central: every domain switch first blocks DMA, then attempts IOAT registration, so failure leaves the device safely blocked rather than partially translated.

## `sources/bpf-next/drivers/iommu/sprd-iommu.c`
- Purpose: simple Unisoc/Spreadtrum IOMMU driver with a flat 4K page table covering a fixed 256MB aperture, plus basic register programming for EX/VAU hardware variants.
- Important symbols: `struct sprd_iommu_device`, `struct sprd_iommu_domain`, hardware setup helpers `sprd_iommu_first_vpn/vpn_range/first_ppn/default_ppn/hw_en`, domain ops `sprd_iommu_attach_device/map/unmap/iova_to_phys`, and sync hooks `sprd_iommu_sync_map/sync`.
- Configuration and behavior: single supported page size (`SZ_4K`); two IP versions distinguished by version register; page table size is derived from the fixed domain geometry; a coherent “protect page” is programmed as the default PPN for faulting accesses.
- Dependencies: DMA coherent allocation, optional gate clock, OF translation, and Linux IOMMU core.
- Integration role: each device stores its `sprd_iommu_device` in `dev_iommu_priv`; attach allocates one flat page table per domain, programs base/range/default registers, and enables hardware.
- Risks: no explicit TLB invalidation granularity beyond writing all-ones to the update register; no fault IRQ handling is present in this file, so translation failures appear to rely on hardware redirecting to the protect page; `sprd_iommu_remove()` does not disable the optional clock before unregistering/freeing resources.
- Study notes: the implementation is notably simpler than the others because page tables are direct arrays of PPNs indexed by VPN within a fixed-size aperture.

## `sources/bpf-next/drivers/iommu/sun50i-iommu.c`
- Purpose: Allwinner sun50i IOMMU driver with a shared two-level page table, authority-index-based per-page permissions, cache/TLB invalidation, clock/reset sequencing, and interrupt-driven fault reporting.
- Important symbols: `struct sun50i_iommu`, `struct sun50i_iommu_domain`, descriptor helpers (`sun50i_dte_*`, `sun50i_pte_*`), invalidation routines `sun50i_iommu_zap_*`, domain ops `sun50i_iommu_map/unmap/iova_to_phys/attach_device`, hardware power paths `sun50i_iommu_enable/disable`, and IRQ handler `sun50i_iommu_irq`.
- Configuration and behavior: only 4K pages; L1 has 4096 DTEs and L2 tables have 256 PTEs; permissions are encoded through hardware “ACI” domains (`NONE`, `RD`, `WR`, `RD_WR`) rather than plain R/W bits in the PTE.
- Dependencies: DMA mapping APIs, reset/clock frameworks, OF translation with one IOMMU ID argument, and `iommu-pages.h`.
- Integration role: one hardware IOMMU instance can attach to exactly one active domain at a time, but domain refcounting allows multiple attached devices to share that domain state; attach maps the L1 table for DMA and powers the block up.
- Risks: `sun50i_iommu_attach_device()` increments the domain refcount before checking whether the device is already attached, so repeated attach-to-same-domain calls would overcount; detach clears all DTEs and frees all L2 tables, so the domain effectively owns hardware-specific page-table backing rather than purely abstract mappings; map path rejects >32-bit physical addresses unconditionally.
- Study notes: fault handling differentiates invalid-L1/L2 page-table faults from permission faults and reconstructs access direction from the ACI when possible; range invalidation is done by zapping boundary addresses and page-table-walk cache anchors rather than every page in the interval.
