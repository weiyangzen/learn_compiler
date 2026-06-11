## `sources/bpf-next/arch/mips/include/asm/pci/bridge.h`
- Purpose: full register map and bit definitions for the SGI Bridge/XBridge PCI-GIO/Xtalk bridge ASIC, including config-space windows, ATE/DMA translation, interrupt routing, device windows, and controller wrapper state.
- Key symbols: `struct bridge_regs` is the ABI-critical MMIO layout; `mkate()`, `ATE_*`, `BRIDGE_*` offset macros, interrupt/status groups (`BRIDGE_ISR_*`, `BRIDGE_IMR_*`, `BRIDGE_IRR_*`), device config bits (`BRIDGE_DEV_*`), and `struct bridge_controller` define the software-facing contract.
- Dependencies/integration/risk: depends on `xwidget.h`, PCI core types, SN types, and raw MMIO helpers; used by low-level MIPS/SGI bridge drivers to program config cycles, DMA windows, and IRQs. Main risk is layout/offset drift or wrong bit use on hardware-facing fields; the file explicitly warns that offset macros should stay synchronized with `struct bridge_regs`.

## `sources/bpf-next/arch/mips/include/asm/perf_event.h`
- Purpose: architecture placeholder required by generic `linux/perf_event.h`.
- Key symbols: none beyond the include guard.
- Integration/risk: intentionally empty; any MIPS-specific perf ABI lives elsewhere. Risk is mostly interpretive: do not expect PMU definitions here.

## `sources/bpf-next/arch/mips/include/asm/pgalloc.h`
- Purpose: MIPS page-table allocation/population helpers layered over generic `pgalloc`.
- Key symbols: `pmd_populate_kernel()`, `pmd_populate()`, `pud_populate()`, `p4d_populate()`, `pmd_alloc_one()`, `pud_alloc_one()`, plus extern initializers `pmd_init()`, `pgd_init()`, `pgd_alloc()`.
- Dependencies/integration/risk: depends on generic pagetable alloc/ctor APIs and folded-level config macros; integrates with MM/TLB teardown via `tlb_remove_ptdesc`. Risk points are ctor/free symmetry and folded-level conditionals, especially for PMD/PUD allocation paths.

## `sources/bpf-next/arch/mips/include/asm/pgtable-32.h`
- Purpose: 32-bit MIPS page-table geometry, PFN encoding, invalid-table semantics, and swap-entry encoding.
- Key symbols: `PGDIR_SHIFT`, `PTRS_PER_PGD/PTE`, `invalid_pte_table`, `pmd_none/bad/present/clear`, `pte_pfn`/`pfn_pte` variants for XPA, 36-bit phys, or plain 32-bit, plus architecture-specific `__swp_*` encodings.
- Dependencies/integration/risk: depends on page-size, huge-TLB, XPA, and CPU/TLB config macros; consumed by generic MM and MIPS TLB code. Highest risk is config-dependent bit layout: swap encoding and PFN packing differ materially across `CONFIG_XPA`, `CONFIG_PHYS_ADDR_T_64BIT`, and `CONFIG_CPU_R3K_TLB`.

## `sources/bpf-next/arch/mips/include/asm/pgtable-64.h`
- Purpose: 64-bit MIPS page-table geometry and helper definitions for 2/3/4-level layouts, plus swap encoding.
- Key symbols: computed `PMD_SHIFT/PUD_SHIFT/PGDIR_SHIFT`, table orders by page size and VA width, local definitions of `pud_t`/`pmd_t` when levels are not folded, invalid table sentinels, `pte_pfn`/`pfn_pte`, and `mk_swap_pte()` with `__swp_*`.
- Dependencies/integration/risk: heavily config-driven by `CONFIG_PGTABLE_LEVELS`, page size, and `CONFIG_MIPS_VA_BITS_48`; feeds generic MM code and kernel/user VA layout. Risk is subtle address-space math: folding rules and table orders directly determine VA coverage and must match the rest of the MMU/TLB implementation.

## `sources/bpf-next/arch/mips/include/asm/pgtable-bits.h`
- Purpose: defines software and hardware PTE bit positions for multiple MIPS MMU variants and cache attribute encodings.
- Key symbols: `enum pgtable_bits` variants for XPA, 36-bit MIPS32, R3K, and R4K-style MMUs; derived flags like `_PAGE_PRESENT`, `_PAGE_NO_EXEC`, `_CACHE_MASK`, `PFN_PTE_SHIFT`, `_PFN_MASK`, `pte_to_entrylo()`, and `_PAGE_CHG_MASK`.
- Dependencies/integration/risk: depends on CPU feature macros like `CONFIG_CPU_HAS_RIXI`, `CONFIG_MIPS_HUGE_TLB_SUPPORT`, and optional special/soft-dirty support; this is central to all PTE construction and TLB programming. Risk is very high: a wrong shift or mask breaks PFN extraction, access permissions, or EntryLo conversion.

## `sources/bpf-next/arch/mips/include/asm/pgtable.h`
- Purpose: top-level MIPS page-table API tying 32/64-bit geometry, PTE mutation, cache/TLB update hooks, HTW coordination, soft-dirty/hugepage helpers, and pgprot transforms together.
- Key symbols: kernel prot constants (`PAGE_KERNEL*`), `set_pte()`, `pte_clear()`, `set_ptes()`, `pte_{write,dirty,young,...}` families, `pte_modify()`, swap-exclusive helpers, `update_mmu_cache_range()`, transparent hugepage PMD helpers, and `htw_stop()/htw_start()`.
- Dependencies/integration/risk: integrates MM, cache/TLB refill, HTW hardware, hugepages, XPA, and 64-bit-MIPS32 split-PTE handling. Risks cluster around buddy/global-bit handling, ordering (`smp_wmb()`), HTW stop/start balance, and config-specific duplicated logic between split and single-word PTE formats.

## `sources/bpf-next/arch/mips/include/asm/pm-cps.h`
- Purpose: CPS power-management state declarations for systems where coherence/power control is core-scoped.
- Key symbols: `coupled_coherence` macro, `enum cps_pm_state`, `cps_pm_support_state()`, and `cps_pm_enter_state()`.
- Dependencies/integration/risk: depends on CPU generation / MIPS MT config; consumed by suspend/idle code coordinating per-core state transitions. Risk is synchronization: comments note that coupled VPEs must enter assisted states in unison.

## `sources/bpf-next/arch/mips/include/asm/pm.h`
- Purpose: suspend-to-RAM save/restore helpers, mostly as assembler macros, plus the minimal C-visible static suspend state structure.
- Key symbols: assembler macros `SUSPEND_SAVE_*`, `RESUME_RESTORE_*`, `SUSPEND_CACHE_FLUSH`, and C `struct mips_static_suspend_state`.
- Dependencies/integration/risk: depends on pt-reg offsets, CP0 register names, EVA segment registers, and cache flush routine `__flush_cache_all`. Risk is resume ordering: EVA segment state must be restored before dereferencing memory-backed state, and these macros encode that constraint explicitly.

## `sources/bpf-next/arch/mips/include/asm/prefetch.h`
- Purpose: standardized prefetch hint constants and assembler macros for MIPS CPUs with optional prefetch support.
- Key symbols: `Pref_*` hint numbers and assembler macros like `pref_load`, `pref_store`, `pref_prepare_for_store`.
- Dependencies/integration/risk: guarded by `CONFIG_CPU_HAS_PREFETCH`; comments document substantial CPU-specific deviation/errata. Study note: the hint namespace is architectural, but real hardware support is uneven and partly broken on some listed CPUs.

## `sources/bpf-next/arch/mips/include/asm/processor.h`
- Purpose: core MIPS task/thread architecture definitions: user VA limits, FPU/DSP/watch/COP2 save areas, `thread_struct`, task init constants, register access helpers, and arch prefetch exposure.
- Key symbols: `TASK_SIZE*`, `STACK_TOP`, `union fpureg`, `BUILD_FPR_ACCESS()`, `struct mips_fpu_struct`, `struct thread_struct`, `INIT_THREAD`, `task_pt_regs()`, `return_address()`, and `GET_FP_MODE`/`SET_FP_MODE`.
- Dependencies/integration/risk: depends on CPU features, ABI width, MSA/FPU/DSP/OCTEON options, and scheduler/thread flags. Risk is ABI/state layout sensitivity: `thread_struct` contents are part of low-level context switch and signal/ptrace expectations, and comments warn related offsets must stay in sync elsewhere.

## `sources/bpf-next/arch/mips/include/asm/prom.h`
- Purpose: thin interface for MIPS PROM / device-tree initialization and machine-name management.
- Key symbols: `device_tree_init()`, `__dt_setup_arch()`, `__dt_register_buses()`, `mips_get_machine_name()`, `mips_set_machine_name()`.
- Dependencies/integration/risk: `CONFIG_USE_OF` toggles between real DT hooks and a stub; depends on bootinfo/OF setup. Risk is minimal here; the main point is that DT enablement changes the boot path materially.

## `sources/bpf-next/arch/mips/include/asm/ptrace.h`
- Purpose: architectural trap-frame definition and ptrace/register access helpers.
- Key symbols: `struct pt_regs`, `regs_get_register()`, `regs_within_kernel_stack()`, `regs_get_kernel_stack_nth()`, `user_mode()`, `regs_return_value()`, `current_pt_regs()`, and ptrace externs for GPR/FPR/watch regs.
- Dependencies/integration/risk: depends on `uapi/asm/ptrace.h`, thread stack layout, and exception entry conventions. Risk is offset/layout stability: the file calls out that additions must also update `regoffset_table[]` in `arch/mips/kernel/ptrace.c`.

## `sources/bpf-next/arch/mips/include/asm/r4k-timer.h`
- Purpose: conditional declaration/stub for secondary CPU Count register synchronization.
- Key symbols: `synchronise_count_slave(int cpu)`.
- Dependencies/integration/risk: behavior depends entirely on `CONFIG_SYNC_R4K`; otherwise it is a no-op stub. Study note: callers must tolerate the stubbed-out case.

## `sources/bpf-next/arch/mips/include/asm/r4kcache.h`
- Purpose: low-level inline cache-operation primitives and generated blast/flush helpers for R4K-style caches, including protected EVA/user-space variants.
- Key symbols: `_cache_op`, `cache_op`, `protected_cache_op`, per-line helpers, large macro generators `__BUILD_BLAST_CACHE`, `__BUILD_BLAST_CACHE_RANGE`, `__BUILD_BLAST_USER_CACHE`, and exported function pointers `r4k_blast_dcache/icache`.
- Dependencies/integration/risk: depends on cache op encodings, ISA level macros, CPU type quirks, EVA, exception-table fixups, and current CPU cache geometry. Risks are hardware-specific: wrong op/addressing can fault or corrupt coherence, and several comments document CPU-specific deviations such as Loongson and R10000 behavior.

## `sources/bpf-next/arch/mips/include/asm/reboot.h`
- Purpose: arch-level reboot/halt function-pointer hooks.
- Key symbols: `_machine_restart`, `_machine_halt`.
- Integration/risk: platform code installs these callbacks; generic reboot paths call through them. Risk is simply that they are mutable global hooks.

## `sources/bpf-next/arch/mips/include/asm/reg.h`
- Purpose: passthrough include of UAPI register definitions.
- Key symbols: whatever `uapi/asm/reg.h` provides; none are defined locally.
- Integration/risk: this header exists to expose the UAPI view into internal code without duplication.

## `sources/bpf-next/arch/mips/include/asm/regdef.h`
- Purpose: canonical MIPS GPR number and assembly-name definitions for ABI32, ABI64, and NABI32.
- Key symbols: `GPR_*` constants and assembler aliases like `a0`, `t9`, `sp`, `ra`.
- Dependencies/integration/risk: depends on `_MIPS_SIM`; used widely by assembler code and low-level C/asm interfaces. Risk is ABI misuse: register-role aliases differ between 32-bit and 64-bit ABIs.

## `sources/bpf-next/arch/mips/include/asm/rtlx.h`
- Purpose: interface and shared-state definitions for RTLX communication channels between Linux and a service processor/VPE.
- Key symbols: protocol constants (`RTLX_ID`, `RTLX_CHANNELS`), `struct rtlx_channel`, `struct rtlx_info`, channel waitqueue state, lifecycle/data APIs (`rtlx_open/read/write/...`), and `rtlx_notify`.
- Dependencies/integration/risk: depends on IRQ/VPE infrastructure and file operations; integrates as a multi-channel mailbox/stdio bridge. Risk is concurrent state management across CPUs/VPEs, visible in shared ring indices and per-channel wait/mutex state.

## `sources/bpf-next/arch/mips/include/asm/seccomp.h`
- Purpose: MIPS seccomp compatibility-mode syscall whitelist helper before including generic seccomp support.
- Key symbols: `get_compat_mode1_syscalls()` returning O32 or N32 syscall lists terminated by `-1`.
- Dependencies/integration/risk: depends on `CONFIG_COMPAT`, ABI-specific syscall bases, and thread flags like `TIF_32BIT_REGS`. Risk is ABI dispatch correctness; a bad mode choice breaks seccomp emulation/translation behavior.

## `sources/bpf-next/arch/mips/include/asm/setup.h`
- Purpose: early platform/setup interface for exception handlers, trap vectors, early printk, cache/TLB init, and relocatable-kernel hooks.
- Key symbols: `prom_putchar`, `setup_early_printk`, `setup_8250_early_printk_port`, `set_handler`, `set_uncached_handler`, `set_vi_handler`, `set_except_vector`, `per_cpu_trap_init`, `cpu_cache_init`, `tlb_init`, and relocatable hooks.
- Dependencies/integration/risk: used very early in boot and exception setup; interacts with EBase, VI handlers, and optional relocation. Risk is sequencing: these APIs affect exception vectors and must be called before normal fault handling is live.

## `sources/bpf-next/arch/mips/include/asm/sgi/gio.h`
- Purpose: SGI GIO bus address-map and ID-format definitions.
- Key symbols: ID helpers `GIO_ID`, `GIO_REV`, `GIO_64BIT_IFACE`, `GIO_ROM_PRESENT`, vendor extraction, and slot base addresses `GIO_SLOT_*_BASE`.
- Dependencies/integration/risk: consumed by SGI bus probing/slot drivers. Study note: comments are valuable here because they document the bus-space layout and the mixed 8-bit/32-bit ID scheme.

## `sources/bpf-next/arch/mips/include/asm/sgi/heart.h`
- Purpose: MMIO register map and bit definitions for the SGI IP30 HEART system controller.
- Key symbols: `struct ip30_heart_regs`, timer constants `HEART_NS_PER_CYCLE`, many `HM_*`, `HC_*`, interrupt numbering/masks, `heart_regs`, and raw `heart_read/heart_write` aliases.
- Dependencies/integration/risk: depends on 64-bit MMIO access and IP30-specific platform code; HEART covers memory control, interrupt routing, errors, and timer state. Risk is high because the struct is hardware-layout sensitive and several fields are explicitly “purpose unknown,” so use must follow existing driver knowledge rather than guesswork.

## `sources/bpf-next/arch/mips/include/asm/sgi/hpc3.h`
- Purpose: register and descriptor definitions for SGI HPC3 DMA/SCSI/Ethernet/PIO controller blocks.
- Key symbols: `struct hpc_dma_desc`, per-engine register structs (`hpc3_pbus_dmacregs`, `hpc3_scsiregs`, `hpc3_ethregs`), top-level `struct hpc3_regs`, many control/status bitfields, and globals `hpc3c0/hpc3c1`.
- Dependencies/integration/risk: integrates DMA-capable SGI peripheral drivers and platform init via `sgihpc_init()`. Risks are register-width/alignment assumptions and descriptor ownership bits; comments note odd hardware quirks such as split IRQ status reliability.

## `sources/bpf-next/arch/mips/include/asm/sgi/ioc.h`
- Purpose: SGI I/O controller register layouts for UART, keyboard/mouse, interrupt controller, panel/system ID, DMA select/reset/write latches, and external IO status.
- Key symbols: `struct sgioc_regs`, nested `sgioc_uart_regs`, `sgioc_keyb_regs`, `sgint_regs`, extensive interrupt/panel/reset/write bit definitions, and globals `sgioc`, `sgint`, `sgi_ioc_reset`, `sgi_ioc_write`.
- Dependencies/integration/risk: depends on SGI PI1 and platform interrupt code; comments emphasize all registers are 8-bit wide on 32-bit boundaries. Major risk is access size: word accesses are explicitly warned against.

## `sources/bpf-next/arch/mips/include/asm/sgi/ip22.h`
- Purpose: virtual IRQ-space definitions and platform helpers for SGI IP22-class machines.
- Key symbols: IRQ space bases `SGINT_*`, named IRQs such as `SGI_WD93_0_IRQ`, `SGI_ENET_IRQ`, mapping-related IRQs, `ip22_is_fullhouse()`, and platform helper prototypes.
- Dependencies/integration/risk: depends on `sgioc` system-ID bits and SGI IOC interrupt topology; used by board/platform drivers. Study note: comments explain why some DMA interrupts are intentionally not modeled through this IRQ-space abstraction.

## `sources/bpf-next/arch/mips/include/asm/sgi/mc.h`
- Purpose: register definitions for the SGI memory controller, including refresh, parity/error control, GIO config, bank config, DMA/TLB programming, and bus locks.
- Key symbols: `struct sgimc_regs`, numerous `SGIMC_*` bitfields for control/status/config, bank base/size constants, global `sgimc`, and `sgimc_init()`.
- Dependencies/integration/risk: central to SGI IP2x memory, DMA, and error handling. Risk is high because many registers affect reset/endianness/parity behavior and DMA address translation; misuse can destabilize the whole platform.

## `sources/bpf-next/arch/mips/include/asm/sgi/pi1.h`
- Purpose: register layout and control bits for the SGI PI1 parallel-port block.
- Key symbols: `struct pi1_regs` and control/status/DMA/timer bit definitions such as `PI1_CTRL_*`, `PI1_DMACTRL_*`, `PI1_INTMASK_*`.
- Dependencies/integration/risk: used by SGI IOC/parallel-port support. Risk is low but hardware-facing; mode bits encode multiple printer protocols and DMA directions.

## `sources/bpf-next/arch/mips/include/asm/sgi/seeq.h`
- Purpose: SGI SEEQ Ethernet platform-data definition.
- Key symbols: `struct sgiseeq_platform_data` with `hpc`, `irq`, and `mac`.
- Dependencies/integration/risk: bridges SGI platform discovery to a SEEQ Ethernet driver; depends on `hpc3.h` and Ethernet MAC length constants. No local logic.

## `sources/bpf-next/arch/mips/include/asm/sgi/wd.h`
- Purpose: platform-data definition for SGI WD93 SCSI support.
- Key symbols: `struct sgiwd93_platform_data` with unit number, IRQ, HPC SCSI regs pointer, and WD chip register pointer.
- Dependencies/integration/risk: binds SGI platform code to the WD93 driver; depends on `hpc3.h`. No local logic beyond ABI shape.

## `sources/bpf-next/arch/mips/include/asm/sgialib.h`
- Purpose: SGI ARCS firmware helper API exposed to the kernel.
- Key symbols: globals `romvec`, `prom_flags`, PROM flag bits, console/file/env APIs (`prom_getchar`, `ArcRead`, `ArcWrite`, `ArcGetEnvironmentVariable`, etc.), memory-descriptor traversal, and PROM boot helpers.
- Dependencies/integration/risk: depends on `sgiarcs.h` type definitions and firmware vector calling conventions. Risk is firmware ABI coupling: these declarations assume the ARCS vector model and memory descriptor formats.

## `sources/bpf-next/arch/mips/include/asm/sgiarcs.h`
- Purpose: full ARCS/ARC firmware ABI types, constants, ROM vector layout, boot block structures, and call wrappers for 32/64-bit kernel-to-firmware invocation.
- Key symbols: PROM error codes, device/component enums, `struct linux_romvec`, `SYSTEM_PARAMETER_BLOCK`, `PROMBLOCK`/`ROMVECTOR`, ARCS file/memory/time structs, and `ARC_CALL0..5` macros including `call_o32()` bridging.
- Dependencies/integration/risk: foundational for SGI firmware interaction and mixed-width calling. Main risk is ABI exactness: structure layout, integer widths, and the special 64-kernel-to-32-firmware call path must match firmware expectations exactly.

## `sources/bpf-next/arch/mips/include/asm/shmparam.h`
- Purpose: MIPS shared-memory attach alignment policy.
- Key symbols: `__ARCH_FORCE_SHMLBA` and `SHMLBA` set to `0x40000`.
- Integration/risk: consumed by SysV SHM code; the forced alignment is architecture-specific and affects userspace attach addresses.

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_int.h`
- Purpose: interrupt-mapper source numbers, masks, and HT/LDT interrupt-format definitions for Broadcom BCM1480-class systems.
- Key symbols: source IDs `K_BCM1480_INT_*`, mask helpers/macros `M_BCM1480_INT_*`, logical high/low register split helpers, interrupt map targets `K_BCM1480_INT_MAP_*`, and HT interrupt field macros.
- Dependencies/integration/risk: depends on `sb1250_defs.h` bitfield helpers and is used by Sibyte platform interrupt code. Risk is hardware register addressing complexity: 128-bit logical interrupt state is split into paired 64-bit registers with non-obvious high/low address conventions.

## `sources/bpf-next/arch/mips/include/asm/sibyte/bcm1480_l2c.h`
- Purpose: bitfield and geometry definitions for BCM1480 L2 cache management/tag/misc registers.
- Key symbols: management-address fields `S/M/V/G_BCM1480_L2C_MGMT_*`, tag register fields, misc register way-assignment fields, `A_BCM1480_L2C_MGMT_TAG_BASE`, and cache geometry constants.
- Dependencies/integration/risk: depends on `sb1250_defs.h` helpers; used by low-level cache diagnostics/control code. Risk is that these are pure hardware field encodings with no guardrails here, so callers must already know the register programming model.
