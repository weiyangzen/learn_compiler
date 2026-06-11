## `sources/bpf-next/arch/x86/mm/init_32.c`
- Purpose: 32-bit x86 MM early init and page-table construction for lowmem/highmem kernels; handles direct mapping setup, fixmap/pkmap page-table population, highmem sizing, low/high PFN discovery, and final text/rodata protection.
- Important symbols/config: `one_md_table_init()`, `one_page_table_init()`, `page_table_range_init()`, `kernel_physical_mapping_init()` (two-pass mapping to obey Intel TLB guidance), `sync_initial_page_table()`, `native_pagetable_init()`, `parse_highmem()`, `find_low_pfn_range()`, `mark_rodata_ro()`, `mark_nxdata_nx()`. Behavior changes heavily under `CONFIG_X86_PAE` and `CONFIG_HIGHMEM`.
- Dependencies/integration/risks/study notes: depends on low-page allocators from `mm_internal.h`, global boot tables like `swapper_pg_dir`, and x86 CPA/set_memory APIs. Risk areas are subtle PAE vs folded-level handling, kmap/fixmap nonlinear PTE relocation, and highmem boot-arg trimming. Study the mapping two-pass, then the highmem sizing path, then the late RO/NX hardening path.

## `sources/bpf-next/arch/x86/mm/init_64.c`
- Purpose: 64-bit x86 page-table population, direct-map creation/modification, vmemmap population/removal, hotplug page-table teardown, global kernel mapping synchronization, and late read-only/NX hardening.
- Important symbols/config: macro wrappers `DEFINE_POPULATE`/`DEFINE_ENTRY`, `sync_global_pgds_*()`, `set_pte_vaddr*()`, `__init_extra_mapping()`, `cleanup_highmap()`, `phys_pte_init()/phys_pmd_init()/phys_pud_init()/phys_p4d_init()`, `kernel_physical_mapping_init()/change()`, hotplug removers like `remove_pagetable()`, and `preallocate_vmalloc_pages()`. Key config branches: 4-level vs 5-level paging, `CONFIG_MEMORY_HOTPLUG`, hugepage CPU features.
- Dependencies/integration/risks/study notes: integrates with `init_mm`, page-count accounting, E820 typing, vmemmap helpers, `/proc/kcore`, and hotplug add/remove flows. Main risk is safe reuse/splitting of existing huge mappings without violating TLB attribute/page-size rules; another is syncing top-level kernel entries into every process PGD. Study from `__kernel_physical_mapping_init()` outward, then the hotplug remove path.

## `sources/bpf-next/arch/x86/mm/iomap_32.c`
- Purpose: 32-bit helpers for IO mappings with write-combine support and temporary local PFN mappings.
- Important symbols/config: `is_io_mapping_possible()` blocks >4G mappings on non-PAE 32-bit with 64-bit `phys_addr_t`; `iomap_create_wc()` reserves PAT/memtype state and produces filtered PTE protections; `__iomap_local_pfn_prot()` normalizes non-PAT cache requests to UC-.
- Dependencies/integration/risks/study notes: depends on PAT/memtype reservation (`memtype_reserve_io()`, `__default_kernel_pte_mask`) and local kmap machinery. Main risk is cache-mode mismatch on PAT-disabled systems and silently impossible high-address mappings on non-PAE builds.

## `sources/bpf-next/arch/x86/mm/ioremap.c`
- Purpose: core x86 ioremap/iounmap implementation, including memtype reservation, encryption-aware MMIO mapping, early fixmap-backed ioremap, and `/dev/mem` helper remaps.
- Important symbols/config: `__ioremap_caller()` is the main path; it validates ranges, rejects live RAM, aligns mappings, reserves memtype, selects encrypted/decrypted `PAGE_KERNEL_IO` protections, allocates a `vm_struct`, and installs mappings with `ioremap_page_range()`. Also defines `ioremap*()` variants, `iounmap()`, early helpers `early_ioremap_init()`/`__early_set_fixmap()`, and AMD memory-encryption-specific `early_memremap_*()` and policy callbacks under `CONFIG_AMD_MEM_ENCRYPT`.
- Dependencies/integration/risks/study notes: integrates with PAT (`memtype_reserve*`), vmalloc space, EFI memory typing, SEV/TDX/private-MMIO policy, mmiotrace hooks, KMSAN, and fixmap boot mappings. Main risks are attribute conflicts between direct map and ioremap aliases, mistaken RAM remaps, and encryption-policy bugs for setup/EFI/persistent memory. Study `__ioremap_check_mem()` before `__ioremap_caller()`.

## `sources/bpf-next/arch/x86/mm/kasan_init_64.c`
- Purpose: early 64-bit KASAN shadow setup, including early shared shadow tables, transition to fully populated shadow mappings, and special handling for vmalloc and CPU entry area.
- Important symbols/config: `early_alloc()`, recursive `kasan_populate_pgd/p4d/pud/pmd()`, `kasan_early_init()`, `kasan_init()`, `clear_pgds()`, and shallow population helpers for `CONFIG_KASAN_VMALLOC`. It opportunistically uses huge PUD/PMD mappings when CPU features allow.
- Dependencies/integration/risks/study notes: depends on memblock, early page tables (`early_top_pgt`, `init_top_pgt`), E820-derived `pfn_mapped[]`, NUMA node lookup for shadow allocation locality, and generic KASAN init. Risk areas are 4-level/5-level overlap at `KASAN_SHADOW_END`, preserving unrelated mappings in the last PGD, and ensuring early shadow becomes RO after the switch. Study the comments in `kasan_init()` closely; they explain the address-space collision strategy.

## `sources/bpf-next/arch/x86/mm/kaslr.c`
- Purpose: x86_64 virtual-address randomization of major kernel memory regions: direct map, vmalloc, and vmemmap.
- Important symbols/config: `kaslr_regions[]` describes region order; `kernel_randomize_memory()` sizes each region in TB units, computes remaining entropy between `vaddr_start` and `CPU_ENTRY_AREA_BASE`, randomizes each base with PUD alignment, and updates `direct_map_physmem_end`. `init_trampoline_kaslr()` builds a low-memory trampoline mapping compatible with the randomized direct map.
- Dependencies/integration/risks/study notes: depends on global layout variables like `page_offset_base`, `vmalloc_base`, `vmemmap_base`, `max_pfn`, and paging-mode selection. Risk is tight coupling to layout constants and to `CONFIG_ZONE_DEVICE`, which can force the direct map to retain full physical reach and reduce entropy.

## `sources/bpf-next/arch/x86/mm/kmmio.c`
- Purpose: low-level MMIO probing engine that traps accesses by clearing present bits on mapped MMIO pages and single-stepping faulting instructions.
- Important symbols/config: `struct kmmio_fault_page`, per-CPU `kmmio_context`, `arm_kmmio_fault_page()/disarm_kmmio_fault_page()`, `kmmio_handler()` on page fault, `post_kmmio_handler()` on debug trap, and RCU-based delayed teardown in `unregister_kmmio_probe()`.
- Dependencies/integration/risks/study notes: depends on `lookup_address()` page-table introspection, per-CPU state, die notifier registration, and consumers such as `mmiotrace`. Risks are inherent race windows while a page is temporarily re-armed/disarmed, recursive hits on the same CPU, and mixed 2M/4K handling only for levels explicitly supported.

## `sources/bpf-next/arch/x86/mm/kmsan_shadow.c`
- Purpose: x86-specific KMSAN metadata backing for CPU entry area addresses, which lack normal `struct page` coverage.
- Important symbols/config: defines per-CPU `cpu_entry_area_shadow` and `cpu_entry_area_origin`, both sized to `CPU_ENTRY_AREA_SIZE`.
- Dependencies/integration/risks/study notes: integration is via `arch_kmsan_get_meta_or_null()` elsewhere mapping CEA addresses into these arrays. This file is intentionally minimal; the main study point is why CPU entry area needs a separate shadow/origin backing path.

## `sources/bpf-next/arch/x86/mm/maccess.c`
- Purpose: policy check for `copy_from_kernel_nofault()` source addresses.
- Important symbols/config: on x86_64, `copy_from_kernel_nofault_allowed()` rejects userspace and vsyscall addresses, permits everything before `x86_virt_bits` is initialized, then requires canonical addresses; 32-bit only checks `>= TASK_SIZE_MAX`.
- Dependencies/integration/risks/study notes: depends on `boot_cpu_data.x86_virt_bits` and `is_vsyscall_vaddr()`. Risk is early-boot permissiveness by design; later correctness hinges on canonical-address checks matching the active virtual-width.

## `sources/bpf-next/arch/x86/mm/mem_encrypt.c`
- Purpose: common architecture glue for x86 memory-encryption features, especially DMA-policy selection and boot-time SWIOTLB sizing.
- Important symbols/config: `force_dma_unencrypted()` chooses unencrypted DMA for SEV guests or SME-host cases with limited DMA masks; `mem_encrypt_init()` updates SWIOTLB attributes and prints active feature state; `mem_encrypt_setup_arch()` sizes SWIOTLB as a fraction of guest RAM and installs virtio restricted-memory callbacks.
- Dependencies/integration/risks/study notes: depends on `cc_platform_has()` feature bits, `sme_me_mask`, SWIOTLB, virtio restricted-memory hooks, and SNP prep helpers. Risk is performance sensitivity from SWIOTLB sizing and device DMA-mask interpretation.

## `sources/bpf-next/arch/x86/mm/mem_encrypt_amd.c`
- Purpose: AMD SME/SEV/SEV-SNP implementation for early in-place encryption/decryption, C-bit page-table changes, SNP RMP coordination, and platform policy overrides.
- Important symbols/config: early globals `sme_me_mask`, `sev_status`; early copy engine `__sme_early_enc_dec()` with SNP-aware `snp_memcpy()`; bootdata map/unmap helpers; page-level conversion helpers `prepare_pte_enc()`, `set_pte_enc_mask()`, `early_set_memory_{encrypted,decrypted}()`; and `sme_early_init()` platform hook installation.
- Dependencies/integration/risks/study notes: tightly integrates with early remap routines from `ioremap.c`, page-table walkers from `init_64.c`, SNP shared/private state transitions, hypervisor encryption-status notifications, and boot CPU/platform init hooks. Highest-risk logic is ordering: cache flushes, in-place copy, page-table C-bit changes, TLB flushes, and SNP RMP transitions must remain consistent.

## `sources/bpf-next/arch/x86/mm/mem_encrypt_boot.S`
- Purpose: position-independent assembly routine used to encrypt kernel memory in place from a temporary unencrypted work area during very early boot.
- Important symbols/config: `__pi_sme_encrypt_execute` sets up a scratch stack, copies the helper routine into the work area, and calls `__enc_copy`; `__enc_copy` switches to supplied page tables, flushes global TLB state, temporarily rewrites PAT entry 5 to WP, uses `wbinvd`, and copies in chunks up to `PMD_SIZE` through an intermediate buffer.
- Dependencies/integration/risks/study notes: this is coupled to the C-side early SME setup and assumes exact work-area layout and page-table preparation. Risks are architectural: wrong PAT restoration, wrong CR3 context, or wrong buffer sizing would corrupt the kernel while it is being transformed in place.

## `sources/bpf-next/arch/x86/mm/mm_internal.h`
- Purpose: small internal x86-mm header exposing low-page allocators, early ioremap page-table setup, kernel physical mapping APIs, and a few shared globals/hooks.
- Important symbols/config: `alloc_low_pages()/alloc_low_page()`, `early_ioremap_page_table_range_init()`, `kernel_physical_mapping_init()/change()`, `after_bootmem`, `update_cache_mode_entry()`, `tlb_single_page_flush_ceiling`, and optional `x86_numa_init()`.
- Dependencies/integration/risks/study notes: this is the connective tissue between init, PAT, and NUMA code. The main study point is which helpers are early-boot-safe versus post-bootmem-safe.

## `sources/bpf-next/arch/x86/mm/mmap.c`
- Purpose: x86 mmap-layout policy, randomization, hint validation, and physical-range permission helpers.
- Important symbols/config: `task_size_32bit()/64bit()`, `arch_mmap_rnd()`, `mmap_base()` vs `mmap_legacy_base()`, `arch_pick_mmap_layout()`, `get_mmap_base()`, `mmap_address_hint_valid()`, `valid_phys_addr_range()`, and `pfn_modify_allowed()` for L1TF-related `PROT_NONE` restrictions.
- Dependencies/integration/risks/study notes: depends on personality flags, RLIMIT_STACK, compat syscall mode, `DEFAULT_MAP_WINDOW`, and physical-address validation in `physaddr.h`. Risk is subtle 5-level paging behavior: hints that cross the 47-bit boundary are intentionally rejected for non-fixed mappings to preserve old application assumptions.

## `sources/bpf-next/arch/x86/mm/mmio-mod.c`
- Purpose: high-level mmiotrace module built on kmmio; tracks ioremap/iounmap events and logs traced MMIO reads/writes with optional instruction-pointer capture.
- Important symbols/config: per-CPU `trap_reason` and `mmiotrace_rw`, `pre()`/`post()` kmmio callbacks, `mmiotrace_ioremap()`/`mmiotrace_iounmap()`, trace-list management, and enable/disable control with optional CPU hotplug downing for better capture fidelity. Module params: `filter_offset`, `nommiotrace`, `trace_pc`.
- Dependencies/integration/risks/study notes: depends on `kmmio`, instruction decoder helpers from `pf_in.h`, mmiotrace backends, and CPU hotplug. Risk is incomplete tracing on SMP because pages are temporarily re-enabled during single-step; the code explicitly warns and tries to force quasi-uniprocessor mode.

## `sources/bpf-next/arch/x86/mm/numa.c`
- Purpose: common x86 NUMA discovery and fallback initialization for both 32-bit and 64-bit kernels.
- Important symbols/config: early boot param parser `numa_setup()`, APICID/node mapping `__apicid_to_node`, early/permanent CPU-node maps, `setup_node_to_cpumask_map()`, `numa_register_nodes()`, `x86_numa_init()` fallback chain (ACPI, AMD, OF, dummy), and debug/per-CPU helpers under `CONFIG_DEBUG_PER_CPU_MAPS` and `CONFIG_NUMA_EMU`.
- Dependencies/integration/risks/study notes: integrates with memblock NUMA assignment, SRAT/HMAT/OF providers, CPU topology, and node online-state management. Risk is ordering: node online marking and `cpu_to_node` setup happen before some generic subsystems exist, so several comments document temporary online-node hacks.

## `sources/bpf-next/arch/x86/mm/pat/Makefile`
- Purpose: build wiring for PAT-related MM files.
- Important symbols/config: always builds `set_memory.o` and `memtype.o`; adds `memtype_interval.o` only with `CONFIG_X86_PAT`.
- Dependencies/integration/risks/study notes: indicates the interval-tree implementation is PAT-specific, while the higher-level memtype/set_memory logic must also exist for PAT-disabled builds.

## `sources/bpf-next/arch/x86/mm/pat/cpa-test.c`
- Purpose: self-test for change-page-attribute (CPA) code by toggling a software PTE bit on random direct-map pages and verifying large-page splitting/reversion behavior.
- Important symbols/config: `pageattr_test()`, `print_split()`, random test arrays, and three mutation paths: `change_page_attr_set()`, `change_page_attr_set(... array ...)`, and `cpa_set_pages_array()`. Started by `device_initcall(start_pageattr_test)`.
- Dependencies/integration/risks/study notes: depends on direct-map traversal via `lookup_address()`, `max_pfn_mapped`, and CPA APIs. Risk is test intrusiveness and assumptions about large-page layout; it is diagnostic code intended to catch regressions in split/merge accounting and executable-range preservation.

## `sources/bpf-next/arch/x86/mm/pat/memtype.c`
- Purpose: central PAT memtype manager covering PAT enablement, PAT MSR programming policy, RAM/non-RAM cache-type tracking, `/dev/mem`/pfnmap integration, and identity-map cache-attribute synchronization.
- Important symbols/config: `pat_disable()`, `pat_enabled()`, `pat_bp_init()/pat_cpu_init()`, page-flag encodings `_PGMT_*` for RAM-backed pages, `memtype_reserve()/free()`, `memtype_reserve_io()`, `memtype_kernel_map_sync()`, `reserve_pfn_range()`, `pfnmap_track()/untrack()`, and debugfs export of active memtypes.
- Dependencies/integration/risks/study notes: depends on MTRR lookup, E820/RAM walkers, the interval-tree backend in `memtype_interval.c`, `ioremap_change_attr()`, and architecture PAT tables via `update_cache_mode_entry()`. Main risk is alias correctness: conflicting cache types across mappings can corrupt data, so this file is full of conservative checks and RAM/non-RAM split handling.

## `sources/bpf-next/arch/x86/mm/pat/memtype.h`
- Purpose: shared PAT memtype definitions for the interval-tree backend and its callers.
- Important symbols/config: `struct memtype` stores `[start,end)`, subtree max, cache type, and RB node; `cattr_name()` formats cache-mode names; declarations for `memtype_check_insert()`, `memtype_erase()`, `memtype_lookup()`, and `memtype_copy_nth_element()`.
- Dependencies/integration/risks/study notes: `CONFIG_X86_PAT` changes these APIs from real functions to trivial stubs, which is important when reading higher-level call sites.

## `sources/bpf-next/arch/x86/mm/pat/memtype_interval.c`
- Purpose: interval-tree backend for PAT memtype reservations.
- Important symbols/config: `INTERVAL_TREE_DEFINE(...)` generates the tree ops; `memtype_check_conflict()` enforces overlapping reservations all resolve to one cache type; `memtype_check_insert()`, `memtype_erase()`, and `memtype_lookup()` provide the storage API; debug-only `memtype_copy_nth_element()` supports seq-file dumping.
- Dependencies/integration/risks/study notes: consumed by `memtype.c` under `memtype_lock`. Main risk is overlap semantics: multiple overlapping aliases are allowed only when their effective types match, so conflict diagnostics here are directly tied to PAT safety.
