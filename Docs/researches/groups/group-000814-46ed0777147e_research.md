## `sources/bpf-next/arch/powerpc/include/asm/mpic.h`
- Purpose: primary PowerPC MPIC interrupt-controller ABI/header. It defines register layouts for standard MPIC and TSI108 variants, controller flags, saved-state structs, and the exported lifecycle/IRQ APIs used by platform interrupt code.
- Important symbols/config: `MPIC_GREG_*`, `MPIC_CPU_*`, `MPIC_IRQ_*` encode register offsets/bitfields; `struct mpic` is the central instance state with DT node, `irq_domain`, `irq_chip`s, register banks, MSI bitmap, PM save state, and feature flags like `MPIC_FSL`, `MPIC_ENABLE_COREINT`, `MPIC_SECONDARY`, `MPIC_REGSET_*`.
- Dependencies/integration: depends on OF/device tree, IRQ core, DCR access, MSI bitmap, SMP/PM/PCI Kconfig branches. This header is the contract between platform setup, IRQ chip implementation, CPU bringup, IPI delivery, and MSI/error-interrupt support.
- Risks/study notes: many fields are conditional on Kconfig, so object layout changes across builds; endianness/DCR/weird-regset handling is central; comments document hardware quirks (FSL/U3/TSI108) that likely drive subtle init/runtime branches in the implementation.

## `sources/bpf-next/arch/powerpc/include/asm/mpic_msgr.h`
- Purpose: interface for MPIC message registers, a mailbox-like interrupt mechanism.
- Important symbols/config: `struct mpic_msgr` tracks mapped register addresses, IRQ, lock, and allocation state; exported acquire/release/enable/disable APIs plus inline MMIO helpers `mpic_msgr_write/read/clear/set_destination/get_irq`.
- Dependencies/integration: uses SMP hard-CPU-ID mapping (`get_hard_smp_processor_id`), big-endian MMIO helpers, raw spinlocks. This slots into MPIC-backed inter-CPU or device-to-CPU signaling paths.
- Risks/study notes: destination programming writes `1 << hard_cpu_id`, so CPU-number vs hardware-ID mismatches matter; caller must honor ownership protocol from `mpic_msgr_get/put` to avoid register sharing races.

## `sources/bpf-next/arch/powerpc/include/asm/mpic_timer.h`
- Purpose: small API surface for MPIC global timer allocation/control.
- Important symbols/config: `struct mpic_timer` stores device cookie, cascade handle, timer number, and IRQ; under `CONFIG_MPIC_TIMER` real APIs exist, otherwise stubbed no-op/NULL fallbacks preserve callsites.
- Dependencies/integration: depends on generic IRQ handler type and time64. The timer facility integrates with interrupt delivery and possibly cascaded timer hardware behind the MPIC.
- Risks/study notes: stubbed APIs can hide missing support at compile time; callers need NULL-safe handling when the feature is disabled.

## `sources/bpf-next/arch/powerpc/include/asm/msi_bitmap.h`
- Purpose: abstract allocator for MSI hardware IRQ numbers backed by a bitmap.
- Important symbols/config: `struct msi_bitmap` carries OF node, bitmap memory, lock, IRQ capacity, and ownership of bitmap storage (`bitmap_from_slab`); APIs cover alloc/free/reserve and DT-based reservation.
- Dependencies/integration: tied to OF/device-tree and PowerPC IRQ numbering. It is embedded in `struct mpic` and likely other MSI-capable controllers to track hwirq space.
- Risks/study notes: reservation from DT means firmware-described preallocations matter; concurrency is explicit via `spinlock_t`.

## `sources/bpf-next/arch/powerpc/include/asm/nmi.h`
- Purpose: minimal NMI/watchdog interface header.
- Important symbols/config: watchdog interfaces are only exposed when `CONFIG_PPC_WATCHDOG`; otherwise timeout setter becomes a stub. `hv_nmi_check_nonrecoverable()` is always declared.
- Dependencies/integration: hooks into exception/NMI paths through `struct pt_regs`.
- Risks/study notes: behavior is highly Kconfig-dependent; the always-present hypervisor NMI check suggests shared exception code must call into arch/hypervisor recovery logic even without watchdog support.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/hugetlb-8xx.h`
- Purpose: 8xx-specific hugepage helpers for non-hash 32-bit MMU.
- Important symbols/config: `PAGE_SHIFT_8M`, arch hooks like `set_huge_pte_at`, `huge_ptep_get`, `huge_pte_clear`, `huge_ptep_set_wrprotect`, and `arch_make_huge_pte()` for 4K-page configs.
- Dependencies/integration: depends on 8xx-specific PTE helpers such as `ptep_is_8m_pmdp`, `pte_offset_kernel`, and generic TLB flush / MMU page-size conversion.
- Risks/study notes: huge PTE access can remap a `pte_t *` into a PMD-backed 8M mapping; that aliasing is easy to misunderstand when reading callers.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/kup-8xx.h`
- Purpose: KUAP/KUEP-style access protection control for 8xx via `MD_AP`.
- Important symbols/config: save/lock/restore helpers around `regs->kuap`, `uaccess_begin_8xx/end_8xx`, `allow_user_access`, `prevent_user_access[_return]`, and debug assertion helper under `CONFIG_PPC_KUAP_DEBUG`.
- Dependencies/integration: relies on SPR accessors, MMU feature patching macros, and exception `pt_regs` state. It integrates with entry/exit code and uaccess hardening.
- Risks/study notes: restore helper ignores its `kuap` argument and writes `regs->kuap`, so the saved-register contract matters; fault classification is bit-pattern-based and 8xx-specific.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/mmu-44x.h`
- Purpose: constants and context types for 44x/47x software-loaded TLB MMU.
- Important symbols/config: large sets of TLB field masks (`PPC44x_TLB_*`, `PPC47x_TLB*`), `mm_context_t`, early-debug TLB reservations, page-size selection macros, and patch-site externs.
- Dependencies/integration: tied to Kconfig page-size options and low-level TLB miss code via patch symbols; included through `asm/nohash/mmu.h`.
- Risks/study notes: this header is half architectural ABI and half build-time layout control; page-size branches define `mmu_virtual_psize`, so many later headers inherit behavior from these compile-time selections.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/mmu-8xx.h`
- Purpose: 8xx MMU/TLB register definitions plus page-size/context helpers for software tablewalk hardware.
- Important symbols/config: SPR numbers/bitfields for ITLB/DTLB assist registers, `MD_APG_*` access-group encoding, `mm_context_t` with `pte_frag`, `mmu_psize_def`, `shift_to_mmu_psize`, vmap size-selection helpers, and TLB patch-site externs.
- Dependencies/integration: consumed by 8xx page-table code, KUAP logic, hugepage helpers, and TLB miss handlers. It defines the page-size vocabulary used elsewhere.
- Risks/study notes: comments are important here; Linux overloads hardware bits for accessed/write-protect semantics, so the software/hardware contract is non-obvious and easy to break.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pgalloc.h`
- Purpose: 32-bit non-hash PMD population helpers.
- Important symbols/config: no real PMD allocation/free, just `pmd_populate_kernel()` and `pmd_populate()` that encode either virtual or physical PTE-page addresses depending on `CONFIG_BOOKE`.
- Dependencies/integration: this is the lowest-level bridge between generic page-table allocation and arch-specific PMD encoding.
- Risks/study notes: BookE stores kernel virtual addresses in PMDs while others store physical addresses; many page-walk helpers depend on that distinction.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pgtable.h`
- Purpose: top-level 32-bit non-hash page-table geometry and generic PMD/swap encoding helpers.
- Important symbols/config: table-size/shift macros, vmalloc/ioremap layout, inclusion of platform PTE format headers, `pmd_*` helpers, and swap-entry encoding (`__swp_*`, `_PAGE_SWP_EXCLUSIVE`).
- Dependencies/integration: pulls in `pte-44x.h`, `pte-e500.h`, or `pte-8xx.h` based on platform; used by the shared non-hash page-table layer.
- Risks/study notes: virtual-space layout is architecture-owned here, not generic; swap encoding differs from 64-bit, so cross-arch assumptions are unsafe.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pte-44x.h`
- Purpose: 44x-specific PTE bit layout matching 36-bit-address-capable TLB hardware.
- Important symbols/config: `_PAGE_*` software/hardware bit mapping, `_PMD_*` encodings, `_PTE_NONE_MASK`, and `_PAGE_BASE[_NC]` defaults with SMP coherence handling.
- Dependencies/integration: included by non-hash 32-bit pgtable code; `pgtable-masks.h` derives generic Linux protection macros from these definitions.
- Risks/study notes: comments explain why the bit packing is irregular; upper ERPN bits persist across “none” checks, hence `_PTE_NONE_MASK` is essential.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/32/pte-8xx.h`
- Purpose: 8xx-specific PTE/PMD encoding and update logic, including replicated cells for larger mappings.
- Important symbols/config: `_PAGE_*`/`_PMD_*` definitions, read/write helpers, `pte_mkhuge`, specialized `pte_update`, `__pte_leaf_size`, and helpers for 8M/512K/16K multi-cell mappings.
- Dependencies/integration: deeply coupled to `mmu-8xx.h`, hugepage code, and TLB flush paths. It overrides several generic non-hash helpers with 8xx-specific semantics.
- Risks/study notes: this is one of the trickiest headers in the set; a single logical PTE may span many physical table cells, and updates may need to touch two PMD-sized halves for 8M mappings.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgalloc.h`
- Purpose: 64-bit non-hash page-table allocator/populator for 4-level tables.
- Important symbols/config: `struct vmemmap_backing`, `vmemmap_list`, and alloc/free/populate helpers for `p4d`, `pud`, `pmd` using page-table slab caches.
- Dependencies/integration: used by `asm/nohash/pgalloc.h` and the generic MM layer for Book3E/non-hash 64-bit page-table construction.
- Risks/study notes: unlike 32-bit, all intermediate levels are real allocations; vmemmap backing list hints at hotplug/sparse-vmemmap coupling.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgtable-4k.h`
- Purpose: 64-bit non-hash page-table geometry for 4K pages and 4-level tables.
- Important symbols/config: `PTE/PMD/PUD/PGD_INDEX_SIZE`, derived shifts/sizes/masks, `p4d_*` helpers, and `remap_4k_pfn()` alias.
- Dependencies/integration: included by `asm/nohash/64/pgtable.h`; shapes all higher-level walk/population logic.
- Risks/study notes: `p4d_bad()` being `p4d_val == 0` is unusual but consistent with this representation; no masked bits at any upper level means upper entries are treated as aligned pointers.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/64/pgtable.h`
- Purpose: main 64-bit non-hash page-table definition for Book3E-style kernels.
- Important symbols/config: kernel virtual layout (`KERN_VIRT_*`, `VMALLOC_*`, `KERN_IO_*`, `VMEMMAP_*`), inclusion of `pte-e500.h`, PMD/PUD helpers, swap-entry encoding, hugepage write-protect helper, and vmemmap mapping APIs.
- Dependencies/integration: central to address-space layout, page-table walking, hugepage operations, and exception patching in 64-bit non-hash kernels.
- Risks/study notes: layout constants are ABI-critical for kernel mappings; `pmd_bad/pud_bad` rely on `is_kernel_addr()`, so pointer-tagging assumptions are baked in.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/hugetlb-e500.h`
- Purpose: Book3E/e500 hugepage helpers.
- Important symbols/config: hugepage size validation (`shift` must be power-of-4 aligned by comment/bit test), `flush_hugetlb_page`, and `arch_make_huge_pte()` which encodes page size in `_PAGE_PSIZE_MSK`.
- Dependencies/integration: depends on e500 PTE page-size encoding from `pte-e500.h`; used by hugetlb code on non-hash e500 platforms.
- Risks/study notes: the shift validity check is intentionally simple and architecture-specific; hugepage size is encoded by subtracting `_PAGE_PSIZE_SHIFT_OFFSET`.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/kup-booke.h`
- Purpose: KUAP support for BookE via the PID register.
- Important symbols/config: `__kuap_lock`, save/restore helpers, user access begin/end wrappers with `isync`, and `__bad_kuap_fault()` classification.
- Dependencies/integration: coupled to thread PID state (`current->thread.pid`), entry/exit code, and MMU feature patching. It is the BookE counterpart to the 8xx KUAP header.
- Risks/study notes: KUAP state is represented by whether PID is zero/nonzero, so any path that manipulates PID for other reasons needs careful auditing.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/mmu-e500.h`
- Purpose: BookE/Book3E MMU and MAS/TLB register definitions plus page-size metadata.
- Important symbols/config: exhaustive `MAS0..MAS8`, `MMUCFG`, `TLBnCFG`, `TLBnPS` bitfields; `mmu_psize_def`, `shift_to_mmu_psize`, `struct tlb_core_data`, and 64-bit Book3E-specific globals like `linear_map_top`/`book3e_htw_mode`.
- Dependencies/integration: fundamental contract for TLB management, page-size encoding, hugepage support, preload behavior, and per-core miss-handler state.
- Risks/study notes: both 32-bit and 64-bit e500/book3e consume this header; HUGETLB preload behavior is encoded by macro, not function, so downstream code branches at compile time.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/mmu.h`
- Purpose: selector header choosing the non-hash MMU definition for 44x, e500, or 8xx.
- Important symbols/config: purely Kconfig dispatch through `CONFIG_44x`, `CONFIG_PPC_E500`, `CONFIG_PPC_8xx`.
- Dependencies/integration: all generic non-hash code includes this to obtain the right `mm_context_t`, page-size constants, and register definitions.
- Risks/study notes: no fallback path exists; unsupported configs would fail at include-time, which is intentional.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/pgalloc.h`
- Purpose: shared non-hash page-table allocation/free layer above 32/64-bit specializations.
- Important symbols/config: `pgd_alloc/free`, `pgtable_free[_tlb]`, `__tlb_remove_table`, `__pte_free_tlb`, plus 8xx-specific copying of kernel PGD slots from `swapper_pg_dir`.
- Dependencies/integration: sits between generic MM teardown and arch-specific slab/fragment allocation; includes either `nohash/64/pgalloc.h` or `nohash/32/pgalloc.h`.
- Risks/study notes: low bits of stored table pointers are overloaded with index-size metadata for deferred free; that encoding assumes sufficient alignment.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/pgtable.h`
- Purpose: shared non-hash PTE API layer over 32-bit/64-bit variants.
- Important symbols/config: generic `pte_update`, access/dirty/write helpers, `__set_pte_at`, cacheability `pgprot_*` transforms, `PAGE_KERNEL*` definitions, and kernel map/unmap declarations.
- Dependencies/integration: this is the common implementation layer most non-hash MM code uses after platform-specific PTE format selection.
- Risks/study notes: `pte_update` may iterate over multiple entries for huge mappings and triggers 44x icache-flush bookkeeping; `__set_pte_at` has separate sequencing for 64-bit PTEs on PPC32.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/pte-e500.h`
- Purpose: Book3E/e500 PTE bit format shared by 32-bit and 64-bit non-hash code.
- Important symbols/config: architected `_PAGE_*` bits, derived Linux permission combinations, `PTE_RPN_SHIFT=24`, `_PAGE_BASE[_NC]`, plus helpers `pte_mkexec`, `pte_huge_size`, `pmd_leaf[_size]`, and `pud_leaf[_size]`.
- Dependencies/integration: included by both non-hash 32-bit e500 and non-hash 64-bit pgtable code, so it is a cross-width format definition.
- Risks/study notes: on PPC32, `_PTE_NONE_MASK` preserves upper bits; leaf detection on PPC64 uses sign checks on entry values, which is representation-sensitive.

## `sources/bpf-next/arch/powerpc/include/asm/nohash/tlbflush.h`
- Purpose: TLB flush API for non-hash MMUs, with inline 8xx implementations and externs elsewhere.
- Important symbols/config: `flush_tlb_range`, `local_flush_tlb_mm/page/page_psize`, `flush_tlb_kernel_range`, SMP wrappers, and `MMU_NO_CONTEXT`.
- Dependencies/integration: generic MM code calls these; 8xx uses direct inline `tlbie/tlbia` sequences while other platforms supply C/asm implementations.
- Risks/study notes: 8xx kernel-range flush chooses single-page vs global invalidation by size; SMP vs UP changes the exported macro/function surface.

## `sources/bpf-next/arch/powerpc/include/asm/nvram.h`
- Purpose: PowerPC NVRAM partition/error-log interface definitions.
- Important symbols/config: `OOPS_HDR_VERSION`, `struct err_log_info`, `struct nvram_os_partition`, packed `struct oops_log_info`, platform-conditional APIs for pSeries/MMIO NVRAM, and partition CRUD/read-write helpers.
- Dependencies/integration: ties kernel error/oops logging, RTAS/pSeries support, and PowerMac XPRAM access into a shared NVRAM abstraction.
- Risks/study notes: partition offsets exclude `err_log_info` payload headers by contract; endian-qualified fields in log structs indicate firmware/on-media ABI.

## `sources/bpf-next/arch/powerpc/include/asm/ohare.h`
- Purpose: register/bit definitions for the legacy O’Hare I/O controller.
- Important symbols/config: feature-control register offsets `OHARE_MBCR`/`OHARE_FCR`, feature bits for SCC/IDE/media-bay control, and canned feature masks `PBOOK_FEATURES` and `STARMAX_FEATURES`.
- Dependencies/integration: used by old PowerMac platform code managing onboard peripherals.
- Risks/study notes: comments explicitly mark several bit meanings as guesses or needing verification, so callers should be hardware-specific and conservative.

## `sources/bpf-next/arch/powerpc/include/asm/opal-api.h`
- Purpose: firmware ABI definition for OPAL calls, return codes, tokens, enums, and data structures.
- Important symbols/config: `OPAL_*` return codes and call numbers, extensive enums for PCI/EEH/XIVE/HMI/IPMI/etc., and numerous packed/big-endian structures (`opal_msg`, `OpalHMIEvent`, PHB error data, SG lists, I2C requests, MPIPL metadata).
- Dependencies/integration: this is the wire contract between kernel and OPAL firmware; `asm/opal.h` wraps these definitions with callable C prototypes.
- Risks/study notes: endianness and structure packing are ABI-critical; token values and struct layouts must stay stable because they represent firmware interface, not just kernel-internal API.

## `sources/bpf-next/arch/powerpc/include/asm/opal.h`
- Purpose: C-callable OPAL firmware wrapper declarations and higher-level helper APIs.
- Important symbols/config: prototypes for nearly every OPAL token, async token/message helpers, notifier registration, subsystem init hooks, scatter-gather helpers, and lightweight utilities like `opal_get_async_rc()`.
- Dependencies/integration: layers on top of `opal-api.h`, OF discovery, notifier chains, console, error logging, sensor, flash, XIVE, and reboot/power control subsystems.
- Risks/study notes: this is declaration-heavy but integration-dense; most interfaces pass firmware-endian buffers, async tokens, or firmware-owned IDs, so users must respect the firmware ABI from `opal-api.h`.

## `sources/bpf-next/arch/powerpc/include/asm/paca.h`
- Purpose: definition of the per-CPU area (`paca_struct`) for PPC64.
- Important symbols/config: `local_paca` register binding in `r13`, `get_paca()`, and a large `struct paca_struct` containing exception save areas, MMU/TLB state, current task pointers, idle/KVM/HMI/MCE/accounting fields, per-cpu offsets, and stack pointers.
- Dependencies/integration: central to PPC64 low-level asm, exception entry, per-cpu data, MMU context switching, KVM, machine-check handling, and paravirt.
- Risks/study notes: layout is performance- and asm-sensitive; comments call out cacheline placement and fields that must remain adjacent/aligned for lock code or exception handlers.

## `sources/bpf-next/arch/powerpc/include/asm/page.h`
- Purpose: core PowerPC page/address translation header spanning PPC32 and PPC64.
- Important symbols/config: `HPAGE_*`, `KERNELBASE/PAGE_OFFSET/PHYSICAL_START/MEMORY_START`, `__va/__pa` variants, `virt_to_pfn`, `virt_addr_valid`, `is_kernel_addr`, and inclusion of page-table type headers.
- Dependencies/integration: everything memory-management-related depends on these translations and layout constants; behavior diverges sharply across BookE relocatable kernels, classic PPC32, and PPC64.
- Risks/study notes: the detailed relocation comments matter; PPC32 BookE relocatable kernels use `virt_phys_offset`, not the simpler `PAGE_OFFSET` arithmetic.

## `sources/bpf-next/arch/powerpc/include/asm/page_32.h`
- Purpose: PPC32 page-size-dependent helpers and PTE base type.
- Important symbols/config: `PTE_SHIFT` selection, `pte_basic_t` width depending on `CONFIG_PTE_64BIT`, `clear_page()` via `dcbz`, `copy_page()`, and log2 helpers `PGD_T_LOG2`/`PTE_T_LOG2`.
- Dependencies/integration: consumed by page-table geometry code and low-level memory clearing routines.
- Risks/study notes: `clear_page()` assumes cacheline alignment and cacheable memory; 16K/256K/8xx configurations alter `PTE_SHIFT`, affecting table geometry upstream.

## `sources/bpf-next/arch/powerpc/include/asm/page_64.h`
- Purpose: PPC64 page constants, segment-ID helpers, and optimized page clearing.
- Important symbols/config: fixed `HW_PAGE_SHIFT=12`, `PAGE_FACTOR`, segment constants (`SID_SHIFT`, `GET_ESID`, 1T variants), `clear_page()` implementation, and stack/data default VMA flags.
- Dependencies/integration: used by PPC64 memory-management, firmware-facing 4K-page concepts, and segment-based MMU code.
- Risks/study notes: Linux page size may be 64K while hardware/shared interfaces remain 4K; code reading this header must distinguish software and hardware page notions.

## `sources/bpf-next/arch/powerpc/include/asm/papr-sysparm.h`
- Purpose: typed wrapper around PAPR system-parameter RTAS interface.
- Important symbols/config: `papr_sysparm_t`, `mk_papr_sysparm()`, predefined parameter tokens, `struct papr_sysparm_buf`, and alloc/get/set/free APIs.
- Dependencies/integration: bridges kernel code to RTAS/PAPR system-parameter firmware calls, using UAPI token definitions.
- Risks/study notes: buffer layout is firmware work-area ABI, not userspace ABI; symbolic constants map directly to PAPR spec tokens.

## `sources/bpf-next/arch/powerpc/include/asm/paravirt.h`
- Purpose: paravirtualization helpers, mainly for PowerVM shared-processor behavior.
- Important symbols/config: `shared_processor` static key, steal-clock hook, yield/prod helpers issuing hypercalls, `yield_count_of`, idle/dispatched tests, and the higher-level `vcpu_is_preempted()` heuristic.
- Dependencies/integration: depends on paca/lppaca/hypervisor-call infrastructure, SPLPAR, KVM guest detection, and CPU-thread topology. It informs spinlock and scheduler heuristics.
- Risks/study notes: `vcpu_is_preempted()` is intentionally heuristic and speculative; comments explain why yield-count alone is insufficient and why sibling-thread/core checks are needed.

## `sources/bpf-next/arch/powerpc/include/asm/parport.h`
- Purpose: PowerPC-specific helper for probing non-PCI PC-style parallel ports from device tree.
- Important symbols/config: `parport_pc_find_nonpci_ports()` scans `pnpPNP,400` nodes, parses `reg`, maps IRQ, and calls `parport_pc_probe_port`.
- Dependencies/integration: this header is only for `drivers/parport/parport_pc.c`; it depends on OF IRQ/property APIs and the parport core probe function.
- Risks/study notes: it assumes a specific `reg` layout (`prop[1]`, `prop[2]`) and ignores malformed/oversized properties; only DT-described ports are considered.

## `sources/bpf-next/arch/powerpc/include/asm/pasemi_dma.h`
- Purpose: full register/descriptor definition header for the PA Semi DMA engine.
- Important symbols/config: status/register layouts, per-channel register offsets/bitfields, descriptor format macros for TX/RX/copy/function/control descriptors, `enum pasemi_dmachan_type`, `struct pasemi_dmachan`, and allocation/control prototypes.
- Dependencies/integration: used by PASemi Ethernet/function/security drivers and platform DMA support code. It is effectively the hardware programming model in header form.
- Risks/study notes: descriptor encodings are dense and hardware-facing; field macros assume exact bit positions and 64-bit descriptor words, so endianness/packing bugs would be severe.

## `sources/bpf-next/arch/powerpc/include/asm/pci-bridge.h`
- Purpose: PowerPC host-bridge abstraction for PCI.
- Important symbols/config: `struct pci_controller_ops`, `struct pci_controller`, early config-space accessors, indirect-config helpers, OF/device-node association, and PPC64-only `struct pci_dn`.
- Dependencies/integration: central to PCI host bridge discovery, config access, MSI/IOMMU integration, EEH, SR-IOV metadata, and OF-driven PCI topology.
- Risks/study notes: `pci_controller` mixes generic bridge resources with platform quirks (`indirect_type` flags) and PPC64-only metadata; this is a high-fanout integration header.

## `sources/bpf-next/arch/powerpc/include/asm/pci.h`
- Purpose: top-level PowerPC PCI arch header.
- Important symbols/config: probe-mode constants, minimum I/O/MEM windows, legacy IDE IRQ hook, DMA-ops setup, mmap/legacy access declarations, PHB dynamic add/remove APIs, OF scanning, and resource/io-space helpers.
- Dependencies/integration: depends on `ppc_md`, DMA mapping, PCI host-bridge layer, OF PCI discovery, and PPC64-specific bridge setup.
- Risks/study notes: much of the behavior is PPC64-only despite the generic name; code must check config coverage before assuming exported helpers exist.

## `sources/bpf-next/arch/powerpc/include/asm/percpu.h`
- Purpose: PowerPC override for per-CPU offset handling, using PACA on PPC64.
- Important symbols/config: `__my_cpu_offset` from `local_paca->data_offset` under SMP, static-key `percpu_first_chunk_is_paged`, then inclusion of generic percpu support.
- Dependencies/integration: ties generic per-cpu infrastructure to the PPC64 PACA model and first-chunk allocation mode.
- Risks/study notes: this header is deceptively small but fundamental; wrong PACA setup breaks all per-cpu access on PPC64.

## `sources/bpf-next/arch/powerpc/include/asm/perf_event.h`
- Purpose: umbrella perf-event header selecting server or Freescale embedded PMU support and defining arch perf helpers.
- Important symbols/config: compile-time inclusion of `perf_event_server.h` and/or `perf_event_fsl_emb.h`, fallback stubs when PMU support is absent, `perf_arch_fetch_caller_regs`, and extended-reg access declarations.
- Dependencies/integration: interfaces perf core with PowerPC pt_regs/MSR conventions and optional PMU backends.
- Risks/study notes: `regs->result` is repurposed as a selector between MSR/SIAR in sampling paths; that convention matters for any consumer of the captured pt_regs.

## `sources/bpf-next/arch/powerpc/include/asm/perf_event_fsl_emb.h`
- Purpose: Freescale embedded PMU description API.
- Important symbols/config: `MAX_HWEVENTS=6`, event flag bits, `struct fsl_emb_pmu` with event translation/generic/cache-event tables, and `register_fsl_emb_pmu()`.
- Dependencies/integration: plugs Freescale embedded PMUs into the generic perf backend.
- Risks/study notes: restricted-event support is expressed only as a contiguous low-counter range, which is simple but constraining.

## `sources/bpf-next/arch/powerpc/include/asm/perf_event_server.h`
- Purpose: classic/server Power PMU description interface.
- Important symbols/config: `struct mmcr_regs`, `struct power_pmu` with constraint/alternative/MMCR callback hooks, PMU flag bits (`PPMU_*`), sysfs attribute helper macros, and registration API.
- Dependencies/integration: perf core, PMU-specific driver code, MMCR programming logic, branch-history support, and sysfs event exposure all depend on this contract.
- Risks/study notes: the long comment on constraint encoding is essential; event scheduling correctness depends on understanding select/add/NAND fields, not just function signatures.

## `sources/bpf-next/arch/powerpc/include/asm/pgalloc.h`
- Purpose: top-level PowerPC page-table allocation API and cache definitions.
- Important symbols/config: `pgtable_gfp_flags`, `PGALLOC_GFP`, PTE fragment alloc/free APIs, page-table slab cache array `pgtable_cache[]`, and inclusion of Book3S or non-hash allocator backends.
- Dependencies/integration: used by generic MM page-table allocation paths; bridges init/accounting semantics with arch-specific fragment allocation.
- Risks/study notes: `__GFP_ACCOUNT` is suppressed only for `init_mm` in non-module builds; fragment allocation means “pte page” is not always a standalone page allocation.

## `sources/bpf-next/arch/powerpc/include/asm/pgtable-be-types.h`
- Purpose: big-endian page-table entry types for PPC64 Book3S-style builds.
- Important symbols/config: BE-wrapped `pte_t/pmd_t/pud_t/pgd_t`, conversion helpers `__pte`, `pte_val`, raw accessors, `pgprot_t`, `real_pte_t`, and atomic exchange helpers `pte_xchg/pmd_xchg`.
- Dependencies/integration: underpins page-table representation where entries are stored big-endian in memory but manipulated as CPU-endian values in code.
- Risks/study notes: the raw-vs-cpu-endian split is critical; atomic cmpxchg paths operate on raw stored values, so any direct field access would be wrong.

## `sources/bpf-next/arch/powerpc/include/asm/pgtable-masks.h`
- Purpose: derive generic Linux protection constants from arch-provided `_PAGE_*` primitives.
- Important symbols/config: default `_PAGE_NA/_RO/_RW/...` fallbacks, kernel permission fallbacks, and standard `PAGE_*` user mapping macros.
- Dependencies/integration: included by platform-specific PTE format headers to finish building the common protection-map vocabulary.
- Risks/study notes: this file assumes lower-level headers defined `_PAGE_BASE` and core permission bits correctly; mistakes there propagate silently into all protection constants.

## `sources/bpf-next/arch/powerpc/include/asm/pgtable-types.h`
- Purpose: native-endian page-table entry type definitions for non-BE-special cases and PPC32.
- Important symbols/config: `pte_t/pmd_t/pud_t/pgd_t/pgprot_t`, `__pte`/`pte_val`, PPC85xx 64-bit PGD handling, `real_pte_t`, and PPC64 Book3S `pte_xchg`.
- Dependencies/integration: paired with `page_32.h`/`page.h` and consumed by most page-table code outside the BE-specific path.
- Risks/study notes: `pte_t` becomes a 4-field struct for 8xx 16K pages, so generic code must use accessors; direct assumptions about scalar PTE types are unsafe.

## `sources/bpf-next/arch/powerpc/include/asm/pgtable.h`
- Purpose: top-level PowerPC page-table API shared by Book3S and non-hash backends.
- Important symbols/config: includes platform pgtable backend, defines `PAGE_KERNEL_EXEC`, `PAGE_AGP`, PFN/PTE helpers, `pte_pfn/pte_pgprot`, cache-update hooks, PTE fragment accessors, vmemmap-on-memory support, and `phys_mem_access_prot`.
- Dependencies/integration: this is the main arch MM header seen by generic kernel memory-management code.
- Risks/study notes: behavior of `update_mmu_cache_range()` is feature-sensitive (`HPTE_TABLE`, radix, e500 hugetlb); many apparently generic helpers actually depend on backend-specific macros defined earlier.

## `sources/bpf-next/arch/powerpc/include/asm/pkeys.h`
- Purpose: PowerPC memory-protection-key management API for Book3S 64-bit.
- Important symbols/config: `ARCH_VM_PKEY_FLAGS`, access-mask override with execute-disable, allocation bitmap helpers, `mm_pkey_alloc/free`, `arch_override_mprotect_pkey`, `arch_set_user_pkey_access`, and `execute_only_pkey`.
- Dependencies/integration: depends on MMU feature detection, per-mm `context.pkey_allocation_map`, and Book3S 64-bit backend support.
- Risks/study notes: reserved keys are explicitly excluded from allocation; pkey 0 is kernel-associated and cannot be permission-modified by userspace, which is a key semantic constraint.
