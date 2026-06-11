## `sources/bpf-next/arch/s390/mm/dump_pagetables.c`
- Purpose: s390 kernel page-table introspection and W+X validation. It drives the generic `ptdump` walker, formats contiguous protection ranges, and optionally exposes `/sys/kernel/debug/kernel_page_tables`.
- Important symbols: `struct pg_state` carries walk/output state; `note_page*()` collapse entries into ranges; `ptdump_check_wx()` scans `init_mm` for writable+executable mappings; `pt_dump_init()` computes `max_addr`, builds sorted address markers, and registers debugfs.
- Dependencies/config: relies on generic `linux/ptdump.h`, s390 page-bit definitions, `nospec_uses_trampoline()`, `cpu_has_bear()`, `cpu_has_nx()`, and `cpa_mutex`. Extra markers depend on `CONFIG_KFENCE`, `CONFIG_KMSAN`, `CONFIG_KASAN`; user-facing dump depends on `CONFIG_PTDUMP_DEBUGFS`.
- Integration role: debugging/safety glue between architecture page-table formats and generic dump walking; also part of boot-time security posture via W+X checks.
- Risks: `markers` are global heap state built once at init; bad marker ordering would corrupt section boundaries in output. W+X accounting intentionally exempts lowcore page 0/1 cases, so reviewers should preserve that hardware-specific exception logic.
- Study notes: `ptdump_cmp()` is subtle: identical start addresses are ordered by containment so nested areas print correctly. `max_addr` is derived from `kernel_asce` table type, not a fixed constant.

## `sources/bpf-next/arch/s390/mm/extable.c`
- Purpose: s390 exception-table lookup and fixup dispatch for kernel faults, unaligned/user-access recovery, zeropad loads, FPC reset, BPF probe exceptions, and `mvcos` retry handling.
- Important symbols: `s390_search_extables()` searches normal and `amode31` extables; `fixup_exception()` switches on `ex->type`; handlers mutate `regs->psw.addr` and selected GPRs using `FIELD_GET()` over encoded `ex->data`.
- Dependencies/config: depends on generic extable helpers plus s390-specific exception encoding (`asm-extable.h`, `asm/extable.h`) and FPU helper `fpu_sfpc()`.
- Integration role: central recovery path used by page fault and probe machinery; BPF JIT emits `EX_TYPE_BPF` entries consumed here.
- Risks: `ex_handler_zeropad()` dereferences aligned kernel memory derived from fault address; correctness depends on extable emitter guaranteeing safe conditions. `panic("invalid exception table entry")` makes unknown types fatal.
- Study notes: `ex_handler_ua_mvcos()` rewrites the retry length rather than branching elsewhere; the fixup lands on the instruction itself and forces a zero-cc completion path.

## `sources/bpf-next/arch/s390/mm/extmem.c`
- Purpose: z/VM DCSS/external-memory segment management: query type, load/unload, switch shared mode, save, and user-facing warnings.
- Important symbols: `struct dcss_segment` tracks loaded segments, resource reservations, refcount, VM type, and multipart ranges. Core flows are `query_segment_type()`, `__segment_load()`, `segment_modify_shared()`, `segment_unload()`, and `segment_save()`.
- Dependencies/config: heavily tied to VM-only execution via `machine_is_vm()`, diagnose `0x64`, `vmem_add_mapping()/vmem_remove_mapping()`, `iomem_resource`, `cpcmd()`, and s390 EBCDIC helpers.
- Integration role: bridges z/VM segment operations into Linux memory/resource management, ensuring loaded DCSS ranges are represented in the kernel virtual map and iomem tree.
- Risks: resource/mapping rollback paths are complex and worth auditing. `segment_modify_shared()` frees the segment entirely on some reload failures, so callers must tolerate disappearance. Overlap checks are coarse (`>> 20`) and intentionally page-megabyte based.
- Study notes: multipart segments are only accepted if contiguous and all pieces are EW/EN. Purge on unload is forced onto CPU 0 as a firmware/workaround requirement.

## `sources/bpf-next/arch/s390/mm/fault.c`
- Purpose: main s390 page-fault/protection-fault handling for user and kernel faults, including DAT faults, NX faults, KFENCE, secure-storage access, and user signal delivery.
- Important symbols: `is_kernel_fault()`, `get_fault_address()`, `fault_is_write()`, `do_exception()`, `handle_fault_error_nolock()`, `do_protection_exception()`, `do_dat_exception()`, and `do_secure_storage_access()` under `CONFIG_KVM`.
- Dependencies/config: uses TEID decoding from `regs->int_parm_long`, generic MM fault helpers (`lock_vma_under_rcu`, `handle_mm_fault`), `fixup_exception()`, `kfence_handle_page_fault()`, and UV/secure-memory helpers.
- Integration role: architecture entry point from low-level trap code into Linux MM; also feeds diagnostics (`dump_fault_info()`) and sysctl `kernel/userprocess_debug`.
- Risks: multiple special cases mutate `psw.addr`, especially suppressing protection exceptions and NX-induced TEID rewriting. Locking transitions between VMA lock, mmap lock, and no-lock fatal paths are subtle.
- Study notes: protection exceptions may carry invalid TEID payload unless bit 61 is set. Secure-storage handling has separate kernel/user paths and uses folio operations for user mappings.

## `sources/bpf-next/arch/s390/mm/gmap_helpers.c`
- Purpose: helper routines for guest-memory/KVM gmap interactions with host userspace mappings: drop swapped pages, discard ranges, mark PTEs unused, and disable process-wide COW sharing.
- Important symbols: `gmap_helper_zap_one_page()`, `gmap_helper_discard()`, `gmap_helper_try_set_pte_unused()`, `__gmap_helper_unshare_zeropages()`, and `gmap_helper_disable_cow_sharing()`.
- Dependencies/config: depends on core MM page-table walkers, `softleaf` swap/migration encoding, `zap_vma_range()`, KSM (`ksm_disable()`), and `mm->context.allow_cow_sharing`.
- Integration role: gives s390 guest mapping code precise hooks to reduce swap/COW behavior that conflicts with guest memory semantics.
- Risks: `gmap_helper_try_set_pte_unused()` intentionally uses `spin_trylock()` to avoid mmu_lock/PTL inversion; optimization may be skipped under contention. Zeropage unsharing retries around concurrent MM changes and assumes s390-specific `allow_cow_sharing` contract.
- Study notes: this file is mostly MM contract glue, not full guest mapping logic. The comments document the ordering/deadlock rationale and are essential to understanding why some operations are “best effort”.

## `sources/bpf-next/arch/s390/mm/hugetlbpage.c`
- Purpose: s390 hugepage entry encoding/decoding and hugepage page-table allocation helpers for PMD-size and PUD-size mappings.
- Important symbols: `__pte_to_rste()` and `__rste_to_pte()` translate between normal PTE semantics and region/segment huge-entry encodings; `__set_huge_pte_at()`, `huge_ptep_get()`, `__huge_ptep_get_and_clear()`, `huge_pte_alloc()`, `huge_pte_offset()`.
- Dependencies/config: tied to s390 DAT entry bit layouts, swap-entry helpers, and hardware features `cpu_has_edat1()` / `cpu_has_edat2()`.
- Integration role: architecture backend for generic hugetlb code, especially where s390 reuses PMD/PUD entries as huge leafs with different hardware encodings.
- Risks: conversion tables are dense and easy to break; present/none/swap distinctions must remain consistent across both directions. Wrong table-type handling would corrupt 2G hugepages.
- Study notes: `arch_hugetlb_valid_size()` is hardware-gated: PMD hugepages need EDAT1, PUD hugepages need EDAT2. `arch_hugetlb_cma_order()` only advertises CMA support for 2G hugepages.

## `sources/bpf-next/arch/s390/mm/init.c`
- Purpose: early MM initialization for s390: zero pages, zone limits, paging setup, rodata protection, PV/shared-memory setup, per-cpu areas, memory hotplug hooks, and execmem range setup.
- Important symbols: `arch_setup_zero_pages()`, `paging_init()`, `mark_rodata_ro()`, `set_memory_encrypted()/decrypted()`, `pv_init()`, `arch_mm_preinit()`, `setup_per_cpu_areas()`, `arch_add_memory()/arch_remove_memory()`, `execmem_arch_setup()`.
- Dependencies/config: uses memblock, swiotlb, UV protected virtualization helpers, memory hotplug/CMA notifiers, and `CONFIG_EXECMEM`.
- Integration role: central boot path for initializing address-space policy and memory-management capabilities before normal operation.
- Risks: encrypted/decrypted helpers simply toggle UV shared state page-by-page; callers must ensure correct usage context. `execmem_arch_setup()` randomizes within modules range and assumes KASLR/module area invariants.
- Study notes: zero-page allocation scales down for small-memory systems. `pv_init()` forces shared bounce buffers via `swiotlb_init(true, SWIOTLB_FORCE | SWIOTLB_VERBOSE)` when running as a protected virtualization guest.

## `sources/bpf-next/arch/s390/mm/maccess.c`
- Purpose: fault-avoiding or DAT-bypassing memory access helpers, including raw kernel writes, “real memory” reads via a remapped helper page, and `/dev/mem` lowcore/prefix translation.
- Important symbols: `__s390_kernel_write()` with `s390_kernel_write_odd()` uses `sturg`; `memcpy_real_iter()` remaps `__memcpy_real_area` through `memcpy_real_ptep`; `xlate_dev_mem_ptr()` creates bounce copies for lowcore/swapped prefix pages.
- Dependencies/config: depends on s390 absolute addressing, lowcore handling, page-table invalidation (`__ptep_ipte`), iter I/O, CPU hotplug iteration, and boot-preserved symbols.
- Integration role: architecture support for safe introspection/modification of protected or real memory paths used by kernel subsystems and `/dev/mem`.
- Risks: `__s390_kernel_write()` serializes globally with a spinlock because it does read-modify-write on aligned 8-byte chunks. `xlate_dev_mem_ptr()` has tricky ownership rules: returned pointer may alias original physical mapping or an allocated bounce page.
- Study notes: `memcpy_real_iter()` only uses a single helper page (`MEMCPY_REAL_SIZE == PAGE_SIZE`) and updates the PTE lazily under `memcpy_real_mutex`.

## `sources/bpf-next/arch/s390/mm/mmap.c`
- Purpose: s390 userspace mmap layout selection, address randomization, placement strategy, and `vm_flags -> pgprot_t` protection mapping.
- Important symbols: `arch_mmap_rnd()`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `arch_pick_mmap_layout()`, `setup_protection_map()`.
- Dependencies/config: generic VMA search/allocation helpers, hugepage alignment helpers, `STACK_TOP`, ASLR flags, and `check_asce_limit()`.
- Integration role: architecture policy layer for userspace virtual layout and page protections.
- Risks: `mmap_base()` must avoid overflow when stack rlimit approaches infinity; that is handled explicitly. Protection map allows shared writable+executable mappings (`PAGE_RWX`) for `VM_SHARED|VM_EXEC|VM_WRITE`, so security review should happen elsewhere.
- Study notes: hugepage file mappings get custom alignment and skip `align_offset = pgoff << PAGE_SHIFT`. Top-down allocation falls back to bottom-up on `-ENOMEM`.

## `sources/bpf-next/arch/s390/mm/page-states.c`
- Purpose: CMMA-backed page state hints for guests, marking freed pages unused and allocated pages stable.
- Important symbols: exported boot-preserved `cmma_flag`, plus `arch_free_page()` and `arch_alloc_page()`.
- Dependencies/config: relies on s390 page-state instructions/helpers like `__set_page_unused`, `__set_page_stable_dat`, and `__set_page_stable_nodat`.
- Integration role: tiny arch hook from page allocator into hypervisor page-state hinting.
- Risks: behavior changes based solely on `cmma_flag` values `0/1/2+`; callers get no error reporting if hardware support is absent or disabled.
- Study notes: mode `cmma_flag < 2` uses DAT-based stable marking, otherwise no-DAT stable marking.

## `sources/bpf-next/arch/s390/mm/pageattr.c`
- Purpose: change kernel page attributes and split large direct-map entries as needed for RO/RW/X/NX/invalidate/default transitions.
- Important symbols: `pgt_set()` chooses `crdte` or `cspg`; walkers `walk_pte_level()/walk_pmd_level()/walk_pud_level()`; split helpers `split_pmd_page()` and `split_pud_page()`; public entry `__set_memory()`.
- Dependencies/config: depends on EDAT facilities, direct-map accounting (`direct_pages_count`), `cpa_mutex`, `vmem_*` allocators, and debug pagealloc/KFENCE paths.
- Integration role: architecture backend for set_memory APIs, rodata hardening, debug page poisoning, and page-table dump locking.
- Risks: alias updates only propagate RO/RW changes into vmalloc aliases, intentionally not X/NX. Splitting huge direct-map entries changes global direct-map accounting and increases fragmentation.
- Study notes: `SET_MEMORY_4K` forces splitting but performs no PTE permission change itself. `kernel_page_present()` uses `lra` to test direct accessibility without walking software tables.

## `sources/bpf-next/arch/s390/mm/pfault.c`
- Purpose: s390 guest “pseudo page fault” handling that lets a VM guest block a faulting userspace task instead of stalling the whole virtual CPU while the host pages data in.
- Important symbols: boot option `nopfault`; diagnose setup/teardown via `__pfault_init()` / `__pfault_fini()`; interrupt handler `pfault_interrupt()`; cleanup path `pfault_cpu_dead()`; init hook `pfault_irq_init()`.
- Dependencies/config: external interrupt registration, diagnose `0x258`, task lookup by pid token, per-task `thread.pfault_wait`, CPU hotplug.
- Integration role: virtualization performance feature integrated into scheduler/task wakeup behavior.
- Risks: correctness depends on ordering between initial and completion interrupts across CPUs; `pfault_wait` values `-1/0/1` encode that race resolution. Reference management is delicate because tasks can be woken on different CPUs.
- Study notes: the handler never sleeps directly; it sets `TASK_UNINTERRUPTIBLE` and `need_resched`, relying on return-to-userspace scheduling.

## `sources/bpf-next/arch/s390/mm/pgalloc.c`
- Purpose: allocation/free/upgrade of s390 page-table structures, including regular page tables, CRST tables, deferred THP PTE frees, and “base ASCE” construction without enhanced DAT.
- Important symbols: `crst_table_alloc_noprof()`, `crst_table_upgrade()`, `page_table_alloc_noprof()`, `pte_free_defer()`, `base_asce_alloc()`, `base_asce_free()`, and the recursive `base_*_walk()` family.
- Dependencies/config: generic pagetable allocation APIs, s390 ASCE layout, TLB flush hooks, page-state DAT marking, and `CONFIG_TRANSPARENT_HUGEPAGE`.
- Integration role: low-level allocator/backend for normal mm plus special-purpose I/O ASCE construction where enhanced DAT features must not appear.
- Risks: `crst_table_upgrade()` mutates live `mm->pgd`/ASCE state and then updates all CPUs with `on_each_cpu`; locking/order must remain exact. Base-ASCE paths intentionally bypass normal hugepage/EDAT optimizations.
- Study notes: base page tables use a dedicated slab cache and are only meant for I/O requests, never to be attached to a CPU.

## `sources/bpf-next/arch/s390/mm/pgtable.c`
- Purpose: s390 page-table mutation helpers with architecture-specific TLB invalidation semantics for PTE/PMD/PUD exchanges, lazy invalidation, RDP optimization, and THP deposit/withdraw support.
- Important symbols: `ptep_flush_direct()/lazy()`, `ptep_xchg_direct()/lazy()`, `ptep_reset_dat_prot()`, `pmdp_xchg_*`, `pudp_xchg_direct()`, `pgtable_trans_huge_deposit()/withdraw()`.
- Dependencies/config: uses machine TLB features (`machine_has_tlb_guest`, `cpu_has_tlb_lc`), guest ASCE state in `mm->context`, and THP config.
- Integration role: arch implementation for generic MM operations that need to invalidate or lazily invalidate translations in native and guest-assisted environments.
- Risks: local-vs-global invalidation decision depends on cpu attach masks and gmap ASCE state; mistakes here would cause stale translations. `ptep_reset_dat_prot()` is only safe when HW-visible bits differ solely in protection state.
- Study notes: lazy flush marks entries invalid in software and sets `mm->context.flush_mm`, deferring broader flush behavior. THP withdraw writes two `_PAGE_INVALID` entries into the withdrawn pgtable object.

## `sources/bpf-next/arch/s390/mm/physaddr.c`
- Purpose: arch-specific `__phys_addr()` implementation with vmalloc/module sanity checks and optional 31-bit address-range validation.
- Important symbols: single exported `__phys_addr(unsigned long x, bool is_31bit)`.
- Dependencies/config: generic page translation and `VIRTUAL_BUG_ON`.
- Integration role: low-level helper used where callers need checked physical-address conversion.
- Risks: intentionally BUGs on vmalloc/module addresses or 31-bit overflow instead of returning an error.
- Study notes: thin wrapper over `__pa_nodebug()`; all policy is in the guard checks.

## `sources/bpf-next/arch/s390/mm/vmem.c`
- Purpose: manage kernel virtual mappings for direct map, `vmemmap`, and ad hoc 4K mappings on s390, including hotplug add/remove and table allocation/free.
- Important symbols: `vmem_crst_alloc()`, `vmem_pte_alloc()`, `modify_pagetable()` and subordinate table modifiers, `vmem_add_mapping()/vmem_remove_mapping()`, `vmemmap_populate()/free()`, `vmem_get_alloc_pte()`, `vmem_map_4k_page()`, `vmem_map_init()`.
- Dependencies/config: pageattr split helpers, hotplug `vmem_altmap`, EDAT1/EDAT2 for large direct-map/vmemmap leafs, debug pagealloc, KASAN range checks.
- Integration role: foundational mapping layer used by memory init, hotplug, DCSS/extmem, and special mapping helpers.
- Risks: add/remove paths try partial rollback on failure and must keep page-table freeing balanced. Sub-PMD `PAGE_UNUSED` tracking for `vmemmap` optimization is stateful and easy to misunderstand.
- Study notes: direct map can use 1M/2G leafs when hardware and debug settings allow. `vmem_map_init()` hardens kernel text/rodata and conditionally keeps prefix page executable on systems without BEAR.

## `sources/bpf-next/arch/s390/net/Makefile`
- Purpose: build selection for s390 arch-specific networking objects.
- Important symbols/config: `obj-$(CONFIG_BPF_JIT)` builds `bpf_jit_comp.o` and `bpf_timed_may_goto.o`; `obj-$(CONFIG_HAVE_PNETID)` builds `pnet.o`.
- Dependencies/integration: ties architecture BPF JIT and PNET-ID support into Kbuild based on config.
- Risks: none in logic; only build gating.
- Study notes: `bpf_timed_may_goto.S` is coupled directly to JIT support, not a standalone generic helper.

## `sources/bpf-next/arch/s390/net/bpf_jit_comp.c`
- Purpose: full s390 eBPF JIT compiler plus trampoline/JIT patching support, BPF exception-table generation, helper inlining, tail calls, kfuncs, arenas, fsession, and timed-may-goto support.
- Important symbols: `struct bpf_jit` tracks passes/codegen state; EMIT macros encode s390 instructions; `bpf_jit_insn()` translates individual eBPF ops; `bpf_jit_prog()` runs passes and lays out literal pools; `bpf_int_jit_compile()` orchestrates multi-pass compile/allocation. Trampoline logic is in `struct bpf_tramp_jit`, `__arch_prepare_bpf_trampoline()`, and related helpers.
- Dependencies/config: depends on s390 instruction set/facilities, text patching, unwinder, extable (`ex_handler_bpf`), `set_memory`/ROX JIT allocation, BPF core helper APIs, trampoline runtime helpers, and speculation-thunk support.
- Integration role: architecture backend for eBPF execution and BPF trampolines on s390, including live patching through `bpf_arch_text_poke()`.
- Risks: extremely stateful multi-pass layout logic; literal pool reachability and address monotonicity are enforced by sanity checks but remain easy regression points. Exception-table accounting mutates `fp->aux->num_exentries`. Tail-call and trampoline ABIs are custom and tightly coupled to s390 calling convention.
- Study notes: the file supports probe-mode loads/stores/atomics by emitting paired extable entries. Helper calls to `bpf_get_smp_processor_id` and `bpf_get_current_task{,_btf}` are inlined from lowcore. Arena support changes addressing mode for probe/store/atomic instructions.

## `sources/bpf-next/arch/s390/net/bpf_timed_may_goto.S`
- Purpose: assembly helper implementing `arch_bpf_timed_may_goto` with a special calling convention used by the s390 BPF JIT.
- Important symbols: frame layout constants checked against `__SF_BACKCHAIN`; thunk generation via `GEN_BR_THUNK %r1`; exported `SYM_FUNC_START(arch_bpf_timed_may_goto)`.
- Dependencies/config: relies on stack frame ABI constants, branch thunk machinery, and C helper `bpf_check_timed_may_goto`.
- Integration role: JIT-emitted helper target for timed may-goto logic; preserves almost all GPRs and returns through `%r0` instead of standard ABI.
- Risks: tightly coupled to comments in `bpf_jit_comp.c`; any ABI drift between the JIT and this assembly breaks execution silently.
- Study notes: arguments come in `%r12/%r13`, return value in `%r12`, and `%r0` carries the return address.

## `sources/bpf-next/arch/s390/net/pnet.c`
- Purpose: obtain per-port PNET IDs from s390 network devices for topology/broadcast-domain identification.
- Important symbols: `pnet_ids_by_device()` supports ccwgroup and PCI devices; exported `pnet_id_by_dev_port()` returns one 16-byte port identifier.
- Dependencies/config: depends on ccwgroup utility strings, zPCI utility strings, and EBCDIC-to-ASCII conversion.
- Integration role: small cross-subsystem helper used by networking or device code that wants physical-network identity hints.
- Risks: unsupported device types return `-EOPNOTSUPP`; zero-filled port IDs are treated as absent. Caller must provide adequate output buffer.
- Study notes: utility string capacity covers up to 4 ports × 16 bytes.

## `sources/bpf-next/arch/s390/pci/Makefile`
- Purpose: Kbuild manifest for s390 PCI subsystem objects.
- Important symbols/config: `obj-$(CONFIG_PCI)` includes core PCI implementation and support files; `CONFIG_PCI_IOV` adds SR-IOV support; `CONFIG_SYSFS` adds PCI sysfs hooks.
- Dependencies/integration: standard build-time composition only.
- Risks: none in code logic.
- Study notes: `pci.c` is the central orchestration file; many companion objects listed here are required for the full subsystem.

## `sources/bpf-next/arch/s390/pci/pci.c`
- Purpose: core s390 zPCI subsystem management: device discovery, domain allocation, config-space access, BAR/iomap setup, enable/disable/reset flows, FMB measurement buffers, resource registration, and subsystem init.
- Important symbols: global device list/domain bitmap; `zpci_register_ioat()/unregister_ioat()`, `zpci_cfg_load()/store()`, `pci_iomap*()` dual mode (MIO vs FH-cookie), `zpci_setup_bus_resources()`, `zpci_enable_device()/disable_device()/reenable_device()/hot_reset_device()`, `zpci_create_device()/add_device()/deconfigure_device()/device_reserved()`, `pci_base_init()`.
- Dependencies/config: depends on CLP/SCLP firmware interfaces, zPCI instructions, airq/IRQ setup, IOMMU integration, static key `have_mio`, PCI core, and other local subsystem files (`pci_bus.h`, `pci_iov.h`).
- Integration role: architecture implementation of PCI enumeration and low-level function control on s390, bridging firmware-managed PCI functions into Linux PCI core structures.
- Risks: many state transitions depend on external firmware return codes and mutable function handles (`fh`). The iomap fallback path uses synthetic cookie addresses and refcounted `zpci_iomap_start[]`; misuse can corrupt MMIO routing. Reset/re-enable must restore IRQ and IOAT state in the right order.
- Study notes: MIO availability is a runtime static key, not compile-time only. Domain allocation can switch from UID-based assignment to automatic allocation if UID checking was enabled but no UID is provided.
