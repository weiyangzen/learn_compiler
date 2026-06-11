## `sources/bpf-next/arch/arm64/mm/hugetlbpage.c`
- Purpose: arm64 HugeTLB backend for huge PTE allocation, lookup, install, access-flag updates, and protection changes across `PUD`, `PMD`, `CONT_PMD`, and `CONT_PTE` mappings. The file encodes the supported hugepage matrix and registers hstates in `hugetlbpage_init()`.
- Important symbols/config: `__hugetlb_valid_size()`, `arch_make_huge_pte()`, `huge_pte_alloc()`, `huge_pte_offset()`, `set_huge_pte_at()`, `huge_ptep_set_access_flags()`, and the BBM helpers `get_clear_contig*()` / `clear_flush()`. `CONFIG_CMA` drives gigantic-page CMA sizing, `CONFIG_ARCH_ENABLE_HUGEPAGE_MIGRATION` gates migration support, and erratum `ARM64_WORKAROUND_2645198` changes prot-modify behavior.
- Dependencies/integration: tightly coupled to generic hugetlb code, arm64 page-table helpers (`__set_ptes_anysz`, `pud_mkhuge`, `pmd_mkcont`, `pte_mkcont`), and TLB flush paths. It is the architecture hook layer the generic hugetlb core calls for mapping lifecycle and permission transitions.
- Risks/study notes: contiguous entries require break-before-make on valid-to-valid updates, so correctness depends on clearing and flushing whole contiguous sets, not individual entries. `find_num_contig()` infers whether the `pte_t *` actually aliases PMD storage, which is subtle and worth tracing with page-table layout macros.

## `sources/bpf-next/arch/arm64/mm/init.c`
- Purpose: early arm64 memory-init path, covering memblock shaping, DMA zone limits, crashkernel reservation, initrd reintroduction, SWIOTLB policy, and execmem module-placement setup. This is the top-level bridge from firmware-discovered RAM to kernel MM state.
- Important symbols/config: `memstart_addr`, `arm64_dma_phys_limit`, `memory_limit`, `arm64_memblock_init()`, `bootmem_init()`, `arch_mm_preinit()`, and `execmem_arch_setup()`. Behavior pivots on `CONFIG_ZONE_DMA`, `CONFIG_ZONE_DMA32`, `CONFIG_CRASH_RESERVE`, `CONFIG_BLK_DEV_INITRD`, `CONFIG_EXECMEM`, `CONFIG_KVM`, and page-size-specific `ARM64_MEMSTART_SHIFT`.
- Dependencies/integration: uses `memblock`, `acpi_iort_dma_get_max_cpu_address()`, `of_dma_get_max_cpu_address()`, NUMA init, KVM hyp reservation, `dma_contiguous_reserve()`, and SWIOTLB. `execmem_arch_setup()` feeds executable-memory placement for modules, kprobes, and BPF through `struct execmem_info`.
- Risks/study notes: the linear-map sizing logic clips RAM and may move `memstart_addr`; understanding failures requires following `vabits_actual`, `_PAGE_OFFSET()`, and `PAGE_END`. The module window logic is relocation-range-sensitive (`128M` direct branch vs `2G` PLT), so it matters for kernel/module/BPF text placement.

## `sources/bpf-next/arch/arm64/mm/ioremap.c`
- Purpose: arm64-specific `ioremap` policy wrapper that rejects RAM mappings, enforces `PHYS_MASK`, and optionally lets a platform hook rewrite `pgprot`.
- Important symbols/config: global `ioremap_prot_hook`, `arm64_ioremap_prot_hook_register()`, `__ioremap_prot()`, `early_ioremap_init()`, and `arch_memremap_can_ram_remap()`.
- Dependencies/integration: delegates actual mapping to `generic_ioremap_prot()`, relies on `pfn_is_map_memory()` from arm64 MM init, and exposes a confidential-computing style hook point before mapping device memory.
- Risks/study notes: the hook is single-registration only and failure is fatal to the mapping attempt. The RAM rejection is explicit and warns once, so any caller expecting remapped system RAM must go through `memremap`/other paths instead.

## `sources/bpf-next/arch/arm64/mm/kasan_init.c`
- Purpose: builds early and final KASAN shadow mappings for arm64 generic/SW_TAGS modes, including temporary shadow tables, shadow population for kernel/linear/vmalloc ranges, and TTBR1 switching during remap.
- Important symbols/config: `kasan_early_init()`, `kasan_init_shadow()`, `kasan_map_populate()`, `kasan_populate_early_vm_area_shadow()`, plus the staged allocators `kasan_alloc_zeroed_page()` / `kasan_alloc_raw_page()`. `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN_VMALLOC`, page-size, and page-table-depth macros all change layout.
- Dependencies/integration: uses memblock allocators before the normal page allocator, arm64 page-table population primitives (`__pgd_populate`, `__pmd_populate`, etc.), `cpu_replace_ttbr1()`, and KASAN shadow constants/macros from the core KASAN implementation.
- Risks/study notes: the root-level alignment logic is subtle because KASAN shadow may share upper-level tables with the linear region on some VA/page-size combinations. The temporary `tmp_pg_dir` switch is there to keep instrumented code executable while the real shadow is being torn down and rebuilt.

## `sources/bpf-next/arch/arm64/mm/mem_encrypt.c`
- Purpose: minimal dispatcher for architecture memory encryption/decryption APIs, leaving platform-specific behavior to registered ops.
- Important symbols/config: `crypt_ops`, `arm64_mem_crypt_ops_register()`, `set_memory_encrypted()`, and `set_memory_decrypted()`.
- Dependencies/integration: depends on `struct arm64_mem_crypt_ops` from `asm/mem_encrypt.h`; other files such as `pageattr.c` provide actual implementations and register them.
- Risks/study notes: unregistered ops are treated as success-no-op, so callers must not assume encryption actually happened unless platform setup registered hooks. Only page-aligned addresses are accepted.

## `sources/bpf-next/arch/arm64/mm/mmap.c`
- Purpose: arm64 VMA protection policy, `/dev/mem` physical-range validation, and dynamic adjustment of protection templates based on CPU features.
- Important symbols/config: `protection_map[]`, `gcs_page_prot`, `adjust_protection_map()`, and `vm_get_page_prot()`. Feature handling covers `ARM64_HAS_EPAN`, `lpa2_is_enabled()`, GCS (`VM_SHADOW_STACK`), MTE (`VM_MTE`), BTI (`VM_ARM64_BTI`), and pkeys (`CONFIG_ARCH_HAS_PKEYS` / `system_supports_poe()`).
- Dependencies/integration: feeds generic mmap/mprotect flows by converting `vm_flags_t` to `pgprot_t`; also cooperates with memblock for `/dev/mem` validation.
- Risks/study notes: `protection_map` is only the base template; later flag fixups add BTI, MTE memory type, and POE bits. The LPA2 path strips `PTE_SHARED` from templates, which materially changes resulting encodings.

## `sources/bpf-next/arch/arm64/mm/mmu.c`
- Purpose: core arm64 kernel page-table construction and mutation machinery: early linear-map creation, idmap/KPTI support, live mapping updates, splitting large mappings, vmemmap/hotplug teardown, and TTBR1 replacement.
- Important symbols/config: `__create_pgd_mapping*()`, `pgattr_change_is_safe()`, `map_mem()`, `split_kernel_leaf_mapping()`, `linear_map_maybe_split_to_ptes()`, `create_idmap()`, `mark_rodata_ro()`, `pud_set_huge()/pmd_set_huge()`, `arch_add_memory()/arch_remove_memory()`, and `__cpu_replace_ttbr1()`. Many branches depend on `CONFIG_UNMAP_KERNEL_AT_EL0`, `CONFIG_KFENCE`, `CONFIG_MEMORY_HOTPLUG`, `CONFIG_MEMORY_HOTREMOVE`, `CONFIG_RANDOMIZE_BASE`, and BBM/BBML2 CPU capabilities.
- Dependencies/integration: central hub for arm64 MM, using memblock, fixmap-based table editing, TLB maintenance, page-table allocators/constructors, stop-machine coordination, and assembly helpers in `proc.S`. `pageattr.c`, KASAN, KPTI, hotplug, ptdump, and kexec/hibernate all rely on its mapping and split semantics.
- Risks/study notes: the live-mapping split paths are the highest-risk area: they must honor break-before-make rules, avoid conflicting TLB entries, and sometimes stop secondary CPUs in the idmap. Study `force_pte_mapping()`, `linear_map_requires_bbml2`, and the hotplug notifier that blocks removals which would split leaf mappings.

## `sources/bpf-next/arch/arm64/mm/mteswap.c`
- Purpose: preserves MTE allocation tags across swap-out/swap-in by storing per-page tag blobs in an `xarray` keyed by swap entry value.
- Important symbols/config: `mte_pages`, `mte_allocate_tag_storage()`, `mte_save_tags()`, `mte_restore_tags()`, `mte_invalidate_tags*()`, `arch_prepare_to_swap()`, and `arch_swap_restore()`.
- Dependencies/integration: uses MTE helpers (`page_mte_tagged`, `mte_save_page_tags`, `try_page_mte_tagging`, `mte_restore_page_tags`) and swap metadata (`page_swap_entry`, `swp_entry_t`). It plugs into swap preparation/restore hooks for folios.
- Risks/study notes: storage lifetime is tied to swap entry keys, so invalidation paths matter to avoid leaks or stale tag restores. Restore is best-effort: if the destination page cannot be tagged, tags are silently not reapplied.

## `sources/bpf-next/arch/arm64/mm/pageattr.c`
- Purpose: runtime permission/validity changes for kernel mappings and selected direct-map pages, including Realm shared/protected state transitions.
- Important symbols/config: `change_memory_common()`, `set_memory_ro/rw/x/nx/valid()`, `set_direct_map_*_noflush()`, `kernel_page_present()`, `rodata_full`, `can_set_direct_map()`, and Realm-facing `realm_register_memory_enc_ops()`. Walk callbacks `pageattr_*_entry()` mutate existing leaf entries only.
- Dependencies/integration: depends on `split_kernel_leaf_mapping()` and lockless kernel page-table walks from `mmu.c`, plus TLB flush helpers and `find_vm_area()` constraints for vmalloc-only updates. The memory-encryption registration path ties into `mem_encrypt.c`.
- Risks/study notes: vmalloc permission changes intentionally reject `VM_ALLOW_HUGE_VMAP` regions to avoid live splitting surprises. Realm transitions deliberately invalidate mappings before calling RSI shared/protected operations, which is critical to avoid stale TLBs or external aborts.

## `sources/bpf-next/arch/arm64/mm/pgd.c`
- Purpose: PGD allocation/free policy, choosing between page allocator and slab cache depending on whether the top-level table consumes exactly one page at runtime.
- Important symbols/config: `pgdir_is_page_size()`, `pgd_alloc()`, `pgd_free()`, and `pgtable_cache_init()`. Behavior changes with dynamic L4/L5 enablement and `CONFIG_ARM64_PA_BITS_52`.
- Dependencies/integration: supports generic MM `mm_struct` creation and relies on low-level `__pgd_alloc/__pgd_free` plus a `kmem_cache` for larger top-level table objects.
- Risks/study notes: runtime folding means the allocation strategy is not purely compile-time. The `PGD_SIZE` alignment requirement for 52-bit PA is architecture-sensitive and enforced with `BUILD_BUG_ON`.

## `sources/bpf-next/arch/arm64/mm/physaddr.c`
- Purpose: debug-checked wrappers for VA<->PA conversions used by external callers.
- Important symbols/config: exported `__virt_to_phys()` and `__phys_addr_symbol()`.
- Dependencies/integration: thin wrappers over `__virt_to_phys_nodebug()` / `__pa_symbol_nodebug()` with address-class validation from arm64 memory layout macros.
- Risks/study notes: `__virt_to_phys()` warns on non-linear addresses, and `__phys_addr_symbol()` is only valid for kernel-image symbols. This file is mainly defensive instrumentation around otherwise raw conversions.

## `sources/bpf-next/arch/arm64/mm/proc.S`
- Purpose: low-level assembly for CPU MMU setup/resume flows, TTBR1 replacement, KPTI page-table rewriting, linear-map split synchronization, and initial `TCR/MAIR/SCTLR` programming.
- Important symbols/config: `cpu_do_suspend`, `cpu_do_resume`, `idmap_cpu_replace_ttbr1`, `idmap_kpti_install_ng_mappings`, `wait_linear_map_split_to_ptes`, and `__cpu_setup`. Configuration and feature branches cover page granule, KASLR, KASAN SW tags, MTE, `ARM64_HAS_TCR2`, LPA2, VA52, hardware AF/DBM/HAFT, and PIE/TCR2 support.
- Dependencies/integration: paired with `mmu.c` for `cpu_replace_ttbr1()`, KPTI stop-machine flows, and linear-map split coordination. It also handles system register save/restore for suspend and programs architectural translation control state before MMU enable.
- Risks/study notes: this is ABI-critical boot/runtime assembly; register conventions and barriers are part of correctness. The KPTI rewrite path temporarily remaps page-table pages and flips entries to `PTE_NG`, so study the ordering around `tlbi`, `dsb`, and `isb`.

## `sources/bpf-next/arch/arm64/mm/ptdump.c`
- Purpose: kernel page-table inspection and W+X/non-UXN auditing with `debugfs` output and internal walkers.
- Important symbols/config: `pte_bits[]`, `kernel_pg_levels[]`, `note_page*()`, `ptdump_walk()`, `ptdump_check_wx()`, and `ptdump_init()`. The static key `arm64_ptdump_lock_key` coordinates with page-table freeing in `mmu.c`.
- Dependencies/integration: uses generic `ptdump_walk_pgd()`, `seq_file`, and address markers covering linear map, KASAN, modules, vmalloc, vmemmap, PCI I/O, and fixmap. `ptdump_check_wx()` is a runtime hardening audit over `init_mm`.
- Risks/study notes: the walker coalesces adjacent regions by protection/level, so decoded output depends on both leaf type and protection bits. The static-key lock protocol matters because other code frees page-table pages concurrently.

## `sources/bpf-next/arch/arm64/mm/ptdump_debugfs.c`
- Purpose: tiny glue layer that exposes ptdump via a read-only `debugfs` file.
- Important symbols/config: `ptdump_show()` and `ptdump_debugfs_register()`, using `DEFINE_SHOW_ATTRIBUTE(ptdump)`.
- Dependencies/integration: calls `ptdump_walk()` with the registered `struct ptdump_info`; this is the user-visible entry point for `kernel_page_tables`.
- Risks/study notes: no policy here beyond wiring; behavior is wholly driven by the `ptdump_info` supplied by `ptdump.c`.

## `sources/bpf-next/arch/arm64/mm/trans_pgd-asm.S`
- Purpose: transient EL2 vector table used during kexec/hibernate transitions when the normal vector table or page tables may be overwritten.
- Important symbols/config: `trans_pgd_stub_vectors`, `el1_sync_vector`, and the handlers for `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, and invalid-vector loops. The `.org` check enforces the `2K` vector-table size contract.
- Dependencies/integration: consumed by `trans_pgd.c`, which copies this stub to safe memory and installs it for EL2-mediated transition flows.
- Risks/study notes: only two HVC operations are expected; everything else returns `HVC_STUB_ERR` or spins in invalid vectors. The vector footprint limit is explicit and build-time checked.

## `sources/bpf-next/arch/arm64/mm/trans_pgd.c`
- Purpose: builds transitional page tables for hibernate restore and kexec, plus one-off identity maps and copied EL2 vectors safe from overwrite during handoff.
- Important symbols/config: `trans_pgd_create_copy()`, recursive copy helpers `copy_p4d/pud/pmd/pte()`, `trans_pgd_idmap_page()`, and `trans_pgd_copy_el2_vectors()`. Leaf entries are rewritten with `*_mkwrite_novma()` and `*_mkvalid_k()` to ensure usable kernel mappings.
- Dependencies/integration: relies on caller-provided `trans_alloc_page` via `struct trans_pgd_info`, current kernel page tables (`pgd_offset_k()`), cache maintenance for copied vectors, and symbols from `trans_pgd-asm.S`.
- Risks/study notes: only the requested VA interval is copied, so callers must choose bounds carefully. `trans_pgd_idmap_page()` manually constructs the TTBR0 hierarchy bottom-up for addresses that may exceed what normal helpers can cover.

## `sources/bpf-next/arch/arm64/net/Makefile`
- Purpose: build manifest for arm64 networking-side objects in this subset.
- Important symbols/config: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_timed_may_goto.o`.
- Dependencies/integration: the entire directory contribution is conditional on `CONFIG_BPF_JIT`; this is the linkage point that pulls in the arm64 BPF JIT and related support object.
- Risks/study notes: no logic here, but it establishes that `bpf_jit.h` belongs to the JIT/compiler path rather than generic networking code.

## `sources/bpf-next/arch/arm64/net/bpf_jit.h`
- Purpose: instruction-construction macro layer for the arm64 BPF JIT, wrapping `aarch64_insn_gen_*` helpers into compact JIT-friendly encoders.
- Important symbols/config: register aliases (`A64_R`, `A64_FP`, `A64_SP`), branch/load-store/atomic/arithmetic/logical/bitfield/system-register macros, plus BTI/PAC/barrier helpers like `A64_BTI_C`, `A64_PACIASP`, `A64_DMB_ISH`, `A64_MRS_TPIDR_EL1`. Almost every macro funnels through `asm/insn.h` generators.
- Dependencies/integration: this header is the code-emission vocabulary for `bpf_jit_comp.o` and related arm64 JIT code, abstracting raw encodings while preserving control over exact instruction forms and variants.
- Risks/study notes: many macros embed AArch64 encoding constraints directly, such as shifted branch immediates and 32/64-bit `sf` variants, so misuse can silently produce invalid or out-of-range instructions. It is worth studying which macros imply acquire/release ordering, contiguous literal offset semantics, and page-protection-sensitive instructions like BTI/PAC.
