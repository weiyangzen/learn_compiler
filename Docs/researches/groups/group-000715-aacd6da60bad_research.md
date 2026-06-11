## `sources/bpf-next/arch/arm/mm/nommu.c`
- Purpose: ARM noMMU memory-init and flat-mapping helpers. It reserves vector memory, initializes trap/MPU state, provides trivial ioremap/memremap paths, and exports cache flush helpers.
- Key symbols/config: `vectors_base`, `setup_vectors_base()`, `arm_mm_memblock_reserve()`, `adjust_lowmem_bounds()`, `paging_init()`, `__arm_ioremap_*()`, `arch_memremap_wb()`. Behavior is heavily gated by `CONFIG_CPU_CP15`, `CONFIG_CPU_HIGH_VECTOR`, `CONFIG_ARM_MPU`, `CONFIG_CPU_V7M`, `CONFIG_REMAP_VECTORS_TO_RAM`, `CONFIG_PCI`.
- Dependencies/integration: Calls CP15 helpers, `memblock_*`, `early_trap_init()`, `bootmem_init()`, and PMSA-specific setup in `pmsa-v7.c` / `pmsa-v8.c`. `ioremap*()` mostly returns physical addresses directly, matching noMMU flat mappings.
- Risks/study notes: Several helpers intentionally ignore `size`/`mtype`; correctness depends on identity-like mappings and platform assumptions. Vector remap support silently degrades without security extensions, and address 0 is forcibly reserved to avoid NULL-like physical returns.

## `sources/bpf-next/arch/arm/mm/pabort-legacy.S`
- Purpose: Legacy prefetch-abort shim that forwards abort context to common C handling.
- Key symbols/config: `legacy_pabort` moves aborted PC from `r4` into `r0`, loads a hardcoded fault status `#5` into `r1`, and branches to `do_PrefetchAbort`.
- Dependencies/integration: Used by older processor descriptors in the various `proc-*.S` files through `define_processor_functions(... pabort=legacy_pabort ...)`.
- Risks/study notes: No hardware fault register read here; all decoding relies on the fixed status value and common handler behavior.

## `sources/bpf-next/arch/arm/mm/pabort-v6.S`
- Purpose: ARMv6 prefetch-abort entry that captures hardware fault status before dispatch.
- Key symbols/config: `v6_pabort` passes `r4` as fault address in `r0` and reads IFSR via `mrc p15,0,r1,c5,c0,1`.
- Dependencies/integration: Branches to `do_PrefetchAbort`; selected by v6 processor support rather than legacy abort tables.
- Risks/study notes: Fault address still comes from saved context, not IFAR, so debugging depends on architectural abort semantics for v6.

## `sources/bpf-next/arch/arm/mm/pabort-v7.S`
- Purpose: ARMv7 prefetch-abort entry with both fault address and status register capture.
- Key symbols/config: `v7_pabort` reads IFAR into `r0` and IFSR into `r1`, then jumps to `do_PrefetchAbort`.
- Dependencies/integration: Complements v7 fault handling where IFAR is architecturally available.
- Risks/study notes: Uses CP15 fault registers directly, so correct behavior depends on CPU mode/exception entry state preserving those values.

## `sources/bpf-next/arch/arm/mm/pageattr.c`
- Purpose: Runtime kernel page-attribute changes for ARM mappings in module/vmalloc space.
- Key symbols/config: `change_page_range()`, `__change_memory_common()`, `change_memory_common()`, exported APIs `set_memory_ro/rw/nx/x/valid`. Uses `L_PTE_RDONLY`, `L_PTE_XN`, `L_PTE_VALID`.
- Dependencies/integration: Walks `init_mm` with `apply_to_page_range()`, updates PTEs with `set_pte_ext()`, then flushes TLBs via `flush_tlb_kernel_range()`.
- Risks/study notes: Only supports PAGE_SIZE mappings and explicitly rejects addresses outside `MODULES_VADDR..MODULES_END` and `VMALLOC_START..VMALLOC_END`. `set_memory_valid()` bypasses the range guard and operates directly on the passed address span.

## `sources/bpf-next/arch/arm/mm/pgd.c`
- Purpose: ARM PGD allocation/free logic, including kernel half cloning and low-vector bootstrap mappings.
- Key symbols/config: `pgd_alloc()`, `pgd_free()`, `_pgd_alloc/_pgd_free` differ under `CONFIG_ARM_LPAE`. Low-vector handling depends on `vectors_high()`, and LPAE path preallocates module/pkmap PMDs.
- Dependencies/integration: Uses generic page-table allocators (`p4d_alloc`, `pud_alloc`, `pmd_alloc`, `pte_alloc_map`) plus ARM cache maintenance (`clean_dcache_area`) and domain bits on non-LPAE.
- Risks/study notes: Error paths manually unwind multiple levels and adjust mm counters, so leaks/counter skew are the main maintenance hazard. The first-page vector mapping is ARM-specific and easy to miss when tracing user PGD setup.

## `sources/bpf-next/arch/arm/mm/physaddr.c`
- Purpose: Checked virtual-to-physical translation helpers.
- Key symbols/config: `__virt_addr_valid()`, exported `__virt_to_phys()`, exported `__phys_addr_symbol()`. Special-cases `PAGE_OFFSET`, `high_memory`, and `MAX_DMA_ADDRESS`.
- Dependencies/integration: Wraps `__virt_to_phys_nodebug()` / `__pa_symbol_nodebug()` and uses `WARN`/`VIRTUAL_BUG_ON` for misuse detection.
- Risks/study notes: Validation is for linear-map and kernel-image use only; callers using vmalloc/ioremap-like addresses will trigger warnings. The permissive `MAX_DMA_ADDRESS` exception exists for compatibility, not strict correctness.

## `sources/bpf-next/arch/arm/mm/pmsa-v7.c`
- Purpose: ARMv7 PMSA MPU region planning and programming for noMMU systems.
- Key symbols/config: region model `struct region { base, size, subreg; }`, `allocate_region()`, `try_split_region()`, `pmsav7_adjust_lowmem_bounds()`, `pmsav7_setup()`, `mpu_setup_region()`. CP15 vs V7-M register access is split by `CONFIG_CPU_V7M`; XIP handling by `CONFIG_XIP_KERNEL`.
- Dependencies/integration: Consumes `memblock` memory layout, uses `vectors_base` from `nommu.c`, updates global `mpu_rgn_info`, and is dispatched from `nommu.c` based on `MMFR0_PMSA`.
- Risks/study notes: Region fitting is constrained by power-of-two sizing and subregion granularity, so RAM may be truncated and later `memblock_remove()`d. Probe/setup reserve one MPU slot for capability discovery and one or more fixed-purpose slots, which makes region pressure important on small MPUs.

## `sources/bpf-next/arch/arm/mm/pmsa-v8.c`
- Purpose: ARMv8 PMSA MPU layout builder using inclusive base/limit regions instead of v7 subregions.
- Key symbols/config: range arrays `io[]` and `mem[]`, `pmsav8_adjust_lowmem_bounds()`, `pmsav8_setup_*()` helpers, `is_region_fixed()`, `pmsav8_setup()`. Fixed slots include `PMSAv8_KERNEL_REGION` and optional `PMSAv8_XIP_REGION`.
- Dependencies/integration: Uses `memblock.memory.regions[0]`, generic range helpers `add_range()` / `subtract_range()`, `vectors_base`, kernel image boundaries, and shared `mpu_rgn_info`.
- Risks/study notes: Assumes a single contiguous RAM bank from `PHYS_OFFSET`; later banks are dropped. Region programming validates fixed regions by rereading early-programmed registers rather than reprogramming them, so boot-time setup must match these expectations exactly.

## `sources/bpf-next/arch/arm/mm/proc-arm1020.S`
- Purpose: ARM1020 CPU backend: cache/TLB/DMA maintenance, MMU switch/set_pte, reset/idle, and processor descriptor data.
- Key symbols/config: `arm1020_*` cache/DMA routines, `cpu_arm1020_switch_mm`, `cpu_arm1020_set_pte_ext`, `__arm1020_setup`, `arm1020_crval`, `__arm1020_proc_info`. Optional behavior via `CONFIG_MMU`, `CONFIG_CPU_ICACHE_DISABLE`, `CONFIG_CPU_DCACHE_DISABLE`, `CONFIG_CPU_CACHE_ROUND_ROBIN`.
- Dependencies/integration: Uses translation helpers from `proc-macros.S`, common abort handlers (`v4t_early_abort`, `legacy_pabort`), and publishes function-table pointers consumed by CPU identification/proc-fns code.
- Risks/study notes: Whole-cache loops are hardcoded to cache geometry constants; if reused on mismatched silicon they would be wrong. Many maintenance sequences interleave write-buffer drains aggressively, showing strong dependency on ARM1020 cache ordering quirks.

## `sources/bpf-next/arch/arm/mm/proc-arm1020e.S`
- Purpose: ARM1020E variant of the ARM1020 backend with mostly identical structure but slightly different control defaults and CPU ID metadata.
- Key symbols/config: `cpu_arm1020e_*`, `arm1020e_*`, `__arm1020e_setup`, `arm1020e_crval`, `__arm1020e_proc_info`; reports `HWCAP_EDSP` and `armv5te`.
- Dependencies/integration: Same integration pattern as `proc-arm1020.S`, selected through CPU ID `0x4105a200`.
- Risks/study notes: Subtle differences are in control register masks and some cache-maintenance drain placement; these are easy to break if refactored mechanically with the 1020 file.

## `sources/bpf-next/arch/arm/mm/proc-arm1022.S`
- Purpose: ARM1022E CPU backend, again in the same template family as ARM1020E.
- Key symbols/config: `cpu_arm1022_*`, `arm1022_*`, `__arm1022_setup`, `arm1022_crval`, `__arm1022_proc_info`.
- Dependencies/integration: Uses `v4wbi_tlb_fns`, `v4wb_user_fns`, `legacy_pabort`, and the shared processor-function table machinery.
- Risks/study notes: Hardcoded cache geometry and direct CP15 loops dominate behavior. The file is mostly table/maintenance glue; study it together with `proc-macros.S` to decode `armv3_set_pte_ext`.

## `sources/bpf-next/arch/arm/mm/proc-arm1026.S`
- Purpose: ARM1026EJ-S backend with v5TEJ capabilities and suspend-related differences from earlier ARM10xx cores.
- Key symbols/config: `cpu_arm1026_*`, `arm1026_*`, `__arm1026_setup`, `arm1026_crval`, `__arm1026_proc_info`; uses `v5t_early_abort` and advertises `HWCAP_JAVA`.
- Dependencies/integration: Shares cache/DMA/MMU patterns with neighboring ARM10xx files but uses test/clean/invalidate-all instructions in some whole-cache paths.
- Risks/study notes: `__arm1026_setup` optionally disables writeback explicitly under `CONFIG_CPU_DCACHE_WRITETHROUGH`; that materially changes DMA coherency assumptions.

## `sources/bpf-next/arch/arm/mm/proc-arm720.S`
- Purpose: ARM710/720 processor support for older v4T MMU CPUs, including per-CPU proc-info generation macro.
- Key symbols/config: mostly no-op init/idle helpers, `cpu_arm720_switch_mm`, `cpu_arm720_set_pte_ext`, `__arm710_setup`, `__arm720_setup`, `arm720_proc_info` macro.
- Dependencies/integration: Uses `v4_tlb_fns`, `v4wt_user_fns`, `v4_cache_fns`, and `legacy_pabort`; CPU records are emitted for both ARM710T and ARM720T.
- Risks/study notes: This file mixes two closely related CPUs in one source; the proc-info macro is the main integration artifact to track.

## `sources/bpf-next/arch/arm/mm/proc-arm740.S`
- Purpose: ARM740T noMMU MPU-style backend with explicit protection-area setup instead of page-table work.
- Key symbols/config: `__arm740_setup` programs CP15 area registers from `CONFIG_DRAM_BASE/SIZE` and `CONFIG_FLASH_MEM_BASE/SIZE`; `define_processor_functions(... nommu=1)`.
- Dependencies/integration: Tied to noMMU flow from `nommu.c`; cache model only (`v4_cache_fns`) is exported in proc-info, with no TLB/user function tables.
- Risks/study notes: Memory map correctness depends directly on Kconfig constants and power-of-two sizing logic in assembly. There is no runtime validation of region overlap or flash size sanity.

## `sources/bpf-next/arch/arm/mm/proc-arm7tdmi.S`
- Purpose: Minimal noMMU backend for ARM7TDMI-class cores and several SoC-specific IDs.
- Key symbols/config: All operational functions are no-ops or direct returns; `arm7tdmi_proc_info` macro emits records for multiple vendors/SoCs with optional extra HWCAPs.
- Dependencies/integration: Uses `nommu_early_abort`-style table shape via `define_processor_functions(... nommu=1)` and generic `v4_cache_fns`.
- Risks/study notes: Almost all behavior is delegated to higher-level noMMU code; the important content is CPU identification metadata, not runtime logic.

## `sources/bpf-next/arch/arm/mm/proc-arm920.S`
- Purpose: ARM920T MMU backend with full cache/TLB/DMA routines plus suspend/resume support.
- Key symbols/config: `arm920_*` maintenance routines, `cpu_arm920_switch_mm`, `cpu_arm920_set_pte_ext`, `cpu_arm920_do_suspend/resume`, `arm920_crval`. `CONFIG_CPU_DCACHE_WRITETHROUGH` swaps in simpler invalidate-only paths.
- Dependencies/integration: Uses `v4wbi_tlb_fns`, `v4wb_user_fns`, `legacy_pabort`, and `cpu_resume_mmu` for suspend recovery.
- Risks/study notes: Write-through vs write-back configuration changes almost every DMA/cache path, so bugs tend to be config-specific. Cache geometry constants are embedded in index loops.

## `sources/bpf-next/arch/arm/mm/proc-arm922.S`
- Purpose: ARM922T backend, structurally close to ARM920 but with smaller D-cache geometry.
- Key symbols/config: `CACHE_DSEGMENTS 4`, `CACHE_DLIMIT 8192`, `arm922_*` routines, `arm922_crval`, `__arm922_proc_info`.
- Dependencies/integration: Same ARM9 MMU integration pattern as ARM920, including `legacy_pabort` and v4 write-back helper tables.
- Risks/study notes: Comments already note uncertainty around `CACHE_DLIMIT`, which is a hint that range-vs-whole-cache thresholds were empirical and worth treating carefully.

## `sources/bpf-next/arch/arm/mm/proc-arm925.S`
- Purpose: ARM925/915 MMU backend, with TI-specific configuration quirks and a special reset path.
- Key symbols/config: `CACHE_DLINESIZE 16`, dual-segment cache handling, TI notes in header, `cpu_arm925_reset` writes a software reset register, `__arm925_setup` enables transparent mode and optionally forces write-through.
- Dependencies/integration: Uses common ARMv3 PTE translation and standard ARM9-style proc-info/function tables.
- Risks/study notes: Header notes explicitly call out flaky write-back DMA behavior on some systems; `CONFIG_CPU_DCACHE_WRITETHROUGH` is effectively a correctness knob, not just a performance choice.

## `sources/bpf-next/arch/arm/mm/proc-arm926.S`
- Purpose: ARM926EJ-S backend, the common ARMv5TEJ MMU/cache implementation with suspend support.
- Key symbols/config: `arm926_*`, `cpu_arm926_switch_mm`, `cpu_arm926_set_pte_ext`, suspend/resume helpers, `arm926_crval`. Idle path temporarily disables I-cache and FIQ-masks around WFI.
- Dependencies/integration: Uses `v5tj_early_abort`, `legacy_pabort`, `v4wbi_tlb_fns`, `v4wb_user_fns`, and `cpu_resume_mmu`.
- Risks/study notes: Like ARM925, write-through changes coherence behavior significantly. The idle sequence’s CPSR manipulation is architecture-sensitive and easy to misunderstand when debugging low-power hangs.

## `sources/bpf-next/arch/arm/mm/proc-arm940.S`
- Purpose: ARM940T noMMU MPU backend with whole-cache operations only.
- Key symbols/config: `__arm940_setup` programs separate I/D protection areas, enables cacheability for RAM/FLASH, and sets up default permissions; `define_processor_functions(... nommu=1)`.
- Dependencies/integration: Integrates with noMMU processor tables and `arm940_cache_fns`; no page-table or TLB function tables are exported.
- Risks/study notes: Range cache/DMA operations deliberately degrade to full-cache sweeps because fine-grained maintenance is unavailable. Region setup depends on compile-time memory constants and `pr_val` from `proc-macros.S`.

## `sources/bpf-next/arch/arm/mm/proc-arm946.S`
- Purpose: ARM946E-S noMMU backend, similar to ARM940 but with configurable D-cache size and v5TE metadata.
- Key symbols/config: `CACHE_DSIZE` from `CONFIG_CPU_DCACHE_SIZE`, derived `CACHE_DENTRIES`, `__arm946_setup` programs MPU regions and access permissions for RAM/FLASH/default.
- Dependencies/integration: Uses `nommu_early_abort`, `legacy_pabort`, `arm946_cache_fns`, and shared MPU region helper macros from `proc-macros.S`.
- Risks/study notes: Cache loops depend on `CONFIG_CPU_DCACHE_SIZE`; a wrong Kconfig value would break maintenance. Permission setup is more explicit than ARM940 and worth tracing if user/kernel access bugs appear.

## `sources/bpf-next/arch/arm/mm/proc-arm9tdmi.S`
- Purpose: Minimal noMMU backend for ARM9TDMI and P2001 identifiers.
- Key symbols/config: Runtime helpers are effectively no-ops; `arm9tdmi_proc_info` macro emits CPU metadata only.
- Dependencies/integration: Hooks into noMMU abort/cache table layout and generic `v4_cache_fns`.
- Risks/study notes: The interesting part is platform identification, not execution behavior.

## `sources/bpf-next/arch/arm/mm/proc-fa526.S`
- Purpose: Faraday FA526 MMU backend with custom branch target buffer and scratchpad handling.
- Key symbols/config: `cpu_fa526_switch_mm` flushes BTB and prefetch state, `cpu_fa526_set_pte_ext`, `__fa526_setup` enables ECR, invalidates IScratchpad RAM, and loads domain access `0x1f`.
- Dependencies/integration: Uses `fa_tlb_fns`, `fa_user_fns`, `fa_cache_fns`, `legacy_pabort`, and ARMv3-style PTE encoding.
- Risks/study notes: This file is less template-like than the ARM9 files; BTB invalidation and extra CP15 operations are the architecture-specific details to preserve.

## `sources/bpf-next/arch/arm/mm/proc-feroceon.S`
- Purpose: Marvell Feroceon backend with runtime cache-geometry discovery, optional L2 handling, and range-based maintenance variants.
- Key symbols/config: `cpu_feroceon_proc_init()` computes set/way parameters into `__cache_params_loc`; there are normal and `range_` DMA/cache helpers; `cpu_feroceon_switch_mm` reuses `__flush_whole_cache`; optional `CONFIG_CACHE_FEROCEON_L2` paths clean L2 too.
- Dependencies/integration: Exports either `feroceon_cache_fns` or `feroceon_range_cache_fns` through proc-info entries for different CPU IDs; suspend/resume mirrors ARM926 style.
- Risks/study notes: Range maintenance relies on privileged CP15 range ops bracketed by IRQ masking. The file mixes CPU identification, L1 geometry discovery, and optional L2 policy, so config matrix complexity is high.

## `sources/bpf-next/arch/arm/mm/proc-macros.S`
- Purpose: Shared assembly utility layer for ARM MM/proc backends.
- Key symbols/config: field-access macros (`vma_vm_mm`, `act_mm`, `mmid`, `asid`), control-value macro `crval`, cache-line-size readers, PTE translators (`armv6_set_pte_ext`, `armv3_set_pte_ext`, xscale split macros), MPU helper macros (`pr_sz`, `pr_val`), and `define_processor_functions`.
- Dependencies/integration: Included by nearly every `proc-*.S` file; it encodes the ABI of processor-function tables and the hardware-vs-Linux PTE dual-write convention.
- Risks/study notes: This is the key decoder ring for all assembly backends. The compile-time PTE layout checks show these routines depend on very specific bit assignments in `asm/pgtable.h`.

## `sources/bpf-next/arch/arm/mm/proc-mohawk.S`
- Purpose: Marvell PJ1/Mohawk MMU backend, blending ARM926-like flow with L2-cached page-table handling and extended suspend state.
- Key symbols/config: `cpu_mohawk_switch_mm` ORs `0x18` into TTBR to cache page tables in L2, `cpu_mohawk_do_suspend/resume` saves six CP registers, and `__mohawk_setup` writes CP access control.
- Dependencies/integration: Uses standard ARMv3 PTE encoding, `v4wbi_tlb_fns`, `v4wb_user_fns`, `mohawk_cache_fns`, and `legacy_pabort`.
- Risks/study notes: The L2-cached TTBR convention is architecture-specific and central to correctness/performance. Unlike many siblings, this file assumes MMU paths unconditionally in `switch_mm`.

## `sources/bpf-next/arch/arm/mm/proc-sa110.S`
- Purpose: StrongARM-110 backend with clock-switching control and v4 write-back MMU maintenance.
- Key symbols/config: `cpu_sa110_proc_init/fin` toggle clock switching via CP15 c15 ops, `cpu_sa110_do_idle` forces an uncacheable read then WFI-like idle, `cpu_sa110_switch_mm` calls `v4wb_flush_kern_cache_all`.
- Dependencies/integration: Uses StrongARM-specific hardware assumptions from `<mach/hardware.h>` plus standard `legacy_pabort`, `v4wb_tlb_fns`, `v4wb_user_fns`.
- Risks/study notes: Idle and proc-init/fin have platform-specific clock behavior beyond normal MMU/cache duties, so debugging power issues needs this file, not just generic ARM MM code.

## `sources/bpf-next/arch/arm/mm/proc-sa1100.S`
- Purpose: StrongARM-1100/1110 backend with read-buffer controls and suspend support.
- Key symbols/config: `cpu_sa1100_proc_init()` enables userland read-buffer ops, `cpu_sa1100_switch_mm()` invalidates the read buffer via CP15 c9, suspend/resume save domain/PID/control registers.
- Dependencies/integration: Shares most cache/TLB mechanics with SA110 but uses `v4_mc_user_fns` and emits proc-info for both SA1100 and SA1110.
- Risks/study notes: Read-buffer invalidation is the distinguishing hazard; context-switch correctness depends on it. This file is the right place to study if stale read-buffer behavior shows up.

## `sources/bpf-next/arch/arm/mm/proc-syms.c`
- Purpose: Export glue for architecture MM/cache/TLB symbols to modules.
- Key symbols/config: Exports either concrete single-CPU/single-cache functions or aggregate tables (`processor`, `cpu_cache`, `cpu_user`, `cpu_tlb`) depending on `MULTI_*` build flags.
- Dependencies/integration: Bridges low-level assembly/C helpers into module-visible symbol space.
- Risks/study notes: Build-time topology flags materially change the ABI modules see; consumers may bind to function tables instead of direct symbols.

## `sources/bpf-next/arch/arm/mm/proc-v6.S`
- Purpose: Generic ARMv6 processor shell covering MMU switch, PTE encoding, cache setup, idle/reset, and suspend.
- Key symbols/config: `cpu_v6_switch_mm`, `cpu_v6_set_pte_ext`, `__v6_setup`, `v6_crval`, `cpu_v6_do_suspend/resume`; TTB/PMD flags differ for `ALT_SMP` vs `ALT_UP`, and `CONFIG_PID_IN_CONTEXTIDR` affects context-ID composition.
- Dependencies/integration: Includes `proc-macros.S` for `armv6_mt_table`/`armv6_set_pte_ext`; proc-info wires in `v6wbi_tlb_fns`, `v6_user_fns`, `v6_cache_fns`, and `v6_pabort`.
- Risks/study notes: `__v6_setup` is the generic bring-up path and includes erratum-specific logic (`CONFIG_ARM_ERRATA_364296`). It is the pivot point from architecture-neutral boot code into ARMv6-specific MMU state.

## `sources/bpf-next/arch/arm/mm/proc-v7-2level.S`
- Purpose: ARMv7 short-descriptor MMU primitives shared by v7 backends.
- Key symbols/config: TTBR flag definitions, `cpu_v7_switch_mm`, `cpu_v7_set_pte_ext`, memory attribute encodings in `PRRR`/`NMRR`, `v7_ttb_setup` macro, and `v7_crval`.
- Dependencies/integration: Consumed by higher-level v7 processor support; uses `mmid` macro and optional `CONFIG_PID_IN_CONTEXTIDR`.
- Risks/study notes: `cpu_v7_set_pte_ext` writes both Linux and hardware views of the PTE and flushes only in UP builds (`ALT_UP`). Understanding short-descriptor TEX/C/B encoding here is important for page attribute bugs.

## `sources/bpf-next/arch/arm/mm/proc-v7-3level.S`
- Purpose: ARMv7 LPAE/long-descriptor MMU primitives.
- Key symbols/config: 64-bit TTBR flag definitions, endian-sensitive register aliases (`rpgdl/rpgdh`, `rl/rh`), `cpu_v7_switch_mm`, `cpu_v7_set_pte_ext`, `v7_ttb_setup`, `v7_crval`, MAIR values in `PRRR`/`NMRR`.
- Dependencies/integration: Used when `CONFIG_ARM_LPAE` selects 3-level tables; relies on 64-bit PTE layout and `swapper_pg_dir`/`TTBR1` split logic.
- Risks/study notes: Endianness handling is explicit and easy to miss. The PTE validity/dirty/read-only translation is much thinner than the short-descriptor case because more semantics live directly in the 64-bit PTE.

## `sources/bpf-next/arch/arm/mm/proc-v7-bugs.c`
- Purpose: Runtime Spectre v2 / BHB mitigation selection and installation for ARMv7-class CPUs.
- Key symbols/config: `spectre_v2_get_cpu_fw_mitigation_state()`, per-CPU `harden_branch_predictor_fn`, `spectre_v2_install_workaround()`, `cpu_v7_spectre_v2_init()`, `cpu_v7_spectre_bhb_init()`, `cpu_v7_ca8_ibe()`, `cpu_v7_ca15_ibe()`, `cpu_v7_bugs_init()`.
- Dependencies/integration: Talks to firmware via SMCCC (`SMC`/`HVC`), may replace `cpu_do_switch_mm` with workaround-aware variants, and updates global Spectre state through `spectre_v2_update_state()`.
- Risks/study notes: Mitigation method depends on CPU part, firmware conduit, and optional AUXCR IBE bits; mixed-CPU systems can disagree on BHB method and mark the system vulnerable. This file is policy/orchestration, not low-level cache code, but it directly alters MM switch behavior under hardening configs.
