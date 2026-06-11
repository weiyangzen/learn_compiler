## `sources/bpf-next/arch/powerpc/mm/book3s64/radix_pgtable.c`
- Purpose: boot/runtime page-table construction and teardown for Book3S-64 radix MMU, including linear map creation, early MMU bring-up, strict RWX adjustments, vmemmap population, memory hotplug helpers, KFENCE pool mapping, and THP/hugetlb page-table helpers.
- Important symbols/config: `early_alloc_pgtable()`, `__map_kernel_page()`, `create_physical_mapping()`, `radix_init_pgtable()`, `radix__early_init_mmu()`, `radix__vmemmap_populate()`, `remove_pagetable()`, `radix__ptep_set_access_flags()`. Major feature gates are `CONFIG_STRICT_KERNEL_RWX`, `CONFIG_KFENCE`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_SPARSEMEM_VMEMMAP`, `CONFIG_TRANSPARENT_HUGEPAGE`.
- Dependencies/integration: drives `init_mm` kernel mappings, consumes `memblock`, device tree page-size encodings, CPU feature flags, and TLB flush helpers from radix TLB code. It also feeds page-size accounting via `update_page_count()` and installs process/partition tables for bare-metal radix.
- Risks: early/late allocation paths must remain equivalent; large-page decisions depend on alignment, `memory_block_size`, and RWX boundaries; several paths reinterpret upper-level entries as `pte_t *`, so leaf/non-leaf detection must stay exact. POWER9 coprocessor permission-relaxation quirks are handled here and can regress silently if TLB rules change.
- Study notes: follow boot flow from `radix__early_init_devtree()` to `radix__early_init_mmu()`, then inspect hotplug/vmemmap removal paths separately; they are effectively a second subsystem layered on the same page-table primitives.

## `sources/bpf-next/arch/powerpc/mm/book3s64/radix_tlb.c`
- Purpose: radix-specific TLB/PWC invalidation for process, partition, kernel, range, hugepage, and guest/LPID scopes on POWER9+.
- Important symbols/config: low-level asm wrappers `__tlbiel_*`/`__tlbie_*`, selection helpers `_tlbiel_pid()`, `_tlbie_va()`, `flush_type_needed()`, exported APIs like `radix__flush_tlb_mm()`, `radix__flush_tlb_range()`, `radix__flush_tlb_kernel_range()`, `radix__flush_all_lpid()`. Tunables: `tlb_single_page_flush_ceiling`, `tlb_local_single_page_flush_ceiling` via `debugfs`.
- Dependencies/integration: tied to `mm->context.id`, `mm_cpumask`, `active_cpus`, coprocessor refcounting, pseries `H_RPT_INVALIDATE`, and CPU errata/feature bits (`CPU_FTR_ARCH_31`, P9 TLBIE bugs, GTSE availability). Called by page-table updates, mm teardown, THP collapse, and KVM/HV guest invalidation paths.
- Risks: correctness depends on subtle escalation rules between local `tlbiel`, global `tlbie`, hypervisor invalidation, and extra PWC flushes. The lazy-TLB cpumask trimming logic is concurrency-heavy and easy to regress.
- Study notes: read the file in layers: asm encodings, bug-fixup helpers, local/global multicast wrappers, then policy (`flush_type_needed()`). That separation explains why many exported flush APIs are thin wrappers.

## `sources/bpf-next/arch/powerpc/mm/book3s64/slb.c`
- Purpose: Segment Lookaside Buffer management for Book3S-64 hash MMU: bolted entries, SLB fault handling, context-switch flushing, preload caching, and shadow save/restore.
- Important symbols/config: `switch_slb()`, `slb_initialize()`, `slb_insert_entry()`, `slb_allocate_kernel()`, `slb_allocate_user()`, raw handler `do_slb_fault`. Boot params `stress_slb` and `no_slb_preload` become static keys.
- Dependencies/integration: depends on PACA shadow/cache fields, segment-size/page-size encodings, slice-based user page-size selection, and interrupt context constraints. Kernel/user SLB misses feed directly into fault handling and context switching.
- Risks: many paths run with hard IRQs disabled or in raw interrupt context and must avoid touching unbolted memory. Bitmap/cache state can drift from hardware if bolted/non-bolted replacement rules change.
- Study notes: the file is half “shadow bookkeeping” and half “fault-time allocation.” The comments around `switch_slb()` and `do_slb_fault()` are the best map for what is safe in each execution mode.

## `sources/bpf-next/arch/powerpc/mm/book3s64/slice.c`
- Purpose: hash-MMU “slice” allocator for user address space placement and per-slice page-size conversion, mainly for hugepage-aware mmap placement.
- Important symbols/config: `slice_get_unmapped_area()`, `slice_convert()`, `slice_find_area_*()`, `get_slice_psize()`, `slice_init_new_context_exec()`, `slice_is_hugepage_only_range()`. Disabled/short-circuited when `radix_enabled()`.
- Dependencies/integration: integrates with `mm->context` slice masks/packed size arrays, SLB flushing on conversion, hugepage file detection, and extended-context allocation. Architecture `arch_get_unmapped_area*()` delegates here only for hash mode.
- Risks: conversion is stateful and concurrent; `slice_convert_lock` protects psize metadata but not VMA policy generally. Fixed mappings can fail with `-EBUSY` if slice compatibility is wrong.
- Study notes: understand the mask vocabulary first: “good”, “compat”, “free”, “potential”. Most of the allocator logic is just set arithmetic over those masks.

## `sources/bpf-next/arch/powerpc/mm/book3s64/subpage_prot.c`
- Purpose: implements hash-MMU subpage protection (`subpage_prot` syscall), storing 2-bit access restrictions per 4K subpage inside 64K pages.
- Important symbols/config: `subpage_prot_free()`, `subpage_prot_clear()`, `SYSCALL_DEFINE3(subpage_prot, ...)`, `hpte_flush_range()`, `subpage_mark_vma_nohuge()`. Disabled under radix with `-ENOENT`.
- Dependencies/integration: uses `mm->context.hash_context->spt`, page-table walks/updates, hugepage splitting (`CONFIG_TRANSPARENT_HUGEPAGE`), and segment demotion via `demote_segment_4k()`.
- Risks: the syscall drops and retakes `mmap_lock` around `copy_from_user()`, so table allocation/state updates must already be stable. It also forces `VM_NOHUGEPAGE`, which changes later VMA behavior.
- Study notes: this is legacy hash-only machinery; most current radix systems will never exercise it, but it still affects mm-context teardown.

## `sources/bpf-next/arch/powerpc/mm/book3s64/trace.c`
- Purpose: minimal translation unit that pulls in THP tracepoint definitions for this directory.
- Important symbols/config: only conditional include of `<trace/events/thp.h>` under `CONFIG_TRANSPARENT_HUGEPAGE`.
- Dependencies/integration: exists so tracepoint references emitted in other Book3S64 MM files have one C file that instantiates the trace machinery.
- Risks/study notes: no logic here; only relevant if tracepoint linkage/ODR issues arise.

## `sources/bpf-next/arch/powerpc/mm/cacheflush.c`
- Purpose: generic PowerPC I-cache/D-cache maintenance helpers for executable memory, user page setup, and folio/page flushes.
- Important symbols/config: `flush_icache_range()`, `flush_dcache_icache_folio()`, `flush_icache_user_page()`, `clear_user_page()`, `copy_user_page()`, plus coherent-icache fast path `flush_coherent_icache()`.
- Dependencies/integration: uses CPU feature checks, cache geometry helpers, highmem mapping, and low-level `icbi/dcbst` sequences. Called after text patching/JIT/module writes and page population.
- Risks: correctness is architecture- and MMU-type-sensitive; 44x and highmem paths are intentionally special. Missing flushes become execute-after-write bugs, but over-flushing mainly costs performance.
- Study notes: the main branch point is “coherent icache vs manual clean+invalidate”; then separate highmem/phys-address handling for full-page flushes.

## `sources/bpf-next/arch/powerpc/mm/copro_fault.c`
- Purpose: fault handling support for coprocessors/accelerators (SPU/AFU) accessing process memory, plus hash-mode SLB descriptor calculation for copro MMUs.
- Important symbols/config: `copro_handle_mm_fault()`, `copro_calculate_slb()`. The latter is only built for `CONFIG_PPC_64S_HASH_MMU`.
- Dependencies/integration: mirrors portions of normal page-fault flow using `lock_mm_and_find_vma()` and `handle_mm_fault()`. SLB calculation depends on slice/page-size and region-ID helpers.
- Risks: explicitly “not fully in sync” with core `do_page_fault`; corner cases may diverge. Radix/hash differences matter for PROTFAULT expectations.
- Study notes: useful as a compact reference for “foreign mm fault” handling without the full complexity of `fault.c`.

## `sources/bpf-next/arch/powerpc/mm/dma-noncoherent.c`
- Purpose: cache maintenance for non-coherent DMA on PowerPC.
- Important symbols/config: `arch_sync_dma_for_device()`, `arch_sync_dma_for_cpu()`, `arch_dma_prep_coherent()`, with internal `__dma_sync()` and highmem page-segment walker.
- Dependencies/integration: built on cache flush/invalidate primitives and `page_address`/`kmap_atomic` access. Exported arch hooks back DMA API semantics (`DMA_TO_DEVICE`, `DMA_FROM_DEVICE`, etc.).
- Risks: alignment-sensitive invalidation for `DMA_FROM_DEVICE` avoids dropping unrelated dirty cachelines; that branch is correctness-critical. Highmem segmented walking must preserve IRQ state.
- Study notes: small file, but semantics are subtle: “from device” is the dangerous case because invalidate is only safe on cacheline boundaries.

## `sources/bpf-next/arch/powerpc/mm/drmem.c`
- Purpose: dynamic reconfiguration memory (DRMEM) parsing, in-memory LMB tracking, and device-tree property regeneration/update.
- Important symbols/config: `drmem_info`, `drmem_update_dt()`, `walk_drmem_lmbs*()`, `drmem_update_lmbs()`, `drmem_init()`. Supports both `ibm,dynamic-memory` v1 and `ibm,dynamic-memory-v2`.
- Dependencies/integration: consumes OF flat-tree and live-tree APIs, keeps LMB metadata for hotplug/reconfiguration, and uses an `in_drmem_update` guard to avoid self-triggered DT notifier loops.
- Risks: property cloning and v1/v2 conversion must preserve exact cell layout; off-by-one errors in grouped v2 `seq_lmbs` handling would corrupt firmware-visible state.
- Study notes: read this as two mirrored directions: parse DT into `drmem_info`, then serialize `drmem_info` back into DT.

## `sources/bpf-next/arch/powerpc/mm/fault.c`
- Purpose: central PowerPC page-fault handler covering user/kernel faults, pkeys, KFENCE, bad-fault classification, mmap locking, and signal/OOPS generation.
- Important symbols/config: `___do_page_fault()`, `bad_kernel_fault()`, `access_error()`, `access_pkey_error()`, `mm_fault_error()`, `bad_page_fault()`, `do_bad_segment_interrupt()`. Uses trap/DSISR interpretation macros across BookE/Book3S variants.
- Dependencies/integration: drives `handle_mm_fault()`, exception tables, KUAP/KUEP, perf page-fault events, KFENCE, hugepage special cases, and radix/hash-specific sanity expectations.
- Risks: mixed fast/slow paths with VMA lock under RCU and fallback to full `mmap_lock` make control flow dense. Kernel faults on user addresses are only acceptable in tightly whitelisted exception-table contexts.
- Study notes: split analysis into phases: pre-checks and bad-fault screening, lockless VMA lookup path, full `mmap_lock` retry path, then signal/OOPS exit paths.

## `sources/bpf-next/arch/powerpc/mm/hugetlbpage.c`
- Purpose: PowerPC hugepage page-table allocation helpers and hugepage-size registration during boot.
- Important symbols/config: `huge_pte_offset()`, `huge_pte_alloc()`, `alloc_bootmem_huge_page()`, `arch_hugetlb_valid_size()`, `hugetlbpage_init()`, `arch_hugetlb_cma_order()`. Book3S64 pseries has special gigantic-page early boot handling.
- Dependencies/integration: uses MMU page-size table `mmu_psize_defs`, firmware mode checks, hugetlb core registration (`hugetlb_add_hstate()`), and early bootmem lists.
- Risks: size validity depends on hardware page-size support and page-table geometry; the pseries gigantic-page free-array path is bounded by `MAX_NUMBER_GPAGES`.
- Study notes: most policy is “discover supported sizes from `mmu_psize_defs` and register them”; only the pseries early gigantic-page handling is materially architecture-specific.

## `sources/bpf-next/arch/powerpc/mm/init-common.c`
- Purpose: shared MM initialization globals and helpers, including KUEP/KUAP boot parameters and pgtable slab-cache creation.
- Important symbols/config: exported addresses `memstart_addr`, `kernstart_addr`, `kernstart_virt_addr`; early params `nosmep`/`nosmap`; `setup_kup()`, `pgtable_cache_add()`, `pgtable_cache_init()`, `pgtable_cache[]`.
- Dependencies/integration: wired into early boot security setup and page-table allocator infrastructure used by later MM code and KVM HV.
- Risks: pgtable cache alignment is coupled to low-bit tagging for RCU-free batching; changing `MAX_PGTABLE_INDEX_SIZE` or cache sizing requires matching ctor/alignment logic.
- Study notes: despite the filename, this file is mostly “globals + cache factory”, not mapping logic.

## `sources/bpf-next/arch/powerpc/mm/init_32.c`
- Purpose: 32-bit MMU bootstrap, lowmem sizing, RAM mapping, early ioremap window setup, KASAN MMU init, and KUP enablement.
- Important symbols/config: `MMU_init()`, globals `total_memory`, `total_lowmem`, `lowmem_end_addr`, `__max_low_memory`, `virt_phys_offset` under `CONFIG_RELOCATABLE`.
- Dependencies/integration: sequences platform hooks `MMU_init_hw()` and `mapin_ram()`, then `kasan_mmu_init()`, `setup_kup()`, and feature fixups. Uses memblock-derived RAM size and optional 85xx lowmem adjustment.
- Risks: current memblock limit is relaxed only after the linear map is in place; incorrect lowmem truncation affects everything from highmem to early allocators.
- Study notes: this is the main “bridge” from very early arch setup to generic MM initialization on 32-bit.

## `sources/bpf-next/arch/powerpc/mm/init_64.c`
- Purpose: 64-bit MM early policy, especially vmemmap population/freeing and Book3S64 MMU-mode selection/device-tree probing.
- Important symbols/config: vmemmap helpers `vmemmap_populate()`, `vmemmap_free()`, linked-list backing tracking, radix gating via `disable_radix`, `early_check_vec5()`, `mmu_early_init_devtree()`, `memory_block_size`.
- Dependencies/integration: ties together memblock, sparsemem/vmemmap, radix/hash early-init entry points, OF feature negotiation, and hugepage default-size setup.
- Risks: vmemmap reuse/free bookkeeping (`vmemmap_list`, `next`, `num_left`, `num_freed`) is custom and fragile. Early radix eligibility depends on firmware DT properties and command line.
- Study notes: conceptually two subsystems share the file: generic 64-bit vmemmap management, and Book3S64 translation-mode negotiation.

## `sources/bpf-next/arch/powerpc/mm/ioremap.c`
- Purpose: common front-end wrappers for `ioremap*()` variants and page-by-page early kernel mapping helper.
- Important symbols/config: `ioremap()`, `ioremap_wc()`, `ioremap_coherent()`, `ioremap_prot()`, `early_ioremap_range()`, exported `ioremap_bot`.
- Dependencies/integration: feeds architecture-specific `__ioremap_caller()` implementations, normalizes prot handling, and uses `map_kernel_page()` during early boot.
- Risks/study notes: thin wrapper layer; the real policy split is in `ioremap_32.c` vs `ioremap_64.c`.

## `sources/bpf-next/arch/powerpc/mm/ioremap_32.c`
- Purpose: 32-bit ioremap implementation with early descending allocator and BAT/block-map awareness.
- Important symbols/config: `__ioremap_caller()`, `ioremap_wt()`, `iounmap()`.
- Dependencies/integration: consults `_ISA_MEM_BASE`, `p_block_mapped()/v_block_mapped()`, `page_is_ram()`, `generic_ioremap_prot()`, and `early_ioremap_range()`.
- Risks: early mappings consume space downward from `IOREMAP_TOP` with guard pages; mis-sizing or overlap is easy to get wrong. RAM-remap prevention is disabled in crash dump builds.
- Study notes: the noteworthy distinction is “before slab use early static VA space, after slab use generic vmalloc-backed ioremap”.

## `sources/bpf-next/arch/powerpc/mm/ioremap_64.c`
- Purpose: 64-bit ioremap implementation with early ascending allocator from `ioremap_bot`.
- Important symbols/config: `__ioremap_caller()`, `iounmap()`.
- Dependencies/integration: rejects `H_PAGE_4K_PFN` prot hack, uses generic ioremap after slab, and otherwise maps page-by-page via `early_ioremap_range()`.
- Risks: early mappings only guard against zero/unaligned base and rely on monotonically increasing `ioremap_bot`; no block-map shortcut exists here.
- Study notes: substantially simpler than 32-bit because there is no BAT/block-map path.

## `sources/bpf-next/arch/powerpc/mm/kasan/8xx.c`
- Purpose: 8xx-specific KASAN shadow population, with large 8M/512K huge mappings where possible.
- Important symbols/config: `kasan_init_shadow_8M()`, `kasan_init_region()`.
- Dependencies/integration: uses `memblock`, PowerPC page-table helpers, early shadow tables, and kernel TLB flushes.
- Risks: mixed huge/non-huge shadow mappings depend on alignment; the code mutates PMD/PTE state directly and assumes early tables still point to shared KASAN placeholders.
- Study notes: this is an optimization layer on top of generic 32-bit KASAN init logic.

## `sources/bpf-next/arch/powerpc/mm/kasan/Makefile`
- Purpose: KASAN object selection for PowerPC MM sub-architectures.
- Important symbols/config: disables sanitizer/instrumentation on these files (`KASAN_SANITIZE := n`, `KCOV_INSTRUMENT := n`), selects `init_32.o`, `8xx.o`, `book3s_32.o`, `init_book3s_64.o`, `init_book3e_64.o`.
- Dependencies/integration: build-time routing only; ensures early KASAN setup code is not self-instrumented.
- Risks/study notes: changes here alter which architecture-specific init path is linked; the “no instrumentation” lines are mandatory for bootstrap code.

## `sources/bpf-next/arch/powerpc/mm/kasan/book3s_32.c`
- Purpose: Book3S-32 KASAN shadow setup, preferring BAT mappings for shadow coverage before falling back to page tables.
- Important symbols/config: `kasan_init_region()`, `bat_block_size()`, `find_free_bat()`, `setbat()`, `update_bats()`.
- Dependencies/integration: sits atop generic `kasan_init_shadow_page_tables()` and `kasan_update_early_region()` from `init_32.c`.
- Risks: partial BAT coverage plus page-table fallback means two mapping mechanisms coexist; free BAT availability directly affects coverage strategy.
- Study notes: this is the 32-bit Book3S specialization of the weak `kasan_init_region()` hook.

## `sources/bpf-next/arch/powerpc/mm/kasan/init_32.c`
- Purpose: core 32-bit KASAN early shadow bootstrap, page-table allocation, region remapping, and late vmalloc shadow cleanup.
- Important symbols/config: `kasan_init_shadow_page_tables()`, weak `kasan_init_region()`, `kasan_update_early_region()`, `kasan_mmu_init()`, `kasan_init()`, `kasan_late_init()`, `kasan_early_init()`.
- Dependencies/integration: uses `memblock`, early shadow page/PTE arrays, arch MMU feature checks, and total-lowmem iteration.
- Risks: early shadow gets remapped from writable bootstrap mappings to RO zero-page mappings; order matters. `kasan_early_shadow_pte` sharing assumptions are central to later replacement.
- Study notes: this file provides the common scaffold for the 32-bit per-platform region allocators.

## `sources/bpf-next/arch/powerpc/mm/kasan/init_book3e_64.c`
- Purpose: 64-bit Book3E KASAN bootstrap using copied-on-demand page-table levels from the shared early shadow tables.
- Important symbols/config: `kasan_map_kernel_page()`, `kasan_init_phys_region()`, `kasan_early_init()`, `kasan_init()`, plus helpers detecting early shadow PUD/PMD/PTE tables.
- Dependencies/integration: driven by `memblock_alloc_or_panic()`, direct `init_mm` page-table writes, and optional vmalloc zero-shadow removal.
- Risks: table-copy logic assumes untouched shared early KASAN tables can be recognized by physical page identity; if other code mutates them unexpectedly, shadow expansion breaks.
- Study notes: unlike Book3S64 radix, this path explicitly clones intermediate page-table levels as real mappings are installed.

## `sources/bpf-next/arch/powerpc/mm/kasan/init_book3s_64.c`
- Purpose: KASAN initialization for 64-bit Book3S radix systems.
- Important symbols/config: `kasan_init_phys_region()`, `kasan_init()`, with hard requirement on `early_radix_enabled()`.
- Dependencies/integration: uses `map_kernel_page()` for per-page shadow mapping, builds early shadow tables over iomap/vmemmap space, and flips the early zero shadow page to read-only.
- Risks: KASAN simply declines to enable on non-radix boots. The file relies on radix virtual layout constants (`RADIX_VMALLOC_END`, `RADIX_VMEMMAP_END`).
- Study notes: much smaller than other KASAN init files because radix already supplies convenient page-table mapping primitives.

## `sources/bpf-next/arch/powerpc/mm/maccess.c`
- Purpose: architecture hook for nofault kernel memory copy permission checks.
- Important symbols/config: `copy_from_kernel_nofault_allowed()`.
- Dependencies/integration: used by generic nofault copy helpers to restrict source addresses to kernel space.
- Risks/study notes: intentionally tiny; policy is simply `is_kernel_addr()`.

## `sources/bpf-next/arch/powerpc/mm/mem.c`
- Purpose: generic memory-management glue for hotplug linear mappings, zone sizing, paging init, late MM preinit, `/proc/iomem` RAM resources, `devmem`, and execmem layout.
- Important symbols/config: `arch_add_memory()`, `arch_remove_memory()`, `arch_zone_limits_init()`, `paging_init()`, `arch_mm_preinit()`, `free_initmem()`, `devmem_is_allowed()`, `execmem_arch_setup()`.
- Dependencies/integration: coordinates with memblock, hotplug `create_section_mapping()/remove_section_mapping()` hooks, KASAN late init, SWIOTLB, CMA reservations, ftrace, and vmalloc/module regions.
- Risks: linear mapping hotplug is serialized by `linear_mapping_mutex`; partial failures must unwind both direct-map and `__add_pages()` state. Execmem ranges are architecture-specific and branch-distance-sensitive.
- Study notes: this is the post-bootstrap integration layer where arch-specific MM capabilities are exposed to generic Linux MM.

## `sources/bpf-next/arch/powerpc/mm/mmu_context.c`
- Purpose: common `switch_mm_irqs_off()` implementation and small per-arch PGD tracking helpers.
- Important symbols/config: `switch_mm_irqs_off()`, `switch_mm_pgdir()` variants, `arch_exit_mmap()` for non-Book3S64.
- Dependencies/integration: updates `mm_cpumask`, `active_cpus`, membarrier ordering, Altivec stream stop, and dispatches to arch-specific `switch_mmu_context()`.
- Risks: the `smp_mb()` ordering between cpumask publication and TLB/page-table visibility is critical for radix/hash shootdown correctness.
- Study notes: compact but important concurrency file; the long barrier comment is the key design note.

## `sources/bpf-next/arch/powerpc/mm/mmu_decl.h`
- Purpose: shared declarations/macros for PowerPC MM implementation files.
- Important symbols/config: TLB invalidation helpers for nohash MMUs, early MMU init prototypes, mapping helpers like `mapin_ram()`, memory globals, hotplug mapping hooks, and misc arch-specific declarations.
- Dependencies/integration: central include point tying together 32-bit, Book3E, Book3S, 8xx, and nohash implementations.
- Risks: many declarations are config-conditional aliases/inlines; mismatched build config expectations can silently select stub behavior.
- Study notes: use this as the index of cross-file MM entry points rather than as logic-bearing code.

## `sources/bpf-next/arch/powerpc/mm/nohash/44x.c`
- Purpose: MMU/TLB initialization for nohash 44x/47x Book E processors, especially bolted 256MB mappings covering lowmem.
- Important symbols/config: `ppc44x_pin_tlb()`, `ppc47x_pin_tlb()`, `MMU_init_hw()`, `mmu_mapin_ram()`, `setup_initial_memory_limit()`, `mmu_init_secondary()`. Globals `tlb_44x_hwater`, `tlb_47x_boltmap`.
- Dependencies/integration: uses CPU-specific SPR/TLB encodings, early lowmem sizing, instruction patching for TLB miss handlers, and SMP secondary CPU bring-up.
- Risks: this code runs very early, sometimes with only partial mappings and temporary stacks. Watermark/bolted-slot bookkeeping must match assembly miss handlers.
- Study notes: the 44x and 47x paths are similar in goal but materially different in hardware programming model; read them separately rather than assuming one abstraction.
