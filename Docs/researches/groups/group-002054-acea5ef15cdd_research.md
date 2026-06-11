## `sources/bpf-next/drivers/iommu/iova.c`
- Purpose: generic IOVA allocator for IOMMU domains. It tracks allocated/reserved PFN ranges in an rbtree and adds a fast per-CPU magazine cache for small power-of-two allocations.
- Important symbols: `init_iova_domain()` seeds the rbtree with the `IOVA_ANCHOR`; `alloc_iova()/free_iova()/find_iova()` are the core range APIs; `alloc_iova_fast()/free_iova_fast()` layer the range cache on top; `reserve_iova()` inserts protected ranges; `iova_cache_get()/put()` manage global slab/cpuhp state.
- Allocation algorithm: `__alloc_and_insert_iova_range()` walks the rbtree top-down from a cached node, fitting `[pfn_lo, pfn_hi]` below `limit_pfn`; `cached_node`, `cached32_node`, and `max32_alloc_size` are heuristics to reduce search cost and short-circuit impossible 32-bit allocations.
- Cache design: `struct iova_rcache` holds per-order caches up to `IOVA_RANGE_CACHE_MAX_SIZE`; each per-CPU cache has `loaded` and `prev` magazines, plus a global depot drained by delayed work. Cache entries store starting PFNs only; the actual `struct iova` still exists in the rbtree until magazine draining removes it.
- Dependencies/integration: depends on `struct iova_domain`/helpers from `<linux/iova.h>`, Linux rbtree APIs, percpu allocation, CPU hotplug, delayed work, and slab caches. It is shared infrastructure used by architecture/device-specific IOMMU drivers.
- Risks: cache logic assumes freed ranges returned to cache are power-of-two sized, hence `alloc_iova_fast()` rounds cacheable small sizes up. There is subtle lock layering across rbtree lock, per-CPU cache locks, and depot locks. `reserve_iova()` only merges forward overlap in the observed walk and is sensitive to tree ordering assumptions.
- Study notes: pay attention to the invariant that cached PFNs remain represented in the rbtree until magazine reclamation. `free_iova_fast()` does not immediately erase from the tree on cache insert success; reclamation happens later via `iova_magazine_free_pfns()`.

## `sources/bpf-next/drivers/iommu/ipmmu-vmsa.c`
- Purpose: Renesas IPMMU VMSA driver implementing Linux IOMMU domain/device ops, context allocation, micro-TLB programming, fault handling, and platform registration for multiple SoC variants.
- Important symbols: `struct ipmmu_features` captures per-SoC register layout and quirks; `struct ipmmu_vmsa_device` tracks root/leaf MMUs, context bitmap, uTLB assignments, and optional ARM DMA mapping; `struct ipmmu_vmsa_domain` wraps `iommu_domain` plus `io_pgtable` state.
- MMU programming: `ipmmu_domain_init_context()` allocates an `ARM_32_LPAE_S1` page-table backend with `IO_PGTABLE_QUIRK_ARM_NS`; `ipmmu_domain_setup_context()` programs TTBR0/TTBCR/MAIR/IMBUSCR/IMCTR and enables translation; TLB invalidation is coarse-grained via `ipmmu_tlb_flush_all()`.
- Device attachment: `ipmmu_attach_device()` lazily initializes one context per domain, rejects cross-IPMMU sharing, and enables all firmware-described uTLBs in `fwspec->ids`. Identity attach disables uTLBs but does not tear down contexts.
- Platform/configuration: `ipmmu_of_ids[]` selects feature blocks for default, R-Car Gen3, and Gen4 layouts. Root/leaf detection uses `has_cache_leaf_nodes` and `renesas,ipmmu-main`. Non-secure aliasing is enabled on older parts through `IM_NS_ALIAS_OFFSET`.
- Dependencies/integration: uses generic IOMMU core, `io-pgtable`, OF-based device discovery, CPU/IRQ APIs, and optional legacy ARM DMA-IOMMU glue when `CONFIG_ARM && !CONFIG_IOMMU_DMA`. The root MMU services interrupts for active contexts.
- Risks: many explicit `TODO`s remain around uTLB reference counting, ASID choice, device-specific fault attribution, disabling unused contexts, and coherent walks. `ipmmu_iova_to_phys()` is unlocked. `release_device()` drops the shared ARM mapping without visible refcounting, so lifecycle correctness depends on caller discipline.
- Study notes: root-vs-leaf behavior is central. Only non-root MMU instances are registered with the IOMMU core on Gen3-style topologies, while the root still owns contexts and interrupts.

## `sources/bpf-next/drivers/iommu/irq_remapping.c`
- Purpose: x86 IRQ remapping orchestration layer that parses boot parameters, selects a backend (`intel`, `amd`, `hyperv`), enables/disables remapping, and exposes capability queries.
- Important symbols: global policy state in `irq_remapping_enabled`, `irq_remap_broken`, `disable_sourceid_checking`, `disable_irq_post`, `enable_posted_msi`; backend dispatch via static `remap_ops`.
- Configuration path: early params `nointremap` and `intremap=` parse options like `on`, `off`, `nosid`, `no_x2apic_optout`, `nopost`, and `posted_msi`. These directly mutate boot-time policy before backend setup.
- Enable flow: `irq_remapping_prepare()` picks the first backend whose `prepare()` succeeds; `irq_remapping_enable()` calls backend `enable()` and then patches `x86_apic_ops.restore` to use `irq_remapping_restore_boot_irq_mode()` during crash/restore handling.
- Fault integration: `irq_remap_enable_fault_handling()` registers a dynamic CPU hotplug state and invokes backend `enable_faulting()` per CPU when remapping is active.
- Dependencies/integration: relies on x86 APIC/HPET/processor headers and backend ops declared in `irq_remapping.h`; used during x86 interrupt subsystem bring-up.
- Risks: backend selection is first-success wins, so probe ordering matters. Capability queries are disabled entirely when `disable_irq_post` is set, even if backend supports more than posted interrupts. Global mutable state makes sequencing important during early boot.
- Study notes: this file is policy glue, not hardware programming. Hardware specifics live behind `struct irq_remap_ops`.

## `sources/bpf-next/drivers/iommu/irq_remapping.h`
- Purpose: private shared header for interrupt-remapping backends inside the IOMMU subsystem.
- Important symbols: `struct irq_remap_ops` defines the backend ABI: `prepare`, `enable`, `disable`, `reenable`, and `enable_faulting`, plus a capability bitmask.
- Configuration behavior: under `CONFIG_IRQ_REMAP`, it exposes shared globals and backend instances `intel_irq_remap_ops`, `amd_iommu_irq_ops`, and `hyperv_irq_remap_ops`. Without the config, it collapses some globals to constants to compile out the feature cheaply.
- Integration role: consumed by `irq_remapping.c` and backend implementations, but intentionally hidden from non-IOMMU code.
- Risks: the `capability` field is an `int` bitmask indexed by `enum irq_remap_cap`; width assumptions matter if that enum grows. Stubbed `#define` fallbacks only cover a subset of symbols, so callers must be config-aware.
- Study notes: this is the narrow contract surface for backend drivers; changes here ripple into all architecture-specific remappers.

## `sources/bpf-next/drivers/iommu/msm_iommu.c`
- Purpose: Qualcomm MSM IOMMU driver for older ARMv7-style hardware, including context-bank programming, MID-to-context routing, fault reporting, and `io-pgtable` integration.
- Important symbols: `struct msm_priv` is the per-domain wrapper with `io_pgtable` ops and attached-IOMMU list; global `qcom_iommu_devices` indexes hardware instances; `msm_iommu_ops` exposes the Linux IOMMU interface.
- Hardware programming: `msm_iommu_reset()` and `__reset_context()` zero global/context registers; `config_mids()` associates bus MIDs with a context bank and ASID; `__program_context()` enables TEX remap, HTW, PRRR/NMRR, fault interrupts, and the MMU.
- Mapping path: `msm_iommu_domain_config()` allocates `ARM_V7S` page-table ops; `msm_iommu_map()/unmap()` serialize page-table updates with `pgtlock`; TLB maintenance iterates every attached hardware instance/context in `__flush_iotlb*()`.
- Device attachment: `qcom_iommu_of_xlate()` resolves an IOMMU instance and records stream IDs into `struct msm_iommu_ctx_dev`; `msm_iommu_attach_dev()` allocates context banks per master, configures MIDs, and programs hardware.
- Fault/debug path: `msm_iommu_fault_handler()` walks all context banks, dumps selected registers via `print_ctx_regs()`, and clears fault bits. It logs but does not surface faults through `report_iommu_fault()`.
- Dependencies/integration: depends heavily on register macros from `msm_iommu_hw-8xxx.h`, device-tree matching, clock control, and `io-pgtable` ARM_V7S helpers. It registers as a builtin platform driver.
- Risks: `msm_iommu_attach_dev()` calls `msm_iommu_domain_config()` on every attach without guarding existing `iop`, which can leak/reinitialize domain state. Fault handling is diagnostic-only. `insert_iommu_master()` warns on repeated stream IDs but prints the loop index instead of the repeated SID value.
- Study notes: unlike newer drivers, this one manually manages multi-instance attachment through global lists rather than per-device firmware specs alone.

## `sources/bpf-next/drivers/iommu/msm_iommu.h`
- Purpose: local hardware/software interface definitions for the MSM driver.
- Important symbols: `struct msm_iommu_dev` models one hardware instance with clocks, IRQ, context bitmap, and context/master lists; `struct msm_iommu_ctx_dev` models one client context bank and its MIDs.
- Configuration constants: cache/shareability attribute macros, `MAX_NUM_MIDS`, and `IOMMU_MAX_CBS` constrain driver-visible hardware limits.
- Integration role: included by `msm_iommu.c`; exposes the fault handler prototype and data structures used across the driver.
- Risks: comments describe `mids` as “terminated by -1”, but the visible implementation tracks `num_mids` instead; consumers should trust the code, not that comment. Limits are compile-time fixed and silently shape DT acceptance.
- Study notes: the header is small but defines the ownership model: one hardware node can host multiple context-bank descriptors associated with client devices.

## `sources/bpf-next/drivers/iommu/msm_iommu_hw-8xxx.h`
- Purpose: massive register/mask/shift macro layer for MSM IOMMU hardware, covering global registers, context-bank registers, TLB fields, translation descriptors, and convenience getters/setters.
- Important symbols: low-level accessors `GET_*`/`SET_*`, field helpers `GET_FIELD`/`SET_FIELD`, page-table constants (`NUM_FL_PTE`, `FL_*`, `SL_*`), and the full register map (`CR`, `TTBR0`, `FSR`, `TLBIVA`, etc.).
- Integration role: all hardware accesses in `msm_iommu.c` go through these macros, effectively making this header the hardware ABI specification for the driver.
- Dependencies: assumes MMIO `readl/writel` semantics and ARMv7-style context-bank layout with `CTX_SHIFT`. No standalone logic beyond macro expansion.
- Risks: macros evaluate arguments multiple times and perform read-modify-write sequences without local locking; callers must provide serialization. The file is easy to misuse because names differ subtly (`TLBLCKR` vs `TLBLKCR`, `PAR_NOFAULT_*` vs `FAULT_*`).
- Study notes: when tracing driver behavior, map high-level calls like `SET_CTX_TLBIALL()` or `SET_CONTEXTIDR_ASID()` back here to understand exact register offsets and bit encodings.

## `sources/bpf-next/drivers/iommu/mtk_iommu.c`
- Purpose: main MediaTek M4U/IOMMU driver for multiple MM/infra/APU generations, supporting shared or per-bank page tables, per-region IOVA partitioning, runtime PM, and detailed SoC-specific configuration.
- Important symbols: `struct mtk_iommu_plat_data` is the core configuration matrix carrying flags, bank topology, IOVA-region layout, port-to-region masks, and larb remaps; `struct mtk_iommu_data` is per-device state; `struct mtk_iommu_domain` wraps `io_pgtable`.
- Domain model: `mtk_iommu_domain_finalise()` allocates or shares an `ARM_V7S` page table with MTK-specific quirks (`ARM_NS`, `NO_PERMS`, `ARM_MTK_EXT`, optional TTBR extension). Domains can be split by bank or by IOVA region depending on platform data.
- TLB/fault handling: `mtk_iommu_tlb_flush_all()` invalidates globally through bank0; `mtk_iommu_tlb_flush_range_sync()` iterates every shared hardware instance and falls back to full flush on timeout; `mtk_iommu_isr()` decodes fault source, reconstructs 34-bit IOVA/PA where needed, reports faults, clears the interrupt, and flushes.
- Device integration: `mtk_iommu_probe_device()` validates larb topology and adds device-links to SMI larbs; `mtk_iommu_config()` enables/disables ports either by mutating larb MMU masks, updating infra syscon bits, or issuing SMC calls to ATF; `get_resv_regions()` reserves sibling IOVA subregions inside a multi-region domain.
- Platform/configuration: the large `mtk_iommu_plat_data` table encodes behavioral differences such as 4GB mode, bank counts, infra vs MM vs APU type, sub-communication ID width, shared page tables, and special region routing for specific larb/port combinations.
- Dependencies/integration: uses component binding to SMI larbs, runtime PM, syscon/regmap, ARM SMCCC, `io-pgtable`, DT port encodings from `mtk-memory-port.h`, and the generic IOMMU core.
- Risks: correctness is highly data-table-driven; wrong `larbid_remap`, region mask, or bank mask silently misroutes faults or IOVA allocation. `mtk_iommu_attach_device()` only binds `dom->bank` once, so a domain is effectively tied to the first bank seen. IRQs are requested lazily per bank during first attach rather than at probe.
- Study notes: understand three axes separately: hardware type (`MM/INFRA/APU`), page-table sharing (`SHARE_PGTABLE`), and address-space partitioning (regions vs banks). Most complexity comes from their combinations.

## `sources/bpf-next/drivers/iommu/mtk_iommu_v1.c`
- Purpose: older MediaTek “m4u v1” driver for MT2701-class hardware with a single 4GB IOVA space, a manually managed 4MB page table, and simpler fault/TLB handling.
- Important symbols: `struct mtk_iommu_v1_domain` owns a coherent page-table buffer (`pgt_va/pgt_pa`) instead of using generic `io-pgtable`; `mtk_iommu_v1_create_mapping()` sets up a legacy ARM DMA-IOMMU mapping shared by clients.
- Mapping model: only 4KB pages are supported (`MT2701_IOMMU_PAGE_SIZE`); `map()` writes raw PTE words with `F_DESC_VALID | F_DESC_NONSEC`; `unmap()` zeroes PTEs directly; `iova_to_phys()` reads the software page table without hardware walk.
- TLB/fault path: `mtk_iommu_v1_tlb_flush_range()` issues range invalidation and polls `REG_MMU_CPE_DONE`; ISR decodes larb/port from the interrupt ID, reports faults as reads only, clears the interrupt, and flushes all.
- Device integration: `probe_device()` parses every `iommus` phandle itself, creates the shared ARM mapping, and links consumers to one larb supplier. `attach_device()` only enables ports if the domain matches the internally created ARM mapping domain.
- Dependencies/integration: depends on ARM DMA-IOMMU glue for normal client use, component binding to larbs, and direct register programming. It does not use `io-pgtable`.
- Risks: one global domain per hardware instance means all attached clients share one address space. `map()` partially succeeds until it finds an occupied PTE and then returns `-EEXIST` with `*mapped` set, so callers must handle short maps carefully. On non-ARM builds, the fallback `dma_iommu_mapping` stub is minimal.
- Study notes: this is an older, more ad hoc implementation than `mtk_iommu.c`; comparing the two shows the migration from custom page tables to generic `io-pgtable` and richer topology handling.

## `sources/bpf-next/drivers/iommu/of_iommu.c`
- Purpose: device-tree helper layer that discovers IOMMU relationships from `iommus`, `iommu-map`, and reserved-memory properties, then initializes `iommu_fwspec` and probes the IOMMU core.
- Important symbols: `of_iommu_xlate()` initializes a fwspec and invokes backend `ops->of_xlate`; `of_iommu_configure()` is the exported main entry point; `of_iommu_get_resv_regions()` builds IOVA reservations from `memory-region` plus `iommu-addresses`.
- Configuration flow: non-PCI devices either walk `iommus` or map a passed ID through `iommu-map`; PCI devices iterate DMA aliases via `pci_for_each_dma_alias()`, request ACS, and optionally set `IOMMU_FWSPEC_PCI_RC_ATS` if `ats-supported` is present.
- Reservation logic: `iommu_resv_region_get_type()` classifies a region as `DIRECT` only for exact physical-to-IOVA matches; otherwise it downgrades to `RESERVED`. `of_iommu_get_resv_regions()` tolerates reserved-memory nodes lacking `reg`, treating them as pure IOVA exclusions.
- Dependencies/integration: ties OF, PCI OF helpers, and the generic IOMMU core together; uses the global `iommu_probe_device_lock` to stabilize `dev->iommu`/fwspec mutation.
- Risks: `of_iommu_xlate()` assumes `iommu_ops_from_fwnode()` returns a valid ops pointer before dereferencing `ops->of_xlate`. Error unwinding in `of_iommu_configure()` distinguishes between pre-existing `dev->iommu` and newly created state, so misuse outside normal bus setup is fragile.
- Study notes: this file is framework glue. Backend-specific behavior is entirely delegated to each driver's `of_xlate()` callback.

## `sources/bpf-next/drivers/iommu/omap-iommu-debug.c`
- Purpose: debugfs support for OMAP IOMMUs, exposing live register dumps, TLB contents, and software page-table contents for diagnosis.
- Important symbols: `omap_iommu_debugfs_add()/remove()` manage per-IOMMU debugfs directories; `debug_read_regs()` and `omap_iommu_dump_ctx()` dump selected MMU registers; `tlb_show()` and `pagetable_show()` use seq_file helpers.
- Debug views: `regs` reads a fixed list of MMU registers through `iommu_read_reg`; `tlb` snapshots valid `cr_regs` entries after saving/restoring the hardware TLB lock; `pagetable` walks first- and second-level OMAP I/O page tables under `page_table_lock`.
- Dependencies/integration: relies on runtime PM around register/TLB access, debugfs, seq_file, and OMAP-specific helpers/macros from `omap-iopgtable.h` and `omap-iommu.h`.
- Risks: access is denied with `-EPERM` when the IOMMU is detached (`!obj->domain`), so debugfs visibility does not imply operational availability. Register dumping allocates a buffer sized by user `count`; output truncates silently if too small.
- Study notes: this file is purely observability. It is useful for understanding the OMAP driver's runtime state, especially TLB CAM/RAM pairs and page-table layout, but it does not participate in mapping or fault handling logic.
