# Research: sources/bpf-next/arch/x86/mm/pat/set_memory.c

Source group: `group-000950-2fe02443736a`
Grouped report: `Docs/researches/groups/group-000950-2fe02443736a_research.md`

## `sources/bpf-next/arch/x86/mm/pat/set_memory.c`
Purpose: x86 change-page-attribute (CPA) engine for kernel mappings. It updates PTE/PMD/PUD protections, cacheability, present/global/NX/RW bits, memory-encryption bits, and associated alias mappings while coordinating TLB/cache flushing.

Important symbols/configuration:
- `struct cpa_data`: per-operation state (`vaddr`, `pgd`, `mask_set`, `mask_clr`, `numpages`, `pfn`, flags like `force_split`, `force_flush_all`).
- Flags: `CPA_FLUSHTLB`, `CPA_ARRAY`, `CPA_PAGES_ARRAY`, `CPA_NO_CHECK_ALIAS`, `CPA_COLLAPSE`.
- Locking: `cpa_lock` serializes attribute changes around large-page splitting; `pgd_lock` protects global kernel page-table structures and direct-map counters.
- Static protection helpers: `protect_pci_bios()`, `protect_rodata()`, `protect_kernel_text()`, `protect_kernel_text_ro()`, combined by `static_protections()`.
- W^X detection: `verify_rwx()` warns on writable+executable transitions on 64-bit NX-capable systems.
- Lookup / translation helpers: `lookup_address*()`, `lookup_pmd_address()`, `slow_virt_to_phys()`.
- Large-page management: `should_split_large_page()`, `split_large_page()`, `collapse_large_pages()`, `collapse_pmd_page()`, `collapse_pud_page()`.
- Public APIs: `set_memory_{uc,wc,wt,wb,x,nx,ro,rox,rw,np,p,4k,global,nonglobal}`, `set_memory_{encrypted,decrypted}`, page-array variants, direct-map valid/invalid helpers, early alternate-PGD mapping helpers.
- Debug/config hooks:
  - `CONFIG_PROC_FS`: direct-map page-size accounting via `arch_report_meminfo()`.
  - `CONFIG_X86_CPA_STATISTICS`: debugfs `cpa_stats`.
  - `CONFIG_CPA_DEBUG`: includes `cpa-test.c`.
  - `CONFIG_DEBUG_PAGEALLOC`: `__kernel_map_pages()` path.

Dependencies:
- x86 page-table primitives and flags (`_PAGE_*`, `pgprot_*`, `set_pte_atomic`, `flush_tlb_*`).
- memtype tracking via `memtype_reserve()` / `memtype_free()`.
- hypervisor/guest memory-encryption callbacks through `x86_platform.guest.*`.
- alias-related VM helpers `kmap_flush_unused()` and `vm_unmap_aliases()`.

Integration role:
- Core backend for `asm/set_memory.h` APIs used by text patching, ioremap/cache-mode changes, direct-map hardening, EFI alternate page tables, PMEM cache invalidation, and confidential-computing shared/private conversion.

Risks:
- Highly concurrency-sensitive: races between splitting/collapsing huge mappings and remote stale TLBs are explicitly handled, but bugs here are catastrophic.
- Alias handling is subtle: direct map and high kernel map must be updated consistently or permissions diverge.
- Static protection enforcement can silently override requested permissions for text/rodata/BIOS ranges.
- `set_memory_np_noalias()` and direct-map helpers intentionally skip alias checks; misuse can create mismatched mappings.

Study notes:
- Read `__change_page_attr()` and `__change_page_attr_set_clr()` first; they are the main execution path.
- Then follow large-page fast path vs split path, then `cpa_process_alias()`, then flush behavior in `cpa_flush()`.
- Encryption conversion path (`__set_memory_enc_pgtable()`) is a distinct sub-workflow with extra pre/post hypervisor callbacks.
