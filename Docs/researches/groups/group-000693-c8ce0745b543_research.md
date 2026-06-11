## `sources/bpf-next/arch/arm/include/asm/mcpm.h`
Purpose: public ARM MCPM cluster/CPU power-management interface plus C/assembly-shared state layout. Key symbols/config: `MAX_CPUS_PER_CLUSTER`, `MAX_NR_CLUSTERS`, entry-vector/early-poke setters, power APIs (`mcpm_cpu_power_up/down/suspend`, `mcpm_wait_for_cpu_powerdown`), platform callback table `struct mcpm_platform_ops`, sync state structs and fixed byte offsets/macrostates (`CPU_*`, `CLUSTER_*`, `INBOUND_*`). Dependencies/integration: pulls `linux/types.h` and cache-line alignment from `cacheflush.h`; backend platform code registers ops, low-level assembly consumes the offset macros. Risks/study notes: ABI-like layout is fragile because assembly depends on exact field placement and `__CACHE_WRITEBACK_GRANULE`; comments describe important calling-context rules (IRQs disabled, sleepable context, last-man-standing cluster semantics).

## `sources/bpf-next/arch/arm/include/asm/mcs_spinlock.h`
Purpose: ARM-specific contended wait/wake hooks for generic MCS spinlocks. Key symbols/config: `arch_mcs_spin_lock_contended()` uses `smp_mb`, `smp_load_acquire`, and `wfe`; `arch_mcs_spin_unlock_contended()` uses `smp_store_release` and `dsb_sev()`. Dependencies/integration: only active under `CONFIG_SMP`, layered on `asm/spinlock.h`’s barrier and event helpers. Risks/study notes: correctness is entirely memory-ordering dependent; this file only handles contended path behavior, not full lock structure semantics.

## `sources/bpf-next/arch/arm/include/asm/memblock.h`
Purpose: declares early ARM boot memory reservation helpers. Key symbols/config: `arm_memblock_init()` bootstraps memory layout from `machine_desc`; `arm_memblock_steal()` allocates aligned physical memory from memblock early space. Dependencies/integration: consumed by ARM setup/boot code before normal allocator init. Risks/study notes: interface is tiny but high impact because misuse changes physical memory map before MM is live.

## `sources/bpf-next/arch/arm/include/asm/memory.h`
Purpose: central ARM virtual/physical memory layout and translation header for MMU and nommu builds. Key symbols/config: layout constants (`PAGE_OFFSET`, `TASK_SIZE`, module/FDT/vector ranges), `PHYS_OFFSET`/`PHYS_PFN_OFFSET`, patched phys<->virt stubs under `CONFIG_ARM_PATCH_PHYS_VIRT`, helpers like `virt_to_phys`, `phys_to_virt`, `virt_to_idmap`, `virt_addr_valid`, and kernel section symbols. Dependencies/integration: included via `asm/page.h`; ties together KASAN, XIP, LPAE, Thumb-2, idmap aliasing, and inline asm patch tables `.pv_table`. Risks/study notes: this is a dense architecture contract; many macros are only valid for direct-mapped RAM, and the patchable-phys-virt path is especially important because instruction encodings and relocation tables must match assembly-side fixup logic.

## `sources/bpf-next/arch/arm/include/asm/mman.h`
Purpose: ARM hook for W^X enforcement capability reporting. Key symbols/config: `arch_memory_deny_write_exec_supported()` returns true from ARMv6 onward via `cpu_architecture()`. Dependencies/integration: extends `uapi/asm/mman.h` and is used by generic mmap/W^X code. Risks/study notes: simple feature gate, but policy assumes pre-v6 cannot support the needed protection model.

## `sources/bpf-next/arch/arm/include/asm/mmu.h`
Purpose: defines `mm_context_t`, the architecture-private per-mm context. Key symbols/config: MMU build stores ASID or `switch_pending`, `vmalloc_seq`, sigpage/VDSO/FDPIC fields; nommu build stores `end_brk` and FDPIC maps; `ASID_BITS`, `ASID_MASK`, `ASID(mm)` expose ASID packing. Dependencies/integration: consumed by scheduler/MM context-switch code. Risks/study notes: ASID handling and the dual MMU/nommu layout are core to context-switch correctness.

## `sources/bpf-next/arch/arm/include/asm/mmu_context.h`
Purpose: ARM MM context-switch glue around ASIDs, vmalloc synchronization, and cache/TLB side effects. Key symbols/config: `check_vmalloc_seq()`, `check_and_switch_context()`, `init_new_context()`, optional A15 erratum helper, deferred `finish_arch_post_lock_switch()` for non-ASID CPUs, `switch_mm()`, and `enter_lazy_tlb()`. Dependencies/integration: depends on cache type helpers, `cpu_switch_mm()`, cpumasks, preemption control, and generic mm hooks. Risks/study notes: non-ASID path intentionally defers `cpu_switch_mm()` with IRQs disabled to avoid long latencies; `switch_mm()` also couples icache invalidation to thread migration on broadcast-deficient CPUs.

## `sources/bpf-next/arch/arm/include/asm/module.h`
Purpose: ARM module-loader ABI details, especially unwind metadata and PLT trampolines. Key symbols/config: `ELF_SECTION_UNWIND`, PLT sizing macros, `struct plt_entries`, `mod_plt_sec`, `mod_arch_specific`, `get_module_plt()`, `in_module_plt()`, and Thumb-2-aware `kallsyms_symbol_value()`. Dependencies/integration: used by module relocation/loading code and unwind registration. Risks/study notes: function-symbol LSB clearing for Thumb is critical; PLT handling is cache-line-sized and architecture-specific.

## `sources/bpf-next/arch/arm/include/asm/module.lds.h`
Purpose: linker-script fragment reserving module PLT sections when ARM module PLTs are enabled. Key symbols/config: emits empty `.plt` and `.init.plt` sections under `CONFIG_ARM_MODULE_PLTS`. Dependencies/integration: included from module linker scripts so relocation code has named sections to target. Risks/study notes: tiny file, but section presence is part of module-loader expectations.

## `sources/bpf-next/arch/arm/include/asm/mpu.h`
Purpose: register definitions and region bookkeeping for ARM PMSAv7/PMSAv8 MPU-backed kernels. Key symbols/config: MPUIR/MMFR encodings, region attribute bits, alignment/min-size constants, fixed region IDs, `MPU_MAX_REGIONS`, `struct mpu_rgn`, `struct mpu_rgn_info`, global `mpu_rgn_info`, and setup hooks `pmsav7_*`/`pmsav8_*`. Dependencies/integration: used by MPU boot/setup code, especially nommu/M-class style memory protection. Risks/study notes: attribute encodings differ sharply between PMSAv7 and PMSAv8, so the unions matter; several constants are config-sensitive (`CONFIG_SMP`, `CONFIG_CPU_V7M`).

## `sources/bpf-next/arch/arm/include/asm/mtd-xip.h`
Purpose: ARM-specific helper for execute-in-place MTD support. Key symbols/config: includes platform `mach/mtd-xip.h` and defines `xip_iprefetch()` as a block of NOPs to prefill instruction fetch. Dependencies/integration: used by generic MTD XIP code. Risks/study notes: behavior is intentionally minimal and platform-dependent via the machine header.

## `sources/bpf-next/arch/arm/include/asm/neon.h`
Purpose: NEON capability query plus kernel NEON usage API. Key symbols/config: `cpu_has_neon()`, `kernel_neon_begin()`, `kernel_neon_end()`, and the compile-time `BUILD_BUG_ON_MSG` trap when compiling NEON code in the same TU as `kernel_neon_begin()`. Dependencies/integration: tied to `elf_hwcap`/`HWCAP_NEON` and kernel-mode NEON save/restore code elsewhere. Risks/study notes: the compilation-unit separation rule is the main thing to remember; it exists to stop the compiler from moving NEON instructions outside protected regions.

## `sources/bpf-next/arch/arm/include/asm/nwflash.h`
Purpose: tiny board/flash command constant header. Key symbols/config: `CMD_WRITE_DISABLE`, `CMD_WRITE_ENABLE`, `CMD_WRITE_BASE64K_ENABLE`. Dependencies/integration: likely consumed by legacy NetWinder flash driver code. Risks/study notes: no context here beyond command values; treat as hardware ABI constants.

## `sources/bpf-next/arch/arm/include/asm/opcodes-sec.h`
Purpose: emits secure-monitor-call opcode sequences in an instruction-set-neutral way. Key symbols/config: `__SMC(imm4)` wraps `__inst_arm_thumb32()` with ARM and Thumb encodings. Dependencies/integration: builds directly on `asm/opcodes.h` opcode injection helpers. Risks/study notes: immediate width is only 4 bits; these macros bypass normal assembler mnemonic support.

## `sources/bpf-next/arch/arm/include/asm/opcodes-virt.h`
Purpose: virtualization-extension opcode emitters. Key symbols/config: `__HVC(imm16)`, `__ERET`, `__MSR_ELR_HYP(regnum)` with explicit ARM/Thumb encodings. Dependencies/integration: used by hyp-mode/virt code that may need unsupported or flag-independent instruction emission. Risks/study notes: encoding macros are low-level; callers must already understand trap/hyp semantics.

## `sources/bpf-next/arch/arm/include/asm/opcodes.h`
Purpose: core opcode representation, endianness conversion, Thumb-size detection, and inline opcode emission framework. Key symbols/config: canonical/memory conversion helpers (`__opcode_to_mem_*`, `__mem_to_opcode_*`), Thumb composition/splitting macros, `__inst_arm`, `__inst_thumb16/32`, arm-vs-thumb selection wrappers, and `arm_check_condition()`. Dependencies/integration: shared by probes, uprobes, text patching, and virtualization/secure opcode wrappers; depends on endianness config and both C/asm consumers. Risks/study notes: canonical representation intentionally overlaps ARM and Thumb, so callers must track ISA separately; BE32 Thumb-32 support is partial by design.

## `sources/bpf-next/arch/arm/include/asm/outercache.h`
Purpose: abstract interface to optional outer/L2 cache controller operations. Key symbols/config: `struct outer_cache_fns`, global `outer_cache`, and wrappers like `outer_inv_range`, `outer_clean_range`, `outer_flush_range`, `outer_flush_all`, `outer_disable`, `outer_resume`. Dependencies/integration: used by cache/TLB/power code; backend populates function table for controllers like L2C. Risks/study notes: wrappers silently no-op when unsupported; `outer_flush_all()`/`outer_disable()` comments note strict atomicity/interrupt constraints.

## `sources/bpf-next/arch/arm/include/asm/page-nommu.h`
Purpose: nommu page-type definitions and trivial page ops. Key symbols/config: `clear_page`, `copy_page`, `copy_user_page`, plus raw typedefs/macros for `pte_t`, `pmd_t`, `pgd_t`, `pgprot_t`. Dependencies/integration: included by `page.h` for non-MMU builds. Risks/study notes: purely type and memcpy/memset shims; no real hardware page-table semantics exist here.

## `sources/bpf-next/arch/arm/include/asm/page.h`
Purpose: top-level ARM page abstraction choosing MMU vs nommu paths and CPU-specific user page copy/clear routines. Key symbols/config: selection logic for `_USER`/`MULTI_USER`, `struct cpu_user_fns`, declarations for per-CPU copy/clear implementations, `copy_user_highpage`, `clear_user_highpage`, `copy_page`, page-table type includes, and `VMA_DATA_DEFAULT_FLAGS`. Dependencies/integration: central include point before `memory.h`; ties together CPU cache models, LPAE/non-LPAE pgtable types, and kuser helper presence. Risks/study notes: CPU model selection via config is brittle and compile-time checked; on MMU builds, user highpage operations are architecture-tuned and not interchangeable.

## `sources/bpf-next/arch/arm/include/asm/pci.h`
Purpose: ARM PCI arch hooks and exported minima. Key symbols/config: `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_assign_all_busses()`, optional `pci_proc_domain()`, `HAVE_PCI_MMAP`, and `pcibios_report_status()`. Dependencies/integration: depends on machine PCI support via `asm/mach/pci.h`. Risks/study notes: thin wrapper layer; real policy is platform code.

## `sources/bpf-next/arch/arm/include/asm/percpu.h`
Purpose: ARM per-CPU offset storage in TPIDRPRW instead of generic memory lookup. Key symbols/config: `set_my_cpu_offset()`, `__my_cpu_offset()`, `current_stack_pointer`, ARMv6/SMP alternative patching, and fallback behavior when `CONFIG_SMP` is off. Dependencies/integration: hooks generic percpu accessors; uses CP15 TPIDRPRW and altinstruction sections. Risks/study notes: the inline asm includes SMP-on-UP alternative paths and relocation-sensitive loads of `__per_cpu_offset`; very architecture-specific.

## `sources/bpf-next/arch/arm/include/asm/perf_event.h`
Purpose: helper to synthesize caller register state for perf sampling. Key symbols/config: `perf_arch_fetch_caller_regs()` fills PC, frame pointer, SP, CPSR. Dependencies/integration: used by perf on ARM when capturing kernel caller context. Risks/study notes: CPSR is hard-coded to `SVC_MODE`, so it is a constructed kernel-mode frame, not raw hardware state.

## `sources/bpf-next/arch/arm/include/asm/pgalloc.h`
Purpose: ARM page-table allocation and PMD/PTE population helpers. Key symbols/config: `_PAGE_USER_TABLE`, `_PAGE_KERNEL_TABLE`, `PGD_SIZE`, `pud_populate()`, `pgd_alloc/free()`, PTE cleaning via `clean_pte_table()`, `pte_alloc_one[_kernel]()`, `__pmd_populate()`, `pmd_populate[_kernel]()`. Dependencies/integration: depends on `pgtable-hwdef`, cache/TLB flushing, and generic pgalloc helpers. Risks/study notes: classic 2-level ARM uses split Linux/hardware PTE tables and duplicated PMD entries; forgetting `clean_pte_table()` or `flush_pmd_entry()` would break HW page-walk visibility.

## `sources/bpf-next/arch/arm/include/asm/pgtable-2level-hwdef.h`
Purpose: hardware bit definitions for short-descriptor ARMv4-v7 page tables. Key symbols/config: PMD section/table bits, domain/protection bits, cacheability encodings, PTE type/AP/TEX/shared/ng bits, and `PHYS_MASK`. Dependencies/integration: consumed by classic non-LPAE page-table code. Risks/study notes: several names overload behavior across CPU generations (`APX`, `COHERENT`, TEX meanings), so code using these must know target architecture semantics.

## `sources/bpf-next/arch/arm/include/asm/pgtable-2level-types.h`
Purpose: C types for classic 2-level page tables. Key symbols/config: `pteval_t`/`pmdval_t` as `u32`, optional strict type-check wrappers, `pgd_t` as two-entry array, value/extractor macros. Dependencies/integration: used by non-LPAE `page.h`/`pgtable.h`. Risks/study notes: `pgd_t` array-of-two reflects the folded Linux-vs-hardware representation and is easy to mishandle if treated like a scalar.

## `sources/bpf-next/arch/arm/include/asm/pgtable-2level.h`
Purpose: classic ARM Linux page-table layout and software PTE-bit definitions atop short descriptors. Key symbols/config: table geometry (`PTRS_PER_*`, shifts/sizes), Linux-only PTE flags (`L_PTE_*`), memory-type encodings (`L_PTE_MT_*`), trivial folded-PUD helpers, PMD manipulation helpers, and `set_pte_ext()`. Dependencies/integration: sits between generic MM and ARM-specific hardware walker layout; relies on `cpu_set_pte_ext()` and cache/TLB helpers. Risks/study notes: the “Linux PTE + hardware PTE” stacked layout is the key study point, especially emulated dirty/young bits and the noted stale-TLB behavior when clearing young bits.

## `sources/bpf-next/arch/arm/include/asm/pgtable-3level-hwdef.h`
Purpose: hardware bit definitions for ARM LPAE 3-level page tables. Key symbols/config: table/section bits for PUD/PMD/PTE, shareability/cacheability/AP/XN bits, 40-bit `PHYS_MASK`, TTBR1 split sizing, and TTBCR register fields. Dependencies/integration: used by LPAE pgtable code and PAN/uaccess logic. Risks/study notes: this header encodes both page-table format and TTBCR split policy; `TTBR1_OFFSET/SIZE` is especially important for how user/kernel tables share the address space.

## `sources/bpf-next/arch/arm/include/asm/pgtable-3level-types.h`
Purpose: C types for LPAE page tables. Key symbols/config: `pteval_t`, `pmdval_t`, `pgdval_t` as `u64`, optional strict wrappers, scalar `pgd_t`. Dependencies/integration: used by all LPAE MM code. Risks/study notes: contrast with 2-level types; all entries are scalar 64-bit descriptors.

## `sources/bpf-next/arch/arm/include/asm/pgtable-3level.h`
Purpose: Linux-side LPAE page-table geometry, software PTE/PMD bits, and PMD/PTE helpers. Key symbols/config: sizes/shifts, hugetlb constants, `L_PTE_*` and `L_PMD_*` flags, `pte_same()`, `pte_huge()`/`pmd_trans_huge()`, PMD bit-manipulation helpers, `set_pmd_at()`, `pmd_modify()`, and `pmd_mkinvalid()`. Dependencies/integration: used by generic MM on LPAE ARM, with heavy coupling to `cpu_set_pte_ext()` and hardware `PTE_EXT_NG` behavior. Risks/study notes: this file documents a subtle hugetlb comparison fix via masking `PTE_EXT_NG`; PMD writable/dirty semantics are software-emulated and encoded through AP bits.

## `sources/bpf-next/arch/arm/include/asm/pgtable-hwdef.h`
Purpose: config switch between LPAE and classic hardware page-table bit headers. Key symbols/config: includes either `pgtable-3level-hwdef.h` or `pgtable-2level-hwdef.h`. Dependencies/integration: umbrella include for ARM page-table code. Risks/study notes: no logic beyond build-time selection.

## `sources/bpf-next/arch/arm/include/asm/pgtable-nommu.h`
Purpose: nommu stubs for pgtable interfaces expected by generic code. Key symbols/config: trivial `pgd_*` predicates, `PGDIR_*`, all-zero page protections, `swapper_pg_dir`, `pgprot_*` no-op transforms, `VMALLOC_*`, and dummy assembler TLB/user-function symbols. Dependencies/integration: enables generic VM code to build on nommu ARM. Risks/study notes: semantics are intentionally fake; callers must not assume real MMU behavior exists.

## `sources/bpf-next/arch/arm/include/asm/pgtable.h`
Purpose: top-level ARM page-table API, protection encodings, swap-entry encoding, and TLB-visible PTE helpers. Key symbols/config: MMU/nommu split, vmalloc range, user/kernel `pgprot_*`, `PAGE_*` macros, `pte_*` accessors/modifiers, swap entry layout (`__SWP_*`), unmapped-area hooks, and global `swapper_pg_dir`. Dependencies/integration: unifies the chosen 2-level/3-level backend with generic Linux MM. Risks/study notes: protection bits are software-level abstractions later mapped to hardware; swap encoding packs exclusivity into a borrowed PTE bit, so layout changes are ABI-sensitive.

## `sources/bpf-next/arch/arm/include/asm/probes.h`
Purpose: architecture-private instruction-analysis object for kprobes/uprobes-style probing. Key symbols/config: `probes_opcode_t`, handler typedefs, `struct arch_probes_insn`, `MAX_STACK_SIZE`. Dependencies/integration: shared by ARM probes and uprobes machinery. Risks/study notes: `stack_space`/`register_usage_flags` express decoded instruction side effects; comments note unsupported probing of instructions with unbounded/complex stack effects.

## `sources/bpf-next/arch/arm/include/asm/proc-fns.h`
Purpose: dispatch table for CPU-specific low-level operations such as abort handling, reset, idle, page-table switching, and PTE writes. Key symbols/config: `struct processor`, single-CPU vs multi-CPU vtable setup, exported macros/functions like `cpu_proc_init`, `cpu_reset`, `cpu_set_pte_ext`, `cpu_switch_mm`, `cpu_get_pgd()`, `cpu_get_ttbcr()`, `cpu_set_ttbcr()`. Dependencies/integration: heavily used across MM, boot, suspend, and trap code; `asm/glue-proc.h` selects implementation families. Risks/study notes: comment explicitly says assembly depends on struct layout; big.LITTLE hardened branch predictor path constrains some function pointers to match across CPUs.

## `sources/bpf-next/arch/arm/include/asm/processor.h`
Purpose: task/thread execution-state helpers and lightweight CPU utility macros. Key symbols/config: `STACK_TOP`, `thread_struct`, `start_thread()`, `task_pt_regs()`, saved PC/SP/FP accessors, `prefetch`/`prefetchw`, and `__ALT_SMP_ASM`. Dependencies/integration: used by exec, scheduler, and low-level task setup; depends on ptrace register definitions and personality flags. Risks/study notes: `start_thread()` has nuanced FDPIC, Thumb, BE8, and 26-bit-mode handling, making it an important ABI boundary for exec.

## `sources/bpf-next/arch/arm/include/asm/procinfo.h`
Purpose: describes CPU identification records emitted by assembly for boot-time processor selection. Key symbols/config: `struct proc_info_list` with CPUID masks, MMU flags, cache flush hook, names, hwcaps, and vtables. Dependencies/integration: populated by `arch/arm/mm/proc-*.S` and read during early boot. Risks/study notes: comment stresses the layout is defined by assembly, not C; treat it as a fixed binary contract.

## `sources/bpf-next/arch/arm/include/asm/prom.h`
Purpose: DT/FDT machine discovery hooks. Key symbols/config: `setup_machine_fdt()` and `arm_dt_init_cpu_maps()` under `CONFIG_OF`, with no-op fallbacks otherwise. Dependencies/integration: boot code uses this when booting from flattened device tree. Risks/study notes: intentionally minimal facade around OF-specific boot logic.

## `sources/bpf-next/arch/arm/include/asm/psci.h`
Purpose: exposes PSCI-backed SMP operations and availability probe. Key symbols/config: `psci_smp_ops`, `psci_smp_available()` gated by `CONFIG_SMP && CONFIG_ARM_PSCI`. Dependencies/integration: platform SMP init can switch to PSCI method. Risks/study notes: simple capability surface; real logic lives in PSCI implementation code.

## `sources/bpf-next/arch/arm/include/asm/ptdump.h`
Purpose: ARM page-table dump/check interface, optionally with debugfs export. Key symbols/config: `addr_marker`, `ptdump_info`, `ptdump_walk_pgd()`, `ptdump_debugfs_register()`, `ptdump_check_wx()`, and `arm_debug_checkwx()`. Dependencies/integration: tied to `CONFIG_ARM_PTDUMP_CORE`, `CONFIG_ARM_PTDUMP_DEBUGFS`, and `CONFIG_ARM_DEBUG_WX`. Risks/study notes: W^X checking is wired through this header; `EFI_RUNTIME_MAP_END` is locally defined for debugfs reporting.

## `sources/bpf-next/arch/arm/include/asm/ptrace.h`
Purpose: ARM saved-register format and many execution-state predicates/helpers. Key symbols/config: `struct pt_regs`, `svc_pt_regs`, `user_mode`, `thumb_mode`, `isa_mode`, `valid_user_regs()`, `regs_get_register()`, `current_pt_regs()`, `it_advance()`, syscall trace hooks, and frame-pointer selection depending on Thumb-2. Dependencies/integration: core ABI surface for traps, signals, ptrace, syscall entry, and stack unwinding. Risks/study notes: CPSR sanitization in `valid_user_regs()` is security-sensitive; IT-state advancement logic is subtle and Thumb-specific.

## `sources/bpf-next/arch/arm/include/asm/seccomp.h`
Purpose: ARM seccomp arch identity constants. Key symbols/config: `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`. Dependencies/integration: feeds generic seccomp/audit code. Risks/study notes: straightforward ABI identification.

## `sources/bpf-next/arch/arm/include/asm/sections.h`
Purpose: declares ARM-specific linker section boundaries and helpers to test whether an address lies in entry/idmap text. Key symbols/config: `_exiprom`, `__idmap_text_*`, `__entry_text_*`, `in_entry_text()`, `in_idmap_text()`. Dependencies/integration: used by unwind/trap/stacktrace code; actual symbols come from linker script. Risks/study notes: address-range helpers rely on linker-script correctness.

## `sources/bpf-next/arch/arm/include/asm/secure_cntvoff.h`
Purpose: declaration for secure virtual counter offset initialization. Key symbols/config: `secure_cntvoff_init()`. Dependencies/integration: likely used during timer/virtualization init on platforms where secure world must set CNTVOFF. Risks/study notes: no behavior visible here, only the integration hook.

## `sources/bpf-next/arch/arm/include/asm/semihost.h`
Purpose: minimal semihosting console output helper for early UART-like output. Key symbols/config: `SEMIHOST_SWI` differs for Thumb-2 vs ARM, `smh_putc()` issues `svc` with semihost op 3. Dependencies/integration: used by semihosted earlycon/debug paths. Risks/study notes: assumes semihosting ABI and clobbers `r0/r1`; extremely environment-specific.

## `sources/bpf-next/arch/arm/include/asm/set_memory.h`
Purpose: declares runtime page-permission mutators for MMU builds. Key symbols/config: `set_memory_ro/rw/x/nx/valid`, with no-op stubs when `CONFIG_MMU` is off. Dependencies/integration: used by module/text patching/W^X code. Risks/study notes: `set_memory_valid()` is only declared for MMU case in this snippet; callers must handle nommu stubs carefully.

## `sources/bpf-next/arch/arm/include/asm/setup.h`
Purpose: ARM early-boot setup declarations and tag registration helpers. Key symbols/config: `__tag`, `__tagtable`, `arm_add_memory()`, `early_print()`, `save_atags()`, `paging_init()`, `early_mm_init()`, `adjust_lowmem_bounds()`, `setup_dma_zone()`, and optional VGA screen info. Dependencies/integration: central to ATAG/FDT-era boot flow and machine descriptor setup. Risks/study notes: `__tagtable` places metadata into `.taglist.init`, so ordering/section retention matter.

## `sources/bpf-next/arch/arm/include/asm/shmparam.h`
Purpose: defines ARM shared-memory attach alignment requirement. Key symbols/config: `SHMLBA` as `4 * PAGE_SIZE`, `__ARCH_FORCE_SHMLBA`. Dependencies/integration: used by SysV SHM `shmat` alignment logic. Risks/study notes: comment ties the choice to virtually indexed cache aliasing.

## `sources/bpf-next/arch/arm/include/asm/signal.h`
Purpose: ARM signal-set ABI details plus arch work helpers. Key symbols/config: `_NSIG`/`sigset_t`, `__ARCH_UAPI_SA_FLAGS`, `__ARCH_HAS_SA_RESTORER`, and declarations for `do_rseq_syscall()`/`do_work_pending()`. Dependencies/integration: layered over `uapi/asm/signal.h` and `sigcontext.h`; used in signal delivery and syscall-exit paths. Risks/study notes: signal ABI sizing is fixed here; `do_work_pending()` ties thread flags to return-to-user processing.

## `sources/bpf-next/arch/arm/include/asm/simd.h`
Purpose: lightweight safe-use wrapper for kernel-mode NEON/SIMD. Key symbols/config: `may_use_simd()`, `DEFINE_LOCK_GUARD_0(ksimd, ...)`, `scoped_ksimd()`. Dependencies/integration: builds on `neon.h`, IRQ/preempt context checks, and cleanup-based scoped guards. Risks/study notes: only says when SIMD may be entered; callers still need the right compilation-unit separation from `neon.h`.

## `sources/bpf-next/arch/arm/include/asm/smp.h`
Purpose: core ARM SMP declarations for CPU bring-up, IPI handling, and platform SMP ops. Key symbols/config: `raw_smp_processor_id()`, `handle_IPI()`, `smp_init_cpus()`, `set_smp_ipi_range()`, `secondary_start_kernel()`, `struct secondary_data`, `struct smp_operations`, `CPU_METHOD_OF_DECLARE`, `smp_set_ops()`. Dependencies/integration: central scheduler/boot interface for platform SMP backends and OF CPU methods. Risks/study notes: `secondary_data` layout feeds low-level secondary boot code; hotplug members are optional and platform-provided.

## `sources/bpf-next/arch/arm/include/asm/smp_plat.h`
Purpose: ARM SMP/platform utility helpers around topology, CPUID, broadcast requirements, and logical CPU mapping. Key symbols/config: `is_smp()`, `smp_cpuid_part()`, `tlb_ops_need_broadcast()`, `cache_ops_need_broadcast()`, `cpu_logical_map()`, `get_logical_index()`, `struct mpidr_hash`, and platform capability probes. Dependencies/integration: used by MM/cache, boot, and scheduler topology code. Risks/study notes: broadcast requirements come from CPUID MMFR3 fields; `mpidr_hash` layout is consumed by assembly sleep code.

## `sources/bpf-next/arch/arm/include/asm/smp_scu.h`
Purpose: SCU (Snoop Control Unit) helper API for Cortex-A9 style SMP systems. Key symbols/config: power-mode constants, `scu_a9_has_base()`, `scu_a9_get_base()`, optional SCU control APIs, and `scu_enable()`. Dependencies/integration: used during SMP bring-up and power management on SCU-based platforms. Risks/study notes: most functionality compiles to stubs without `CONFIG_HAVE_ARM_SCU`; A9-specific CBAR/CP15 access is hardcoded.

## `sources/bpf-next/arch/arm/include/asm/smp_twd.h`
Purpose: register offsets and control bits for the per-CPU TWD timer/watchdog. Key symbols/config: `TWD_TIMER_*`, `TWD_WDOG_*`, `TWD_TIMER_CONTROL_*`. Dependencies/integration: used by ARM local timer/watchdog drivers. Risks/study notes: pure MMIO register ABI constants.

## `sources/bpf-next/arch/arm/include/asm/sparsemem.h`
Purpose: ARM defaults for sparsemem physical addressing geometry. Key symbols/config: default `MAX_PHYSMEM_BITS` 36 and `SECTION_SIZE_BITS` 28 unless overridden by machine memory header. Dependencies/integration: generic sparsemem config picks these up. Risks/study notes: mismatch with actual platform map would break sparse section sizing, so platform overrides matter.

## `sources/bpf-next/arch/arm/include/asm/spectre.h`
Purpose: ARM Spectre/BHB mitigation state enums and hooks. Key symbols/config: vulnerability state enums, method bitmasks (`BPIALL`, `ICIALLU`, `SMC`, `HVC`, `LOOP8`), `spectre_v2_update_state()`, `spectre_bhb_update_vectors()`, and CPU-specific bug-init helpers. Dependencies/integration: ties into generic CPU vulnerability reporting and vector patching. Risks/study notes: method bitmasks are combinable; vector update suggests runtime patching of exception vectors.

## `sources/bpf-next/arch/arm/include/asm/spinlock.h`
Purpose: ARMv6+ ticket spinlock and rwlock implementations using `ldrex/strex`, `wfe`, and `sev`. Key symbols/config: `WFE`, `SEV`, `dsb_sev()`, `arch_spin_*`, `arch_read/write_*`, contention detection, and UP-vs-SMP alternative patching. Dependencies/integration: architecture backend for generic raw spinlock/rwlock APIs; depends on `spinlock_types.h`, barriers, and processor macros. Risks/study notes: memory barriers are explicit and required; Thumb-2 conditional `wfe` encoding is carefully crafted for alt-SMP patching, which is a good study point.

## `sources/bpf-next/arch/arm/include/asm/spinlock_types.h`
Purpose: raw ARM spinlock/rwlock type layout. Key symbols/config: `TICKET_SHIFT`, `arch_spinlock_t` with `owner/next` ticket halves and endian-aware layout, unlocked initializers, and simple `arch_rwlock_t`. Dependencies/integration: consumed by `spinlock.h` and generic raw spinlock code. Risks/study notes: ticket field order changes under `__ARMEB__`, so direct layout assumptions are unsafe outside this API.

## `sources/bpf-next/arch/arm/include/asm/stackprotector.h`
Purpose: ARM stack-canary boot initialization. Key symbols/config: global `__stack_chk_guard`, `boot_init_stack_canary()`, `CONFIG_STACKPROTECTOR_PER_TASK`. Dependencies/integration: writes per-task canary and optionally legacy global guard during early boot/non-returning init paths. Risks/study notes: comment explains why ARM normally uses a global guard unless a GCC plugin/per-task mode rewrites accesses.

## `sources/bpf-next/arch/arm/include/asm/stacktrace.h`
Purpose: ARM stack frame representation and unwinder entry helpers. Key symbols/config: `struct stackframe`, `on_thread_stack()`, `arm_get_current_stackframe()`, `unwind_frame()`, `walk_stackframe()`, `dump_backtrace()`. Dependencies/integration: tied to ptrace regs, section-range helpers, kretprobes, and frame-pointer unwinder config. Risks/study notes: `fp` means `r7` on Thumb-2 and `r11` otherwise; entry-text detection influences unwinder behavior.

## `sources/bpf-next/arch/arm/include/asm/string.h`
Purpose: declares ARM-optimized string/memory routines and KASAN/FORTIFY interactions. Key symbols/config: `strchr/strrchr`, `memcpy/memmove/memchr/memset`, `memset32`, `memset64`, and KASAN non-instrumented alias redirection to `__mem*`. Dependencies/integration: architecture overrides for libc-like routines, especially for non-instrumented objects. Risks/study notes: the KASAN section is important because it intentionally disables fortify builtins and rewires calls to raw implementations.

## `sources/bpf-next/arch/arm/include/asm/suspend.h`
Purpose: suspend/resume entry points and save-area helper definitions. Key symbols/config: `struct sleep_save_sp`, `cpu_resume*()`, `cpu_suspend()`, `__cpu_suspend_save()`. Dependencies/integration: used by ARM suspend code and low-level resume assembly. Risks/study notes: save-pointer handling is physical-address aware, so coordination with assembly is likely tight.

## `sources/bpf-next/arch/arm/include/asm/swab.h`
Purpose: ARM byte-swap intrinsics using `rev`/`rev16` on ARMv6+. Key symbols/config: `__arch_swahb32`, `__arch_swab16`, `__arch_swab32`. Dependencies/integration: architecture override for generic byteorder/swab helpers. Risks/study notes: only available from ARMv6 onward in this header.

## `sources/bpf-next/arch/arm/include/asm/switch_to.h`
Purpose: wraps low-level task context switch with ARM-specific pre/post requirements. Key symbols/config: `__complete_pending_tlbi()` on preemptible SMP v7, `__switch_to()`, and `switch_to(prev,next,last)` updating `__entry_task` when needed. Dependencies/integration: scheduler context-switch path; depends on TLB semantics and percpu entry-task state. Risks/study notes: the TLB completion barrier before migration is the main subtlety.

## `sources/bpf-next/arch/arm/include/asm/sync_bitops.h`
Purpose: UP-safe-but-SMP-ordered bit operations for Xen/external concurrency cases. Key symbols/config: `sync_*bit` aliases, ordered test-and-set/clear/change declarations, and `arch_sync_cmpxchg()` wrapping relaxed cmpxchg with full barriers. Dependencies/integration: used where CONFIG_SMP cannot be assumed but ordering against external agents matters. Risks/study notes: distinction between unordered aliases and fully ordered variants is intentional and easy to misuse.

## `sources/bpf-next/arch/arm/include/asm/syscall.h`
Purpose: ARM syscall number/argument/result accessors for generic tracing/seccomp/audit code. Key symbols/config: `NR_syscalls`, `syscall_get_nr`, OABI detection, rollback/error/return-value setters, syscall-number mutation, argument getters/setters, and arch ID. Dependencies/integration: depends on `thread_info->abi_syscall`, OABI/EABI config, and `pt_regs` layout. Risks/study notes: skipping a syscall by setting nr to `-1` requires explicitly setting return value to `-ENOSYS`; OABI masking rules are a key ABI detail.

## `sources/bpf-next/arch/arm/include/asm/syscalls.h`
Purpose: declarations for ARM-specific syscall entry points, especially OABI compatibility shims. Key symbols/config: `sys_sigreturn`, `sys_rt_sigreturn`, `sys_arm_fadvise64_64`, many `sys_oabi_*` wrappers, and old ABI struct forward declarations. Dependencies/integration: implemented in arch/arm syscall glue and compat paths. Risks/study notes: mostly ABI surface; OABI support significantly expands syscall translation complexity.

## `sources/bpf-next/arch/arm/include/asm/system_info.h`
Purpose: exports basic system identity fields and CPU architecture numbering. Key symbols/config: `CPU_ARCH_*` enum-like macros, globals like `system_rev`, `system_serial*`, and `cpu_architecture()`. Dependencies/integration: queried by feature gates such as W^X support. Risks/study notes: architecture constants are ARM-specific historical numbering, not Linux generic CPU IDs.

## `sources/bpf-next/arch/arm/include/asm/system_misc.h`
Purpose: assorted CPU/system-control declarations, including idle and branch-predictor hardening. Key symbols/config: `cpu_init()`, `soft_restart()`, `arm_pm_idle`, per-CPU `harden_branch_predictor_fn`, `harden_branch_predictor()`, and `user_debug` flags. Dependencies/integration: used by reboot/idle/trap/debug paths. Risks/study notes: predictor hardening uses per-CPU function pointers, so initialization ordering matters.

## `sources/bpf-next/arch/arm/include/asm/tcm.h`
Purpose: TCM (ITCM/DTCM) section annotations and allocator/setup hooks. Key symbols/config: `__tcmdata`, `__tcmconst`, `__tcmfunc`, `__tcmlocalfunc`, `tcm_alloc/free`, presence probes, and `tcm_init()`. Dependencies/integration: linker script places `.tcm.*`; runtime code can allocate/use tightly coupled memory if `CONFIG_HAVE_TCM`. Risks/study notes: long-call annotation on `__tcmfunc` matters because callers may be outside TCM address range.

## `sources/bpf-next/arch/arm/include/asm/text-patching.h`
Purpose: declarations for runtime and early text patching helpers. Key symbols/config: `patch_text()`, `__patch_text_real()`, inline wrappers `__patch_text()` and `__patch_text_early()` choosing remapped vs direct patching. Dependencies/integration: used by alternatives, bug mitigations, and vector/text runtime updates. Risks/study notes: the `remap` flag is the key difference between normal and very-early patching safety.

## `sources/bpf-next/arch/arm/include/asm/therm.h`
Purpose: legacy NetWinder thermostat/fan IOCTL ABI and data struct. Key symbols/config: `CMD_*` numbers, fan mode constants, `struct therm { hi, lo; }`. Dependencies/integration: consumed by a board-specific thermometer driver. Risks/study notes: purely userspace-visible ABI constants.

## `sources/bpf-next/arch/arm/include/asm/thread_info.h`
Purpose: defines low-level per-thread storage and thread flags for ARM. Key symbols/config: thread stack sizing/alignment, `struct cpu_context_save`, `struct thread_info` with CPU/domain/context/TLS/FP/VFP state, saved FP/SP/PC helpers, iWMMXt/VFP hooks, and the `TIF_*` / `_TIF_*` flag bit layout including `_TIF_WORK_MASK`. Dependencies/integration: fundamental to entry code, scheduler, TLS, syscall tracing, seccomp, and FPU state management. Risks/study notes: comments explicitly warn that changing flag layout breaks assembly; stack size grows under KASAN.

## `sources/bpf-next/arch/arm/include/asm/thread_notify.h`
Purpose: notifier-chain wrapper for thread lifecycle events. Key symbols/config: `thread_register_notifier()`, `thread_unregister_notifier()`, `thread_notify()`, and event reasons `THREAD_NOTIFY_*`. Dependencies/integration: hooks architecture-specific thread state users into switch/copy/exit/flush events. Risks/study notes: thin API; semantics live in notifier consumers.

## `sources/bpf-next/arch/arm/include/asm/timex.h`
Purpose: ARM cycle counter/time entropy wrappers. Key symbols/config: `cycles_t`, `get_cycles()` via `read_current_timer()`, `random_get_entropy()`. Dependencies/integration: used by timekeeping and entropy helpers. Risks/study notes: `get_cycles()` returns 0 on timer read failure.

## `sources/bpf-next/arch/arm/include/asm/tlb.h`
Purpose: ARM integration of generic TLB gather with ARM page-table peculiarities. Key symbols/config: `__pte_free_tlb()` adjusts range for classic 2-level tables mapping two 1MB PMDs per PTE page; `__pmd_free_tlb()` only matters on LPAE; nommu path stubs out flushing. Dependencies/integration: used during unmap/free page-table teardown. Risks/study notes: classic ARM’s split/hardware PTE-table layout leaks into gather range accounting here.

## `sources/bpf-next/arch/arm/include/asm/tlbflush.h`
Purpose: large ARM TLB/branch-predictor flush framework covering multiple CPU TLB models. Key symbols/config: TLB capability flags, model selection (`_TLB`, `MULTI_TLB`), `cpu_tlb_fns`, local/global flush helpers for all/mm/page/kernel range, branch predictor flushes, PMD entry clean/flush helpers, and erratum 798181 hook. Dependencies/integration: central MM/cache/TLB backend; tied to CP15 ops, cpumasks, ASIDs, barriers, outer-cache quirks, and per-CPU TLB implementations. Risks/study notes: this is one of the most architecture-dense headers; the flag-combination macro machinery generates optimized code paths, and barrier selection differs between local/nonshareable and SMP/shareable operations.

## `sources/bpf-next/arch/arm/include/asm/tls.h`
Purpose: ARM TLS register switching support for hardware, emulated, and software TLS schemes. Key symbols/config: assembly macros `switch_tls_*`, config-derived `tls_emu`/`has_tls_reg`/`defer_tls_reg_update`, and C helpers `set_tls()`, `get_tpuser()`, `set_tpuser()`, `flush_tls()`. Dependencies/integration: used on context switch and user TLS setup; depends on TPIDRURO/TPIDRURW availability, kuser helpers, and SMP behavior. Risks/study notes: deferred hardware register update on SMP is subtle; comments explain the ordering between `thread_info` shadow state and CP15 TLS registers.

## `sources/bpf-next/arch/arm/include/asm/topology.h`
Purpose: wires ARM CPU-topology/frequency-invariance helpers into generic scheduler hooks. Key symbols/config: scheduler macro overrides for freq scale/capacity/HW pressure/topology update, or empty init/store stubs when topology support is off. Dependencies/integration: ties ARM topology code into generic `arch_topology`. Risks/study notes: BL switcher disables frequency invariance override.

## `sources/bpf-next/arch/arm/include/asm/traps.h`
Purpose: undefined-instruction hook registration and trap entry declarations. Key symbols/config: `struct undef_hook`, `register_undef_hook()`, `__in_irqentry_text()`, and many asmlinkage trap handlers like `do_undefinstr`, `arm_syscall`, `baddataabort`, `handle_bad_stack`. Dependencies/integration: core exception handling surface; used by iWMMXt/VFP/other undef consumers and backtrace code. Risks/study notes: `undef_hook` matching uses both instruction and CPSR masks, so handler specificity matters.

## `sources/bpf-next/arch/arm/include/asm/uaccess-asm.h`
Purpose: assembly-side user-access safety helpers, range checks, PAN/domain toggles, and entry/exit save/restore macros. Key symbols/config: `csdb`, `check_uaccess`, `uaccess_mask_range_ptr`, `uaccess_enable/disable`, `uaccess_entry/exit`, and config-conditioned DACR/TTBCR handling for SW PAN or TTBR0 PAN. Dependencies/integration: used from low-level assembly copy/get/put-user paths and exception entry code. Risks/study notes: Spectre mitigations explicitly null out bad pointers and insert `csdb`; PAN implementation differs materially between domain-based and TTBR0-based schemes.

## `sources/bpf-next/arch/arm/include/asm/uaccess.h`
Purpose: C-side ARM user-memory access layer, including scalar get/put, bulk copy/clear, PAN enable/restore, and fault-tolerant kernel memory helpers. Key symbols/config: `uaccess_save_and_enable()`/`uaccess_restore()`, `uaccess_mask_range_ptr()`, inline `get_user`/`put_user` machinery, asm exception-table load/store helpers, `raw_copy_to/from_user`, `clear_user`, `strncpy_from_user`, `strnlen_user`. Dependencies/integration: couples MMU config, PAN/domain settings, extable fixups, Spectre mitigations, and architecture copy routines. Risks/study notes: this is security-critical code; note the difference between checked and nocheck variants, the explicit zeroing-on-fault behavior, and the architecture-dependent halfword/dword assembly paths.

## `sources/bpf-next/arch/arm/include/asm/ucontext.h`
Purpose: ARM userspace signal/ucontext ABI, including coprocessor save areas. Key symbols/config: `struct ucontext`, `uc_regspace`, magic IDs like `DUMMY_MAGIC`, `IWMMXT_MAGIC`, `VFP_MAGIC`, per-coprocessor signal-frame structs, and `struct aux_sigframe`. Dependencies/integration: used in signal delivery/return and ptrace-compatible FP/VFP state save/restore. Risks/study notes: comments make clear these magic values and layouts are userspace ABI and must stay stable.

## `sources/bpf-next/arch/arm/include/asm/unified.h`
Purpose: unified-assembler-syntax helper macros spanning ARM vs Thumb-2 and A/R vs M-class. Key symbols/config: `.syntax unified`, `AR_CLASS`/`M_CLASS`, `ARM()`/`THUMB()`, `PSR_ISETSTATE`, `W()`/`WASM()`. Dependencies/integration: included by mixed C/asm headers needing ISA-conditional text generation. Risks/study notes: mostly macro glue, but many inline-asm headers depend on these wrappers for correct encoding.

## `sources/bpf-next/arch/arm/include/asm/unistd.h`
Purpose: ARM syscall feature-selection header layered atop generated syscall numbers. Key symbols/config: `__ARCH_WANT_*` feature macros, `__IGNORE_fadvise64_64`, EABI-specific ignores for obsolete syscalls. Dependencies/integration: drives generic syscall table/build logic and compat selection. Risks/study notes: EABI vs OABI support changes syscall surface materially.

## `sources/bpf-next/arch/arm/include/asm/unwind.h`
Purpose: ARM EABI unwind-table structures and registration/backtrace API. Key symbols/config: `enum unwind_reason_code`, `struct unwind_idx`, `struct unwind_table`, table add/delete, `unwind_backtrace()`, `__aeabi_unwind_cpp_pr*`, and `UNWIND(...)` compile-time wrapper. Dependencies/integration: module loader, stack unwinder, and linker-generated `.ARM.exidx/.ARM.extab` sections. Risks/study notes: unwind tables are architecture ABI artifacts; module code must register/unregister them correctly.

## `sources/bpf-next/arch/arm/include/asm/uprobes.h`
Purpose: ARM-specific uprobes opcode and per-probe/per-task state definitions. Key symbols/config: instruction-size constants, ARM software-breakpoint opcodes, `struct arch_uprobe_task`, `struct arch_uprobe` with handlers, IXOL storage, and embedded decoded probe instruction state `asi`. Dependencies/integration: used by uprobes execution-out-of-line and single-step logic. Risks/study notes: breakpoint opcode is stored in memory-endian form via `__opcode_to_mem_arm()`; `simulate` and `pcreg` indicate some instructions are emulated rather than single-stepped.

## `sources/bpf-next/arch/arm/include/asm/user.h`
Purpose: userspace-visible core-dump/register/FP/VFP structures. Key symbols/config: `struct user_fp`, `struct user`, `struct user_vfp`, `struct user_vfp_exc`. Dependencies/integration: ptrace/core dump/signal ABI surface for debuggers. Risks/study notes: comments are explicit that layout supports GDB/core-file expectations, so these are stable ABI objects.

## `sources/bpf-next/arch/arm/include/asm/v7m.h`
Purpose: memory-mapped register and bit definitions for ARMv7-M cores, including SCB, MPU, cache ops, and exception return formats. Key symbols/config: SCS/SCB register offsets, `EXC_RET_*`, cache maintenance register offsets, PMSA MPU MMIO offsets, and `armv7m_restart()`. Dependencies/integration: used by M-class boot, exception, cache, and MPU code. Risks/study notes: this is M-class-specific and structurally separate from classic CP15-based ARM code.

## `sources/bpf-next/arch/arm/include/asm/vdso.h`
Purpose: ARM VDSO install interface and page-count definition. Key symbols/config: `__VDSO_PAGES`, `arm_install_vdso()`, `vdso_total_pages`, with stubs when `CONFIG_VDSO` is off. Dependencies/integration: used during mm exec setup to map the ARM VDSO. Risks/study notes: surface is intentionally small; actual VDSO layout is elsewhere.

## `sources/bpf-next/arch/arm/include/asm/vdso/clocksource.h`
Purpose: advertises ARM VDSO-supported clock modes. Key symbols/config: `VDSO_ARCH_CLOCKMODES` -> `VDSO_CLOCKMODE_ARCHTIMER`. Dependencies/integration: consumed by generic VDSO time code generation. Risks/study notes: only arch timer is exposed here.

## `sources/bpf-next/arch/arm/include/asm/vdso/cp15.h`
Purpose: VDSO-safe CP15 sysreg access macros. Key symbols/config: `__ACCESS_CP15`, `__ACCESS_CP15_64`, `read_sysreg`, `write_sysreg`, and symbolic regs `BPIALL`, `ICIALLU`, `CNTVCT`. Dependencies/integration: used by ARM VDSO time/processor code when `CONFIG_CPU_CP15` is enabled. Risks/study notes: macro design is similar to arm64 sysreg helpers but CP15-specific.

## `sources/bpf-next/arch/arm/include/asm/vdso/gettimeofday.h`
Purpose: ARM VDSO fast-time implementation hooks plus syscall fallbacks. Key symbols/config: inline `gettimeofday_fallback`, `clock_gettime*_fallback`, `clock_getres*_fallback`, `arm_vdso_hres_capable()`, and `__arch_get_hw_counter()` reading `CNTVCT` with `isb`. Dependencies/integration: plugs ARM arch timer into generic VDSO time code; fallback paths use old SWI syscall convention with `r7` syscall number. Risks/study notes: `__arch_get_hw_counter()` intentionally returns dummy 0 if mode raced to `VDSO_CLOCKMODE_NONE`; core code must retry/fallback.

## `sources/bpf-next/arch/arm/include/asm/vdso/processor.h`
Purpose: VDSO-side `cpu_relax()` definition. Key symbols/config: on ARMv6 or erratum 754327 builds it emits a barrier plus many NOPs; otherwise plain compiler barrier. Dependencies/integration: used by VDSO spin-wait loops. Risks/study notes: erratum-sensitive behavior is encoded here, not in generic VDSO code.

## `sources/bpf-next/arch/arm/include/asm/vdso/vsyscall.h`
Purpose: ARM hook to synchronize updated VDSO time-data pages with dcache. Key symbols/config: `__arch_sync_vdso_time_data()` calls `flush_dcache_page(virt_to_page(vdata))`, then includes generic vsyscall helpers. Dependencies/integration: used when kernel updates VDSO shared data. Risks/study notes: flushing here reflects ARM’s non-coherent userspace visibility concerns.

## `sources/bpf-next/arch/arm/include/asm/vermagic.h`
Purpose: extends module version magic with ARM-specific ABI/build traits. Key symbols/config: architecture version tag, phys-virt patching tag `p2v8`, Thumb-2 tag, and composed `MODULE_ARCH_VERMAGIC`. Dependencies/integration: module loader uses this to reject incompatible modules. Risks/study notes: Thumb-vs-ARM and patched-physvirt differences are treated as module ABI distinctions.

## `sources/bpf-next/arch/arm/include/asm/vfp.h`
Purpose: VFP/FPSCR/FPEXC/MVFR register bit definitions and `vfp_disable()` declaration. Key symbols/config: FPSID/FPEXC/FPSCR/MVFR masks and descriptor packing masks like `VFPOPDESC_*`. Dependencies/integration: used by VFP save/restore, trap, and feature-detection code plus assembly macros. Risks/study notes: pure register ABI definitions, but many fields are exception/feature-critical.

## `sources/bpf-next/arch/arm/include/asm/vfpmacros.h`
Purpose: assembler-only VFP load/store and sysreg helper macros. Key symbols/config: `VFPFMRX`, `VFPFMXR`, `VFPFLDMIA`, `VFPFSTMIA`, and logic for optional `d16-d31` handling depending on hwcaps/MVFR. Dependencies/integration: used by low-level VFP context-save assembly. Risks/study notes: mixed pre-v6/vfpv2/vfpv3 handling and hwcap probing make this easy to break if register counts change.

## `sources/bpf-next/arch/arm/include/asm/vga.h`
Purpose: ARM VGA memory-access helpers. Key symbols/config: `vga_base`, `vgacon_screen_info`, `VGA_MAP_MEM`, `vga_readb`, `vga_writeb`. Dependencies/integration: used by VGA console support on ARM. Risks/study notes: extremely thin MMIO accessor layer.

## `sources/bpf-next/arch/arm/include/asm/virt.h`
Purpose: ARM virtualization-mode boot-state tracking and HYP-mode helpers. Key symbols/config: `BOOT_CPU_MODE_MISMATCH`, `__boot_cpu_mode`, `sync_boot_mode()`, `hyp_mode_check()`, `is_hyp_mode_available()`, `is_hyp_mode_mismatched()`, assembly HVC IDs, and `HVC_STUB_ERR`. Dependencies/integration: boot and virtualization code use this to validate bootloader CPU mode consistency and HYP availability. Risks/study notes: secondaries may write `__boot_cpu_mode` with caches off, hence explicit cache sync is required.

## `sources/bpf-next/arch/arm/include/asm/vmalloc.h`
Purpose: placeholder ARM vmalloc header. Key symbols/config: only include guards. Dependencies/integration: exists to satisfy include structure. Risks/study notes: no ARM-specific vmalloc additions here.

## `sources/bpf-next/arch/arm/include/asm/vmlinux.lds.h`
Purpose: ARM linker-script macro library for kernel image layout. Key symbols/config: keep/discard policy macros for hotplug/MMU/exit sections, `PROC_INFO`, `IDMAP_TEXT`, `ARM_TEXT`, `ARM_UNWIND_SECTIONS`, `ARM_VECTORS`, `ARM_TCM`, `ARM_DISCARD`, `ARM_ASSERTS`, and `ARM_LMA`. Dependencies/integration: used by the ARM `vmlinux.lds.S`; ties linker layout to runtime symbols consumed by boot, unwinder, vector code, TCM, and procinfo scanning. Risks/study notes: this file is effectively ABI for section names/symbols; vector overlay/NOCROSSREFS behavior and discard policy are especially important.

## `sources/bpf-next/arch/arm/include/asm/word-at-a-time.h`
Purpose: efficient zero-byte scanning helpers and optional fault-tolerant unaligned word load. Key symbols/config: little-endian `word_at_a_time` constants and helpers (`has_zero`, `create_zero_mask`, `find_zero`), BE fallback to generic, and `load_unaligned_zeropad()` under `CONFIG_DCACHE_WORD_ACCESS`. Dependencies/integration: used by string/search primitives and path parsing. Risks/study notes: the unaligned load path uses extable fixups to zero-pad cross-page faults, which is a subtle but important kernel-safety optimization.

## `sources/bpf-next/arch/arm/include/asm/xen/events.h`
Purpose: ARM Xen event-channel/IRQ helper definitions. Key symbols/config: `enum ipi_vector` placeholder/Xen range, `xen_irqs_disabled()`, `xchg_xen_ulong()` via `atomic64_xchg`, and `xen_support_evtchn_rebind()`. Dependencies/integration: bridges generic Xen code to ARM register/atomic types. Risks/study notes: the `xchg_xen_ulong` container trick assumes `atomic64_t` layout.

## `sources/bpf-next/arch/arm/include/asm/xen/hypercall.h`
Purpose: simple ARM Xen hypercall include shim. Key symbols/config: includes `xen/arm/hypercall.h`. Dependencies/integration: provides arch include path consistency. Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm/include/asm/xen/hypervisor.h`
Purpose: ARM Xen hypervisor include shim. Key symbols/config: includes `xen/arm/hypervisor.h`. Dependencies/integration: include-path adapter only. Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm/include/asm/xen/interface.h`
Purpose: ARM Xen public interface include shim. Key symbols/config: includes `xen/arm/interface.h`. Dependencies/integration: include-path adapter only. Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm/include/asm/xen/page.h`
Purpose: ARM Xen page include shim plus kernel-unmapped-at-user query. Key symbols/config: includes `xen/arm/page.h`; `xen_kernel_unmapped_at_usr()` returns `false`. Dependencies/integration: tells generic Xen code ARM does not present the kernel as unmapped from user mode in this sense. Risks/study notes: one-line policy hook.

## `sources/bpf-next/arch/arm/include/asm/xen/swiotlb-xen.h`
Purpose: ARM Xen SWIOTLB include shim. Key symbols/config: includes `xen/arm/swiotlb-xen.h`. Dependencies/integration: include-path adapter only. Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm/include/asm/xen/xen-ops.h`
Purpose: ARM Xen ops include shim. Key symbols/config: includes `xen/arm/xen-ops.h`. Dependencies/integration: include-path adapter only. Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm/include/debug/8250.S`
Purpose: low-level debug UART macros for 8250-compatible ports. Key symbols/config: `addruart`, byte-vs-word `store/load` depending on `CONFIG_DEBUG_UART_8250_WORD`, `UART_SHIFT`, `senduart`, `busyuart`, `waituartcts`. Dependencies/integration: included by early debug/printk assembly; uses `linux/serial_reg.h` and BE8 byte swapping. Risks/study notes: word-access mode requires endian reversals; `waituarttxrdy` is empty because busy/CTS checks suffice for this path.

## `sources/bpf-next/arch/arm/include/debug/asm9260.S`
Purpose: early debug UART macros for ASM9260 hardware. Key symbols/config: fixed phys/virt config addresses, `senduart` writes TXDATA at `0x50`, `busyuart` polls STAT `TXEMPTY` bit 27. Dependencies/integration: boot/debug assembly include for this SoC. Risks/study notes: very hardware-specific; no CTS/tx-ready staging.

## `sources/bpf-next/arch/arm/include/debug/at91.S`
Purpose: early debug UART macros for AT91 DBGU. Key symbols/config: DBGU status/data offsets, `AT91_DBGU_TXRDY/TXEMPTY`, and macros `addruart`, `senduart`, `waituarttxrdy`, `busyuart`. Dependencies/integration: used by early serial debug on AT91. Risks/study notes: simple MMIO polling ABI.

## `sources/bpf-next/arch/arm/include/debug/bcm63xx.S`
Purpose: low-level UART debug macros for Broadcom BCM63xx. Key symbols/config: uses `linux/serial_bcm63xx.h`, fixed config phys/virt, byte writes to `UART_FIFO_REG`, and polls interrupt/status register bits for empty/threshold. Dependencies/integration: early debug include for BCM63xx platforms. Risks/study notes: comment notes word accesses do not work, which is the main hardware caveat.

## `sources/bpf-next/arch/arm/include/debug/brcmstb.S`
Purpose: sophisticated early-debug UART selector for many Broadcom STB families. Key symbols/config: family-specific physical UART bases, runtime chip detection from top-control product ID and CPU type, stateful `brcmstb_uart_config` storage, endian-aware 8250-style send/busy macros. Dependencies/integration: shared between decompressor and kernel early debug; assumes writeable storage and uses CP15/physical MMIO before full MMU setup. Risks/study notes: this is one of the more complex debug headers because it caches probe results across inclusions and handles multiple memory maps (including B53/V7 variants).

## `sources/bpf-next/arch/arm/include/debug/clps711x.S`
Purpose: early debug UART macros for CLPS711X. Key symbols/config: UART1/2 phys/virt selection, `SYSFLG_UBUSY`, `UARTDR`, and polling in `busyuart`. Dependencies/integration: early serial debug on CLPS711X platforms. Risks/study notes: transmit-ready/CTS are no-ops; only busy polling is implemented.

## `sources/bpf-next/arch/arm/include/debug/dc21285.S`
Purpose: early debug macros for the DEC21285/Footbridge UART. Key symbols/config: computes phys/virt from `ARMCSR_BASE`, `senduart` to `UARTDR`, and busy polling on `UARTFLG` bit 3. Dependencies/integration: included for EBSA285/Footbridge early debug. Risks/study notes: uses linker-time constants from board headers; legacy platform-specific path.

## `sources/bpf-next/arch/arm/include/debug/digicolor.S`
Purpose: low-level debug UART macros for Conexant Digicolor USART. Key symbols/config: `UA0_STATUS`, `UA0_EMI_REC`, `UA0_STATUS_TX_READY`, `senduart`, and `busyuart` polling. Dependencies/integration: early debug path for Digicolor. Risks/study notes: only defined when debug UART base config exists.

## `sources/bpf-next/arch/arm/include/debug/exynos.S`
Purpose: early debug UART selection for Samsung Exynos 4/5 families. Key symbols/config: chooses UART base by CPU ID/registers, keeps 1MB-aligned virtual mapping, applies `CONFIG_DEBUG_S3C_UART` offset, and then includes shared Samsung UART helpers. Dependencies/integration: uses CP15 ID registers plus `debug/samsung.S` behavior. Risks/study notes: boot CPU detection determines UART family, so wrong ID assumptions would break very-early output.

## `sources/bpf-next/arch/arm/include/debug/icedcc.S`
Purpose: debug output over ARM EmbeddedICE DCC rather than UART. Key symbols/config: CPU-family-specific `senduart`, `busyuart`, and `waituarttxrdy` implementations using coprocessor 14 accesses. Dependencies/integration: used when semihost/UART is unavailable but debug DCC exists. Risks/study notes: register interface differs across ARMv6+/XScale/older cores; this path is entirely debug-hardware dependent.
