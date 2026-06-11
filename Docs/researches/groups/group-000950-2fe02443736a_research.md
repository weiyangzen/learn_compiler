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

## `sources/bpf-next/arch/x86/mm/pf_in.c`
Purpose: decodes a small subset of x86 instructions for the fault-injection / mmiotrace harness, classifying MMIO faulting instructions and extracting operand widths and values.

Important symbols/configuration:
- Opcode tables by architecture: `reg_rop`, `reg_wop`, `imm_wop`, width tables `rw8/rw32`, `mw8/mw16/mw32/mw64`.
- `struct prefix_bits`: tracks operand-size override, REX presence, and selected REX bits.
- `skip_prefix()`: consumes legacy prefixes and, on AMD64 builds, REX state.
- `get_ins_type()`: classifies instruction into `REG_READ`, `REG_WRITE`, `IMM_WRITE`, or `OTHERS`.
- Width/value extraction:
  - `get_ins_reg_width()`
  - `get_ins_mem_width()`
  - `get_ins_reg_val()`
  - `get_ins_imm_val()`
- Register mapping helpers: `get_reg_w8()`, `get_reg_w32()`.

Dependencies:
- `struct pt_regs` layout from `<linux/ptrace.h>`.
- Local API contract from `pf_in.h`.
- Architecture conditionals `__i386__` / `__amd64__`.

Integration role:
- Feeds higher-level MMIO tracing/fault logic with decoded access type, width, and source value for a narrow set of load/store encodings.

Risks:
- Decoder is intentionally incomplete; unknown opcodes log errors and return zero.
- Uses raw instruction-pointer dereferences and direct casts like `*(unsigned short *)addr`, so correctness assumes accessible instruction bytes and acceptable alignment semantics.
- ModRM/immediate parsing is partial; complex addressing/SIB cases are not visibly handled here.

Study notes:
- This is not a general x86 decoder. Treat it as a whitelist-based parser for mmiotrace-relevant instructions only.
- The architecture split mostly affects prefix handling and 64-bit register/operand width rules.

## `sources/bpf-next/arch/x86/mm/pf_in.h`
Purpose: small public interface for the page-fault/MMIO instruction decoder in `pf_in.c`.

Important symbols/configuration:
- `enum reason_type`: semantic categories `NOT_ME`, `NOTHING`, `REG_READ`, `REG_WRITE`, `IMM_WRITE`, `OTHERS`.
- Function declarations:
  - `get_ins_type()`
  - `get_ins_mem_width()`
  - `get_ins_reg_val()`
  - `get_ins_imm_val()`

Dependencies:
- Consumers must provide `struct pt_regs` when calling `get_ins_reg_val()`.

Integration role:
- Minimal ABI between the decoder and tracing/fault-injection code.

Risks:
- Header exposes only part of behavior; callers need to understand that unsupported instructions degrade to `OTHERS`/zero values.

Study notes:
- Semantics are narrow and tied to the opcode tables in `pf_in.c`; header alone is not enough to infer coverage.

## `sources/bpf-next/arch/x86/mm/pgprot.c`
Purpose: builds x86 `pgprot_t` values for VMAs from Linux `vm_flags`, including SME/SEV encryption and pkey bits.

Important symbols/configuration:
- `protection_map[16] __ro_after_init`: base mapping from `VM_READ/WRITE/EXEC/SHARED` combinations to x86 page protections.
- `add_encrypt_protection_map()`: post-boot rewrite to encrypt all base entries.
- `vm_get_page_prot(vm_flags_t)`: main exported translation routine.
- `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`: injects `_PAGE_PKEY_BIT{0..3}` from `VM_PKEY_BIT{0..3}`.

Dependencies:
- x86 page-protection constants/macros from `<asm/pgtable.h>`.
- memory-encryption helpers `pgprot_encrypted()` and `__sme_set()`.
- `__supported_pte_mask` sanitization for present entries.

Integration role:
- Central arch hook used when Linux creates or modifies user VMAs and needs the architecture-specific PTE protection template.

Risks:
- Relies on the low 4 permission bits of `vm_flags` matching the 16-entry table indexing.
- Encryption is layered twice: table rewrite and `__sme_set(val)`, so readers should distinguish “default encrypted mappings” from “SME bit enforcement”.

Study notes:
- The function is compact; the important part is the ordering: base map -> pkeys -> SME -> supported-bit mask.

## `sources/bpf-next/arch/x86/mm/pgtable.c`
Purpose: generic x86 page-table allocation/free helpers plus architecture-specific page-table behaviors for access-bit updates, fixmaps, huge kernel mappings, and shadow-stack-aware write enabling.

Important symbols/configuration:
- Allocation/free wrappers: `pte_alloc_one()`, `___pte_free_tlb()`, `___pmd_free_tlb()`, `___pud_free_tlb()`, `___p4d_free_tlb()`.
- `physical_mask` export under `CONFIG_DYNAMIC_PHYSICAL_MASK`.
- PGD tracking:
  - `pgd_ctor()`, `pgd_dtor()`
  - `pgd_list_add()/del()`
  - `pgd_page_get_mm()`
- PAE-specific preallocation:
  - `PREALLOCATED_PMDS`, `PREALLOCATED_USER_PMDS`
  - `preallocate_pmds()`, `pgd_prepopulate_pmd()`, `pgd_prepopulate_user_pmd()`, `pgd_mop_up_pmds()`
- Top-level lifecycle: `pgd_alloc()`, `pgd_free()`.
- Access/young helpers:
  - `ptep_set_access_flags()`
  - `pmdp_set_access_flags()`, `pudp_set_access_flags()`
  - `ptep_test_and_clear_young()`, `pmdp_test_and_clear_young()`, `pudp_test_and_clear_young()`
  - `ptep_clear_flush_young()` and THP variants.
- Fixmap helpers: `reserve_top_address()`, `__native_set_fixmap()`, `native_set_fixmap()`.
- Huge-vmap support under `CONFIG_HAVE_ARCH_HUGE_VMAP`:
  - `pud_set_huge()`, `pmd_set_huge()`
  - `pud_clear_huge()`, `pmd_clear_huge()`
  - freeing helpers `pud_free_pmd_page()`, `pmd_free_pte_page()`
- Shadow stack aware write helpers: `pte_mkwrite()`, `pmd_mkwrite()`, `arch_check_zapped_*()`.

Dependencies:
- paravirt allocation/release hooks.
- `pgd_list` / `pgd_lock` shared with CPA code.
- MTRR uniformity checks for huge kernel mappings.
- PTI conditional paths in preallocated user PMDs.

Integration role:
- Bridges generic MM code and x86-specific top-level page-table construction, destruction, and specialized kernel mapping operations.

Risks:
- PAE handling is special and easy to misread: top-level updates require flushes and preallocation differs from non-PAE.
- Huge-vmap setup is conservative because MTRRs can override PAT at 4K granularity.
- Some functions assume TLBs were already flushed before freeing page-table pages.

Study notes:
- `pgd_alloc()` is the key control path for new address spaces.
- Cross-check with `set_memory.c` for shared `pgd_list` semantics and with PTI code for user shadow tables.

## `sources/bpf-next/arch/x86/mm/pgtable_32.c`
Purpose: 32-bit x86 helpers for setting kernel PTEs in the swapper page tables and parsing early boot virtual-address-space sizing options.

Important symbols/configuration:
- `set_pte_vaddr()`: walks kernel page tables from `swapper_pg_dir`, installs or clears a PTE, and flushes one kernel TLB entry.
- Globals:
  - `__VMALLOC_RESERVE` default `128 << 20`
  - `__FIXADDR_TOP` default `0xfffff000`
- Early params:
  - `parse_vmalloc()` for `vmalloc=`
  - `parse_reservetop()` for `reservetop=`

Dependencies:
- 32-bit swapper page tables and TLB helpers.
- `reserve_top_address()` and `early_ioremap_init()`.

Integration role:
- Supports early boot address-space layout on 32-bit kernels and provides the primitive used by fixmap setup.

Risks:
- `set_pte_vaddr()` BUGs if any intermediate level is absent; it assumes static kernel page tables already exist.
- `vmalloc=` parsing adds `VMALLOC_OFFSET`, so the effective reserve is not the raw argument value.

Study notes:
- Small file; main relevance is boot-time virtual layout plumbing, not runtime MM policy.

## `sources/bpf-next/arch/x86/mm/physaddr.c`
Purpose: arch-specific virtual-to-physical validation and, under debug config, conversion helpers for x86 32-bit and 64-bit kernels.

Important symbols/configuration:
- 64-bit:
  - `__phys_addr()` under `CONFIG_DEBUG_VIRTUAL`
  - `__virt_addr_valid()`
  - distinguishes high kernel mapping (`__START_KERNEL_map`) from direct map.
- 32-bit:
  - `__phys_addr()` under `CONFIG_DEBUG_VIRTUAL`
  - `__virt_addr_valid()`
  - rejects vmalloc and fixmap regions.
- Exports both `__phys_addr` and `__virt_addr_valid`.

Dependencies:
- globals/macros like `phys_base`, `KERNEL_IMAGE_SIZE`, `PAGE_OFFSET`, `FIXADDR_START`, `max_low_pfn`, `is_vmalloc_addr()`, `slow_virt_to_phys()`.

Integration role:
- Safety/validation layer underneath `__pa()`/`virt_addr_valid()` style checks, especially in debug builds.

Risks:
- 64-bit arithmetic uses carry-style comparisons (`x > y`) to distinguish mapping regions; easy to misread.
- 32-bit debug path calls `slow_virt_to_phys()` for cross-checking, so it is correctness-oriented rather than cheap.

Study notes:
- Read alongside `physaddr.h`; header validates physical width, this file validates virtual-region provenance.

## `sources/bpf-next/arch/x86/mm/physaddr.h`
Purpose: tiny inline helper validating whether a physical address fits within CPU physical-address width.

Important symbols/configuration:
- `phys_addr_valid(resource_size_t addr)`:
  - on `CONFIG_PHYS_ADDR_T_64BIT`, rejects addresses above `boot_cpu_data.x86_phys_bits`
  - otherwise always returns true

Dependencies:
- `boot_cpu_data` from `<asm/processor.h>`.

Integration role:
- Fast arch predicate reused by virtual/physical translation code.

Risks:
- Only checks bit width, not actual RAM/resource presence.

Study notes:
- This is width validation, not ownership or memblock validation.

## `sources/bpf-next/arch/x86/mm/pkeys.c`
Purpose: x86 Memory Protection Keys management for execute-only mappings, default PKRU state, and debugfs/cmdline control of initial PKRU.

Important symbols/configuration:
- `__execute_only_pkey(struct mm_struct *mm)`: lazily allocates/installs an execute-only pkey and updates PKRU to disable data access.
- `__arch_override_mprotect_pkey()`: arch policy hook for plain `mprotect`, auto-selecting execute-only pkey or reverting to default pkey.
- `init_pkru_value`: initial exec-time PKRU mask, default-denying pkeys 1..15.
- Debugfs file `init_pkru` with `init_pkru_read_file()` / `init_pkru_write_file()`.
- Boot parameter `init_pkru=` via `setup_init_pkru()`.

Dependencies:
- pkey allocation/accounting helpers: `mm_pkey_alloc()`, `mm_set_pkey_free()`, `vma_pkey()`.
- PKRU helpers: `read_pkru()`, `arch_set_user_pkey_access()`, `__pkru_allows_read()`.
- `CONFIG_X86_FEATURE_OSPKE` gate for exposing debugfs control.

Integration role:
- Implements arch-specific pkey policy layered under generic mmap/mprotect behavior.

Risks:
- Execute-only support can silently fall back by returning `-1` if pkey allocation or PKRU programming fails.
- Debugfs writer blocks “insane” values only for pkey 0 access-disable bits; other disruptive PKRU combinations remain allowed.

Study notes:
- The distinction between “mapping has execute-only pkey” and “PKRU currently denies access for that pkey” matters; both are managed here.

## `sources/bpf-next/arch/x86/mm/pti.c`
Purpose: Kernel Page Table Isolation (PTI/KPTI) boot-time enablement and shadow user-page-table cloning for kernel entry text, shared areas, vsyscall, and optional kernel image text.

Important symbols/configuration:
- PTI mode state: `PTI_AUTO`, `PTI_FORCE_OFF`, `PTI_FORCE_ON`.
- Boot parsing:
  - `pti=` via `pti_parse_cmdline()`
  - `nopti` via `pti_parse_cmdline_nopti()`
- Boot decision: `pti_check_boottime_disable()`, which disables PTI for Xen PV or if attack vector is already mitigated.
- Shadow-table helpers:
  - `__pti_set_user_pgtbl()`
  - `pti_user_pagetable_walk_p4d/pmd/pte()`
- Cloning:
  - `pti_clone_pgtable()`
  - `pti_clone_p4d()`
  - `pti_clone_user_shared()`
  - `pti_clone_entry_text()`
  - `pti_clone_kernel_text()`
- Setup/finalization:
  - `pti_init()`
  - `pti_finalize()`
- Related helpers: `pti_setup_vsyscall()`, `pti_setup_espfix64()`, `pti_set_kernel_image_nonglobal()`.

Dependencies:
- CPU bug/feature detection: meltdown, PCID, PGE, INVLPGB, FRED.
- Existing kernel page tables via `lookup_address()` and `set_memory_*()` APIs.
- User shadow PGD helpers like `kernel_to_user_pgdp()` and `pgdp_maps_userspace()`.

Integration role:
- Critical mitigation layer separating user and kernel mappings while selectively sharing entry code and safe support regions.

Risks:
- Shadow user tables do not automatically mirror arbitrary later kernel PGD additions; comments explicitly warn about this.
- Late text cloning handles split-vs-large PMD transitions; wrong ordering could expose stale permissions.
- Global-kernel-image mapping tradeoff is policy-heavy and depends on PCID/K8/RANDSTRUCT conditions.

Study notes:
- `pti_init()` sets the early baseline; `pti_finalize()` re-clones after `free_initmem()` and `mark_readonly()`.
- `__pti_set_user_pgtbl()` is the key rule for making kernel PGD entries visible to user CR3 while forcing NX in kernel copies of user mappings.

## `sources/bpf-next/arch/x86/mm/srat.c`
Purpose: ACPI SRAT-based NUMA topology initialization for x86, mapping SRAT CPU affinity entries to NUMA nodes.

Important symbols/configuration:
- `acpi_numa_x2apic_affinity_init()`: handles `acpi_srat_x2apic_cpu_affinity`.
- `acpi_numa_processor_affinity_init()`: handles legacy LAPIC/SAPIC CPU affinity entries.
- `x86_acpi_numa_init()`: wrapper around `acpi_numa_init()` that returns `-EINVAL` if SRAT is disabled.

Dependencies:
- ACPI SRAT parsing infrastructure, node mapping helpers, APIC ID validation, UV system type logic.
- Node bitmaps `numa_nodes_parsed` and `numa_phys_nodes_parsed`.

Integration role:
- Early NUMA discovery path establishing CPU-to-node associations from firmware tables.

Risks:
- Strict structure-length checks reject malformed SRAT entries.
- APIC IDs beyond `MAX_LOCAL_APIC` are skipped rather than truncated.
- Proximity domain handling differs by SRAT revision for legacy CPU affinity entries.

Study notes:
- Memory affinity handling is not in this file; this file covers CPU affinity callbacks and the top-level init wrapper only.

## `sources/bpf-next/arch/x86/mm/testmmiotrace.c`
Purpose: dangerous self-test module for `mmiotrace`, exercising MMIO read/write tracing plus repeated `ioremap()`/`iounmap()` churn.

Important symbols/configuration:
- Module params:
  - `mmio_address` (`module_param_hw(..., iomem, ...)`)
  - `read_far`
- Test helpers:
  - `do_write_test()`
  - `do_read_test()`
  - `do_read_far_test()`
  - `do_test()`
  - `do_test_bulk_ioremapping()`
- Module lifecycle: `init()` and `cleanup()`.

Dependencies:
- MMIO APIs `ioremap/iounmap/ioread*/iowrite*`.
- `mmiotrace_printk()` logging.
- lockdown policy via `security_locked_down(LOCKDOWN_MMIOTRACE)`.

Integration role:
- Optional test module validating mmiotrace behavior and past deferred-free bugs around repeated ioremap reuse.

Risks:
- Intentionally writes “rubbish” into PCI/MMIO space; unsafe unless operator fully controls target region.
- `read_far` can expand mapping size from 16 KiB to 8 MiB.
- No guardrails beyond lockdown and required `mmio_address`.

Study notes:
- Useful mostly as a usage pattern and stress harness, not as a reusable library component.

## `sources/bpf-next/arch/x86/mm/tlb.c`
Purpose: x86 TLB management core, including local/remote flushes, PCID/ASID handling, PTI-aware CR3 construction, global-ASID optimization, broadcast invalidation, speculative-execution mitigations on mm switch, and temporary-mm switching.

Important symbols/configuration:
- PCID/ASID model:
  - `kern_pcid()`, `user_pcid()`
  - `build_cr3()`, `build_cr3_noflush()`
  - `struct new_asid`, `choose_new_asid()`
  - per-CPU `cpu_tlbstate*`
- Global ASID machinery:
  - `global_asid_lock`, `allocate_global_asid()`, `use_global_asid()`
  - `mm_free_global_asid()`, `consider_global_asid()`
  - `broadcast_tlb_flush()`, `finish_asid_transition()`
- Context switching:
  - `leave_mm()`
  - `switch_mm()`
  - `switch_mm_irqs_off()`
  - `initialize_tlbstate_and_flush()`
- Speculation mitigations:
  - `cond_mitigation()`
  - IBPB and L1D-flush handling via mangled `last_user_mm_spec`
- Flush paths:
  - `flush_tlb_mm_range()`
  - `flush_tlb_multi()` / `native_flush_tlb_multi()`
  - `flush_tlb_all()`
  - `flush_tlb_kernel_range()`
  - `flush_tlb_one_kernel()`, `flush_tlb_one_user()`
  - low-level `native_flush_tlb_{local,global,one_user}`
- Temporary-mm API:
  - `use_temporary_mm()`
  - `unuse_temporary_mm()`
- Debugfs tuning: `tlb_single_page_flush_ceiling`.

Dependencies:
- Hardware features: PCID, PTI, INVPCID, INVLPGB, PGE, LAM, SMT state.
- MM context fields: `ctx_id`, `tlb_gen`, `global_asid`, cpumasks.
- mmu notifier integration and tracing/accounting hooks.

Integration role:
- Central runtime synchronization layer between page-table updates and actual CPU translation caches across CPUs and address spaces.

Risks:
- Extremely subtle memory-ordering and concurrency assumptions; comments document required barriers with `switch_mm()` and shootdown.
- Lazy-TLB, PTI, global ASIDs, and temporary mms interact; misuse outside expected contexts can leave stale or unsafe translations.
- Some APIs require preemption/IRQs disabled and rely on callers honoring that.

Study notes:
- Read in this order: CR3/PCID helpers -> ASID selection -> `switch_mm_irqs_off()` -> `flush_tlb_func()` -> `flush_tlb_mm_range()`.
- Distinguish three flush domains: current mm, kernel-only mappings, and broadcast/global-ASID invalidation.

## `sources/bpf-next/arch/x86/net/Makefile`
Purpose: arch-specific build selection for x86 BPF JIT objects.

Important symbols/configuration:
- On `CONFIG_X86_32=y`: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp32.o`
- Otherwise: `obj-$(CONFIG_BPF_JIT) += bpf_jit_comp.o bpf_timed_may_goto.o`

Dependencies:
- Kbuild config symbols `CONFIG_X86_32` and `CONFIG_BPF_JIT`.

Integration role:
- Decides which x86 BPF JIT backend objects participate in the build.

Risks:
- `bpf_timed_may_goto.o` is only built on non-32-bit configurations per this file; any shared assumptions must respect that split.

Study notes:
- This is pure build plumbing; useful when tracing why a JIT object is or is not present in a given kernel configuration.
