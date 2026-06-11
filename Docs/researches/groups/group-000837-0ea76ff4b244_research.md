## `sources/bpf-next/arch/powerpc/mm/nohash/8xx.c`
Implements 8xx-specific early MMU setup for the nohash path. `v_block_mapped()`/`p_block_mapped()` expose reverse lookups for boot-time linear RAM and IMMR mappings; `__early_map_kernel_hugepage()` is the core mapper that builds PMD/PTE state for 16K, 512K, and 8M entries before slab is available. `mmu_mapin_ram_chunk()` chooses page sizes greedily by alignment, while `mmu_mapin_ram()`, `mmu_mark_initmem_nx()`, and `mmu_mark_rodata_ro()` drive executable vs non-executable remaps based on `strict_kernel_rwx_enabled()` and debug page allocation settings.

Dependencies are kernel early-MMU helpers such as `early_alloc_pgtable()`, `set_huge_pte_at()`, `flush_tlb_kernel_range()`, memblock limits, and linker symbols like `_etext`, `_sinittext`, `_einittext`. Integration-wise this is the 8xx implementation selected by `CONFIG_PPC_8xx`, and its block-mapped RAM size feeds later permission changes and TLB pinning. Risks: several helper calls ignore return values (`mmu_mapin_immr()`, `mmu_mapin_ram_chunk()` in `mmu_mapin_ram()`), 8M mappings overload adjacent PMDs, and `setup_initial_memory_limit()` hard-fails if RAM does not start at physical 0.

## `sources/bpf-next/arch/powerpc/mm/nohash/Makefile`
Build manifest for nohash MMU support. It always builds context/TLB/KUAP core objects, then selects platform-specific implementations with `CONFIG_PPC_BOOK3E_64`, `CONFIG_44x`, `CONFIG_PPC_8xx`, `CONFIG_PPC_E500`, and `CONFIG_RANDOMIZE_BASE`; hugepage support only adds `e500_hugetlbpage.o` when both `CONFIG_HUGETLB_PAGE` and `CONFIG_PPC_E500` are enabled.

Integration role is purely composition and instrumentation control. `KCOV_INSTRUMENT_tlb.o := n` and `KCOV_INSTRUMENT_e500.o := n` are noteworthy because they explicitly keep sensitive MMU/TLB paths uninstrumented to preserve bootability.

## `sources/bpf-next/arch/powerpc/mm/nohash/book3e_pgtable.c`
Provides generic Book3E page-table helpers outside the hash MMU path. `vmemmap_create_mapping()` encodes Book3E page size bits directly into PTE flags for sparse vmemmap, `early_alloc_pgtable()` allocates low-memory page-table pages via memblock, `map_kernel_page()` supports both pre-slab and post-slab kernel mappings, and `__patch_exception()` rewrites exception-vector branches.

Dependencies include `memblock_alloc_try_nid()`, pagetable alloc/populate helpers, `patch_branch()`, and Book3E exception base symbols. Integration-wise this file underpins early ioremap/vmemmap construction and runtime ioremap page insertion for 64-bit Book3E nohash systems. Risks: `vmemmap_remove_mapping()` is stubbed, page-size encoding assumes supported shifts fit the PTE field, and early mapping code must preserve exact allocation/alignment semantics.

## `sources/bpf-next/arch/powerpc/mm/nohash/e500.c`
Implements e500/FSL BookE CAM-based MMU boot mapping. Core pieces are CAM bookkeeping (`TLBCAM`, `tlbcam_addrs`, `tlbcam_index`), `settlbcam()` for MAS register image construction, `calc_cam_sz()`/`map_mem_in_cams_addr()` for packing RAM into TLB1 bolted mappings, and 32-bit boot flows like `adjust_total_lowmem()`, `setup_initial_memory_limit()`, and relocatable-kernel support in `relocate_init()`.

It depends on SPR reads (`MMUCFG`, `TLB1CFG`, `TLB1PS`), low-level helpers like `loadcam_multi()`, context switching (`switch_to_as1()`/`restore_to_as0()`), KASLR hooks, and page-protection constants. Integration role is the platform MMU backend for `CONFIG_PPC_E500`, especially on PPC32 where RAM mapping is established entirely through CAM entries and later permission tightening is done by remapping those CAMs. Risks: mapping coverage is constrained by available CAM slots, `tlbcam_addrs[].limit` is treated as inclusive in some code paths, and relocation logic is delicate because it may perform a second self-relocation with temporary alternate-space mappings.

## `sources/bpf-next/arch/powerpc/mm/nohash/e500_hugetlbpage.c`
Adds hugepage TLB preload support for Book3E/e500. `book3e_hugetlb_preload()` converts a hugetlb PTE plus VMA page size into MAS0-3/7 state and installs a TLB1 entry on page fault completion; `__update_mmu_cache()` calls it only for hugetlb VMAs, and `flush_hugetlb_page()` invalidates by hugepage tsize.

Dependencies are CPU-/PACA-specific TLB slot rotation (`tlb1_next()`), optional SMT locking (`book3e_tlb_lock()`/`unlock()`), MAS SPRs, and generic hugetlb helpers such as `hstate_file()` and `huge_page_shift()`. Integration-wise this is the `CONFIG_HUGETLB_PAGE` companion for the e500 nohash backend. Main risks are lockless/stale-TLB races if the per-core lock discipline is wrong and the reliance on round-robin TLB1 replacement without more global eviction policy.

## `sources/bpf-next/arch/powerpc/mm/nohash/kaslr_booke.c`
Implements BookE KASLR location selection and relocation. It gathers entropy from `linux_banner`, the FDT, timebase, and optional `/chosen/kaslr-seed`; scans reserved regions from `/memreserve/`, `/reserved-memory`, initrd, crashkernel, current kernel image, and DTB; then chooses a 16K-aligned offset within the CAM-mappable linear window via `kaslr_choose_location()` and performs relocation in `kaslr_early_init()`.

Dependencies are FDT/libfdt parsing, crashkernel parsing, memblock-derived limits, `map_mem_in_cams()`, `create_kaslr_tlb_entry()`, `reloc_kernel_entry()`, and linker symbols `_stext`/`_end`. Integration role is the `CONFIG_RANDOMIZE_BASE` BookE implementation, tightly coupled to e500 CAM mapping assumptions and relocatable boot. Risks: entropy quality falls back to weak build/FDT/timebase mixing when `kaslr-seed` is absent, address arithmetic is mostly `u32`/`unsigned long` bounded, and usable-space scanning walks downward in 16K increments which is correct but potentially sparse.

## `sources/bpf-next/arch/powerpc/mm/nohash/kup.c`
Very small KUAP setup hook for nohash platforms. `setup_kuap()` either disables `MMU_FTR_KUAP` on the boot CPU when requested or enables protection by calling `prevent_user_access(KUAP_READ_WRITE)` and logging activation.

Dependencies are `cur_cpu_spec`, `boot_cpuid`, and asm KUAP helpers. Integration role is one-time early policy initialization under `CONFIG_PPC_KUAP`; the code intentionally mutates CPU feature bits only on the boot CPU when disabled, which is a study point if later code assumes per-system rather than per-CPU state.

## `sources/bpf-next/arch/powerpc/mm/nohash/mmu_context.c`
Manages ASID/PID-style MMU contexts for nohash PPC MMUs. Key data structures are `context_map`, per-CPU `stale_map`, `context_mm`, and counters `next_context`/`nr_free_contexts`; `switch_mmu_context()` allocates or steals contexts, handles SMP stale tracking, writes hardware context via `set_context()`, and updates KUAP-visible thread PID state on BookE. `steal_context_smp()`, `steal_context_up()`, and `steal_all_contexts()` encode the replacement strategies for limited context spaces.

Dependencies span memblock boot allocation, CPU hotplug, TLB flush helpers, CPU thread sibling iteration, and architecture registers like `SPRN_PID` or 8xx-specific `M_TWB`/`M_CASID`. Integration role is central: every nohash task switch passes through this code. Risks are scalability from the global raw spinlock, non-LRU stealing under heavy PID pressure, and the assumption that offline/onlined CPUs have clean TLB state.

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb.c`
Contains generic nohash TLB flush APIs plus MMU page-size tables for some platforms. It defines `mmu_psize_defs` for e500 and 8xx, local flush operations (`local_flush_tlb_mm()`, `__local_flush_tlb_page()`), SMP broadcast/IPI flushes (`flush_tlb_mm()`, `__flush_tlb_page()`), kernel-range flushing, and a simple range policy that upgrades most range invalidations to full-mm flushes.

Dependencies are low-level invalidation primitives from assembly (`_tlbil_pid`, `_tlbil_va`, `_tlbivax_bcast`), per-mm CPU masks, hugetlb hooks, and MMU feature flags. Integration-wise this is the shared invalidation layer for all nohash backends and also exports per-CPU `next_tlbcam_idx` for e500 hugepage preload. Risks: full-mm fallback for range invalidation is conservative but expensive, PID snapshots are explicitly racy but tolerated, and kernel-range flush on SMP invalidates PID 0 globally rather than tracking subranges.

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb_64e.c`
Implements 64-bit Book3E TLB and page-size initialization. Global knobs include `mmu_pte_psize`, `mmu_vmemmap_psize`, `book3e_htw_mode`, `linear_map_top`, and `extlb_level_exc`; `setup_page_sizes()` discovers supported direct/indirect sizes from MMU SPRs, `early_init_this_mmu()` programs MAS4 and bolts part of RAM into TLB CAMs, and `tlb_flush_pgtable()` handles freeing of PTE pages for either HW tablewalk or virtual-page-table modes.

Dependencies are SPR probing, exception patching, CAM mapping helpers from `e500.c`, and memblock memory limits. Integration role is the 64-bit Book3E nohash bootstrap and TLB-miss-mode selector. Risks: page-size capability discovery is hardware-version-specific, `linear_map_top` is aggressively enforced as a permanent RAM ceiling, and only a quarter of TLB1 entries are reserved for the bolted linear map.

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb_low.S`
Architecture-specific assembly implementations of low-level TLB invalidation and e500 CAM loading. The file multiplexes by platform: 44x/47x implement `__tlbil_va`, `_tlbil_all`, and optional `_tlbivax_bcast`; PPC85xx and Book3E_64 implement PID/VA/global invalidations with MAS6/TLBILX sequences; e500 additionally provides `loadcam_entry` and `loadcam_multi` to materialize `TLBCAM[]` entries into hardware.

Dependencies are heavy on MMU feature fixups, SPR conventions, and platform errata handling. Integration role is foundational because all higher-level TLB flush code and CAM boot mapping call into these entry points. Study notes: interrupt masking around MMUCR/MAS access is a recurring requirement, and `loadcam_multi` uses an alternate-space trampoline so remapping the currently executing translation is safe.

## `sources/bpf-next/arch/powerpc/mm/nohash/tlb_low_64e.S`
Large Book3E 64-bit TLB miss handler assembly for bolted-linear and e6500 HW-tablewalk modes. The bolted handlers (`data_tlb_miss_bolted`, `instruction_tlb_miss_bolted`) do manual multi-level page walks and synthesize MAS entries; the e6500 handlers manage indirect TLB1 entries with optional SMT locking and erratum workarounds; helper paths handle virtual page table misses and linear-map misses.

Dependencies include PACA layout, exception frame offsets, MAS SPR semantics, KVM hooks, KUAP checks, and globals like `linear_map_top`. Integration role is performance-critical runtime MMU fault handling after `tlb_64e.c` configures global mode and exception patches. Risks are obvious: highly stateful register/MAS manipulation, nested-fault sensitivity, hardware errata sections, and separate control flow for hugepages versus base pages.

## `sources/bpf-next/arch/powerpc/mm/numa.c`
Implements PowerPC NUMA topology discovery, node/cpu mapping, distance calculation, fake NUMA parsing, and some hotplug/VPHN support. Core state includes `numa_cpu_lookup_table`, `node_to_cpumask_map`, affinity form selection, form1/form2 distance tables, and primary-domain metadata; major flows are `parse_numa_properties()`, `mem_topology_setup()`, `initmem_init()`, and CPU mapping via `numa_setup_cpu()`/`map_cpu_to_node()`.

Dependencies are extensive: device tree properties (`ibm,associativity*`, memory `reg`, dynamic reconfiguration memory), memblock, cpuhotplug, SMT sibling helpers, firmware feature bits, and VPHN hypercalls. Integration role is broad system topology setup, not MMU-specific, but it materially affects memblock node assignment and CPU locality. Risks: many fallback paths silently collapse to `first_online_node`, fake NUMA mutates node IDs during scans, and distance initialization varies sharply across affinity forms.

## `sources/bpf-next/arch/powerpc/mm/pageattr.c`
Generic PowerPC page-attribute update helpers used by `set_memory_*` APIs. `change_page_attr()` atomically adjusts PTE permission/presence bits, emits `ptesync` for radix, and flushes the affected kernel TLB range; `change_memory_attr()` validates address class and applies the callback over an existing page range. `__kernel_map_pages()` wires debug-pagealloc/KFENCE page presence toggles into the same infrastructure or hash-specific helpers.

Dependencies are `pte_update()`, `apply_to_existing_page_range()`, architecture page bit definitions, and `flush_tlb_kernel_range()`. Integration role is the generic post-boot permission toggling layer used by rodata/NX/debug features. Risks: only existing mappings are handled, huge vmalloc areas are rejected, and hash Book3S linear mappings are intentionally unsupported here.

## `sources/bpf-next/arch/powerpc/mm/pgtable-frag.c`
Implements PTE-page fragment allocation and freeing. `pte_fragment_alloc()` first tries a cached fragment in `mm->context`, otherwise allocates a fresh pagetable page via `pagetable_alloc()` and seeds fragment refcounts; `pte_frag_destroy()` and `pte_fragment_free()` tear fragments down, using RCU deferral for non-kernel frees when the folio is marked active.

Dependencies are `struct ptdesc`, per-mm `page_table_lock`, fragment geometry constants like `PTE_FRAG_NR`/`PTE_FRAG_SIZE`, and pagetable ctor/dtor helpers. Integration role is memory-efficiency plumbing for page-table allocation on platforms that split a PTE page into fragments. Study notes: fragment ownership is encoded both in refcount and fragment offset, so off-by-one mistakes here would be severe.

## `sources/bpf-next/arch/powerpc/mm/pgtable.c`
Common page-table manipulation code across PowerPC. It defines `swapper_pg_dir`, filters executable PTEs through cache-coherency rules (`set_pte_filter()`, `set_access_flags_filter()`), provides `set_ptes()`, `set_pte_at_unchecked()`, `ptep_set_access_flags()`, hugepage setters, `unmap_kernel_page()`, and helpers like `__find_linux_pte()` and `vmalloc_to_phys()`. It also exports the `protection_map` translating VMA flags to pgprot values.

Dependencies include page-table check, hugetlb support, cache flush helpers, radix/hash feature tests, and PPC-specific PTE layout knowledge. Integration role is central common MMU code shared by hash, radix, and nohash implementations. Risks: executable-permission filtering is subtle and fault-context-dependent, 8xx hugepage support has special PMD coupling constraints, and `__find_linux_pte()` intentionally returns unstable pointers that callers must revalidate.

## `sources/bpf-next/arch/powerpc/mm/pgtable_32.c`
32-bit page-table bootstrap and permission-tightening helpers. `early_ioremap_init()` seeds fixmap PMDs from a static early PTE array, `early_alloc_pgtable()`/`early_pte_alloc_kernel()` provide pre-slab allocators, `map_kernel_page()` inserts kernel mappings, and `mapin_ram()` walks memblock ranges to populate Linux page tables after architecture-specific block mappings are established. `mark_initmem_nx()` and `mark_rodata_ro()` coordinate with platform MMU hooks and fall back to `set_memory_*` when addresses are not block-mapped.

Dependencies include early ioremap/fixmap constants, `mmu_mapin_ram()`, `mmu_mark_initmem_nx()`, `mmu_mark_rodata_ro()`, and linker text markers. Integration role is the generic PPC32 page-table layer sitting above 8xx/e500/etc. Risks: it assumes architecture backends correctly return the already block-mapped base, and permission changes differ depending on whether a region is still covered by block mappings.

## `sources/bpf-next/arch/powerpc/mm/pgtable_64.c`
64-bit pgtable support with Book3S_64-specific exported layout globals. It defines page-table page extraction helpers (`p4d_page()`, `pud_page()`, `pmd_page()`) that understand huge-vmap leaf entries, and under `CONFIG_STRICT_KERNEL_RWX` it delegates rodata/NX enforcement to radix- or hash-specific implementations.

Dependencies are mainly type/layout macros and Book3S_64 MMU feature flags. Integration role is modest in this subset: it is the 64-bit glue exposing global table geometry and strict-RWX entry points. Study note: many globals here are ABI-like shared state for other MM subsystems, even though this file itself does little logic.

## `sources/bpf-next/arch/powerpc/mm/ptdump/8xx.c`
Defines ptdump flag decoding tables for 8xx page tables. `flag_array` maps 8xx-specific permission, huge-page, cache, and state bits into printable labels, and `pg_level[]` assigns that decoding uniformly across PGD/P4D/PUD/PMD/PTE levels.

Dependencies are only ptdump core types and 8xx page bit definitions. Integration role is diagnostic formatting for `kernel_page_tables` output on `CONFIG_PPC_8xx`; study note: the “huge” bit source changes with `CONFIG_PPC_16K_PAGES`.

## `sources/bpf-next/arch/powerpc/mm/ptdump/Makefile`
Build rules for page-table dump support. It always builds `ptdump.o`, selects platform-specific decoders (`shared.o`, `8xx.o`, `book3s64.o`), and conditionally adds debugfs helpers for BATs, segment registers, and hash page tables under `CONFIG_PTDUMP_DEBUGFS`.

This file integrates the ptdump subsystem into architecture builds and shows which debug views are architecture-dependent versus common.

## `sources/bpf-next/arch/powerpc/mm/ptdump/bats.c`
Debugfs dumper for 603-style BAT registers. `bat_show_603()` decodes BAT upper/lower register pairs into effective range, physical base, access rights, and WIMG flags; `bats_show()` prints all IBAT/DBAT slots, including high BATs when supported, and `bats_init()` exposes the file under `arch_debugfs_dir`.

Dependencies are BAT SPRs, `mmu_has_feature(MMU_FTR_USE_HIGH_BATS)`, and `pt_dump_size()`. Integration role is purely diagnostic for Book3S_32-style BAT MMUs. Risks are low; output validity depends entirely on correct BAT bit decoding.

## `sources/bpf-next/arch/powerpc/mm/ptdump/book3s64.c`
Book3S64-specific flag decoder for ptdump. The `flag_array` includes privilege, read/write/exec, PTE-vs-leaf, presence, HPTE/hash state, dirty/accessed, WIMG-like attributes, and some page-size-dependent fields (`H_PAGE_COMBO`, `H_PAGE_4K_PFN`, or `H_PAGE_F_GIX`/`H_PAGE_F_SECOND`).

Integration role is formatting only, but it is tailored to hash-era Book3S64 bit semantics rather than nohash/radix ones. Study note: the same `pg_level[]` abstraction is reused across all levels, so unusual leaf-at-upper-level cases still print with the same flag schema.

## `sources/bpf-next/arch/powerpc/mm/ptdump/hashpagetable.c`
Implements a separate debugfs dump of the hash page table itself, not just Linux page tables. It traverses kernel linear mappings, kernel page tables, and vmemmap; looks up corresponding HPTEs via native or pseries hypervisor reads (`native_find()`, `pseries_find()`); decodes base/actual page size and RPN from HPTE V/R words; and prints annotated ranges to `kernel_hash_pagetable`.

Dependencies are hash MMU globals (`mmu_psize_defs`, VSID/hash helpers, `htab_address`, `htab_hash_mask`), firmware/hypervisor wrappers, and vmemmap backing lists. Integration role is debug-only and skipped entirely when radix is enabled. Risks: this logic assumes hash MMU encoding details precisely; mismatched page-size decoding can make a valid HPTE appear absent or mis-sized.

## `sources/bpf-next/arch/powerpc/mm/ptdump/ptdump.c`
Core kernel page-table dumping engine. It defines the generic `pg_state`, address markers, range filters, output helpers, flag dumping, W+X detection (`ptdump_check_wx()`), and callbacks that feed `ptdump_walk_pgd()` while coalescing adjacent entries with identical flags and level. `ptdump_init()` populates address markers, builds per-level complete masks from decoder tables, and optionally registers the `kernel_page_tables` debugfs file.

Dependencies are the per-architecture `pg_level[]` tables, `ptdump_walk_pgd()`, and virtual-address layout constants. Integration role is shared diagnostics and security checking across PPC MMU variants. Study note: unknown bits are preserved and printed because `build_pgtable_complete_mask()` subtracts only known masks from `current_flags`.

## `sources/bpf-next/arch/powerpc/mm/ptdump/ptdump.h`
Small shared header for the ptdump subsystem. It defines `flag_info`, `ptdump_pg_level`, declares `pg_level[5]`, and exposes `pt_dump_size()`.

Its integration role is to decouple architecture-specific flag tables from the common dump engine.

## `sources/bpf-next/arch/powerpc/mm/ptdump/segment_regs.c`
Debugfs dumper for 32-bit segment registers. `seg_show()` reads an SR with `mfsr()`, prints the 256M segment range plus key/device/no-exec/VSID interpretation, `sr_show()` separates user and kernel segments, and `sr_init()` registers the file.

Dependencies are only debugfs and segment-register semantics. Integration role is diagnostic for segment-based 32-bit MMUs; the split at `ALIGN(TASK_SIZE, SZ_256M)` is the main layout assumption.

## `sources/bpf-next/arch/powerpc/mm/ptdump/shared.c`
Generic non-Book3S64 ptdump flag decoder used by multiple PPC MMUs. It formats read/write/exec/present/coherent/guarded/dirty/accessed/write-through/no-cache/special bits into printable labels and publishes a uniform `pg_level[]`.

Integration role is shared diagnostic formatting for 44x, e500, and Book3S_32. There is no logic beyond bit-to-string mapping.

## `sources/bpf-next/arch/powerpc/net/Makefile`
Arch-specific network build manifest. It only builds PPC BPF JIT objects when `CONFIG_BPF_JIT` is enabled, selecting both the common file and a word-size-specific companion via `bpf_jit_comp$(BITS).o`.

This is the integration point that pulls the PowerPC eBPF JIT into the architecture build.

## `sources/bpf-next/arch/powerpc/net/bpf_jit.h`
Header for the PPC eBPF JIT backend. It defines instruction-emission macros (`EMIT`, `PPC_JMP`, `PPC_BCC*`, `PPC_LI32/64`), ABI-size constants, branch condition encoding, feature bits like `SEEN_FUNC`/`SEEN_TAILCALL`, private-stack guard constants, and the central `codegen_context` that tracks emitted size, seen registers, stack layout, exception metadata, arena bases, and private stack usage.

Dependencies are PPC opcode helpers, ABI configuration (`CONFIG_PPC64_ELF_ABI_V1`), and BPF JIT core types. Integration role is foundational shared infrastructure for both the main JIT compiler and trampoline generation. Study note: dummy passes deliberately over-account for worst-case instruction count so later real passes can converge safely.

## `sources/bpf-next/arch/powerpc/net/bpf_jit_comp.c`
Main PPC eBPF JIT compiler and trampoline/text-patching implementation. It manages multi-pass code generation in `bpf_int_jit_compile()`, private per-CPU stack allocation/guarding, final image packing and copy-to-RO text, exception-table fixup creation, feature-capability reporting, trampoline allocation/protection, BPF trampoline code emission (`__arch_prepare_bpf_trampoline()` plus helpers), and runtime text poking for attaching/detaching trampolines to BPF programs (`bpf_arch_text_poke()`).

Dependencies are broad: BPF core/verifier/trampoline APIs, PPC text patching and cache flush helpers, module loader pack allocators, kernel ftrace ABI details, PPC64-vs-PPC32 ABI handling, and macros from `bpf_jit.h`. Integration role is the architecture backend for JITed eBPF execution and BPF trampolines on PPC. Risks are concentrated in pass convergence, branch-range handling, RO/RW image duality, private-stack overflow detection only happening on free, and very delicate text-patching order for out-of-line stubs and long-branch trampolines.
