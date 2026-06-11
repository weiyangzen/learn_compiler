## `sources/bpf-next/arch/mips/include/asm/cpu-features.h`
- Purpose: central feature-query layer for MIPS CPUs; turns `cpu_data[0]` probe results plus compile-time ISA target (`MIPS_ISA_REV`) into `cpu_has_*`/`cpu_guest_has_*` macros used across arch code.
- Important symbols/config: base helpers `__ase/__isa/__opt`, ISA/option combinators like `__isa_ge_or_opt`, many feature macros for TLB/cache/FPU/ASE/guest/VZ/MMID paths; behavior is conditioned by `CONFIG_32BIT`, `CONFIG_64BIT`, `CONFIG_SMP`, `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_HAS_MSA`, `CONFIG_GENERIC_ATOMIC64`, `CONFIG_MIPS_MT_SMP`.
- Dependencies/integration/risk: depends on `cpu.h`, `cpu-info.h`, `isa-rev.h`, and boot-populated `cpu_data[]`; statement-expression macros switch on `boot_cpu_type()` for quirks. Main risk is subtle compile-time vs runtime mixing: macros intentionally rely on the kernel’s ISA target, and comments warn against using them for features that may exist on newer CPUs when building for older ISAs. Also assumes CPU0 feature superset on SMP.

## `sources/bpf-next/arch/mips/include/asm/cpu-info.h`
- Purpose: defines the per-CPU capability/state record `struct cpuinfo_mips`, including caches, TLB geometry, ISA/ASE/option bits, guest/VZ metadata, watch registers, VM bits, and probe-derived masks.
- Important symbols/config: `struct cache_desc`, `struct guest_info`, cache flag bits, `cpu_data[]` plus `current_cpu_data/raw_current_cpu_data/boot_cpu_data`, notifier helpers for `/proc/cpuinfo`, inline topology helpers `cpu_cluster/cpu_core/cpu_vpe_id`, ASID helpers, sibling test `cpus_are_siblings`.
- Dependencies/integration/risk: depends on `asm/mipsregs.h`, `linux/cache.h`, SMP helpers, and CP0 global-number bit definitions. Integration is foundational: `cpu_probe()` fills this structure and most other headers read it indirectly. Risk areas are config-dependent layout fields (`CONFIG_MIPS_ASID_BITS_VARIABLE`, Loongson CPUCFG emulation) and assumptions about package/globalnumber encoding.

## `sources/bpf-next/arch/mips/include/asm/cpu-type.h`
- Purpose: validates/normalizes probed `cputype` values against the kernel configuration and exposes `current_cpu_type()` / `boot_cpu_type()`.
- Important symbols/config: `__get_cpu_type()` is a config-gated `switch` over `enum cpu_type_enum` values; unsupported types fall into `unreachable()`.
- Dependencies/integration/risk: depends on `current_cpu_data`/`cpu_data[0]` and the CPU enum/constants from `cpu.h`. This is effectively a build-time whitelist: if probe code yields a type excluded by Kconfig, callers hit undefined territory through `unreachable()`. Study alongside CPU probe code.

## `sources/bpf-next/arch/mips/include/asm/cpu.h`
- Purpose: master constant catalog for MIPS CPU identification and architectural capability bits.
- Important symbols/config: PRId company/implementation/revision masks and values, `enum cpu_type_enum`, ISA level flags (`MIPS_CPU_ISA_*`), option bits (`MIPS_CPU_*` on `BIT_ULL`), and ASE flags (`MIPS_ASE_*`).
- Dependencies/integration/risk: consumed by probe logic, feature macros, ELF/hwcap setup, and platform code. It is ABI-like internal infrastructure: bit positions in option/ASE masks must stay stable relative to `cpuinfo_mips.options/ases`. Risk is silent mismatch if probe code or feature macros interpret flags inconsistently.

## `sources/bpf-next/arch/mips/include/asm/cpufeature.h`
- Purpose: small module-loader-facing wrapper for exported CPU hwcap bits rather than raw `cpu_has_*` internals.
- Important symbols/config: `MAX_CPU_FEATURES`, `cpu_feature(x)` mapping to `ilog2(HWCAP_x)`, `cpu_have_feature()` reading global `elf_hwcap`.
- Dependencies/integration/risk: depends on userspace-visible `uapi/asm/hwcap.h` and `asm/elf.h`. Integration role is module CPU feature matching; risk is that this follows ELF hwcap publication, not every internal kernel feature bit.

## `sources/bpf-next/arch/mips/include/asm/debug.h`
- Purpose: declares the top-level MIPS DebugFS directory anchor.
- Important symbols/config: `extern struct dentry *mips_debugfs_dir`.
- Dependencies/integration/risk: depends on `linux/dcache.h`; any MIPS-specific debugfs producer should place entries below this node. Minimal surface; lifetime/creation is elsewhere.

## `sources/bpf-next/arch/mips/include/asm/dec/ecc.h`
- Purpose: common DECstation/DECsystem ECC register definitions and handler prototypes for KN02/KN03/KN05-class systems.
- Important symbols/config: `KN0X_EAR_*` and `KN0X_ESR_*` bitfields describing error address and syndrome registers; kernel prototypes for init, bus-error handler, and interrupt handler.
- Dependencies/integration/risk: non-assembler portion depends on `linux/interrupt.h` and `struct pt_regs`. Integration is low-level machine-check/error handling; risk is register semantics such as write-to-clear and frozen syndrome state, which drivers/handlers must honor.

## `sources/bpf-next/arch/mips/include/asm/dec/interrupts.h`
- Purpose: shared DEC interrupt numbering and dispatch table declarations.
- Important symbols/config: flat `DEC_IRQ_*` numbering for onboard devices and ASIC DMA events, CPU IRQ bit helpers (`DEC_CPU_IRQ_NR/MASK`), table externs `dec_interrupt`, `cpu_mask_nr_tbl`, `asic_mask_nr_tbl`, and machine-specific interrupt entrypoints.
- Dependencies/integration/risk: depends on generic `irq.h` and `asm/mipsregs.h`; used to unify very different DEC interrupt topologies behind common numbering. Risk comes from fixed table sizes (`DEC_MAX_CPU_INTS`, `DEC_MAX_ASIC_INTS`) and mixed status-vs-IRQ meanings on some machines.

## `sources/bpf-next/arch/mips/include/asm/dec/ioasic.h`
- Purpose: lightweight access API for the DEC I/O ASIC MMIO block.
- Important symbols/config: global `ioasic_base`, `ioasic_ssr_lock`, inline `ioasic_write/read`, plus IRQ and clocksource init prototypes.
- Dependencies/integration/risk: depends on a pre-mapped `volatile u32 *ioasic_base`; callers pass register offsets in bytes but indexing divides by 4. No barriers are added here, so correctness depends on platform ordering assumptions and surrounding code.

## `sources/bpf-next/arch/mips/include/asm/dec/ioasic_addrs.h`
- Purpose: address map and register/bit definitions for the DEC “JUNKIO” / I/O ASIC block and onboard device slots.
- Important symbols/config: slot offsets (`IOASIC_*`), register offsets (`IO_REG_*`), DMA/System Support Register bits (`IO_SSR_*`), and common low 16-bit SSR machine-control bits (`KN0X_IO_SSR_*`).
- Dependencies/integration/risk: pure constant header used by DEC drivers and interrupt code. Risk is model variance: several fields are “all systems”, “except Maxine”, or “Maxine”, so consumers must pair it with the correct machine header.

## `sources/bpf-next/arch/mips/include/asm/dec/ioasic_ints.h`
- Purpose: bit positions and IRQ mapping helpers for I/O ASIC interrupt status/mask registers.
- Important symbols/config: `IO_INR_*` bit numbers, `IO_IRQ_BASE/LINES`, `IO_IRQ_NR/MASK`, split masks for low IRQs vs DMA IRQs.
- Dependencies/integration/risk: constant-only companion to `ioasic_addrs.h`. Same main risk: some high bits are wired differently on Maxine versus other DEC systems.

## `sources/bpf-next/arch/mips/include/asm/dec/kn01.h`
- Purpose: hardware map and interrupt/control definitions for DECstation DS2100/3100 (`KN01`).
- Important symbols/config: slot base/size and device offsets, frame-buffer base, CPU interrupt bit positions, CSR bitfields, cached CSR extern and bus-error handler prototypes.
- Dependencies/integration/risk: used by very early board setup and interrupt/ECC-like error handling. Some CSR bits are read-only status vs write-only LED outputs on the same low bits, so call sites must distinguish access direction.

## `sources/bpf-next/arch/mips/include/asm/dec/kn02.h`
- Purpose: machine definitions for DECstation 5000/200 (`KN02` / 3max).
- Important symbols/config: slot decoding, CSR bits for ECC diagnostics and interrupt masking, CPU interrupt bits, CSR interrupt bits, and secondary IRQ-space helpers `KN02_IRQ_*`.
- Dependencies/integration/risk: exported `cached_kn02_csr` and `init_kn02_irqs()`. Integration is board interrupt and memory-control setup. Risks include dual-use CSR low bits for status vs LEDs and fixed 8-line cascade model.

## `sources/bpf-next/arch/mips/include/asm/dec/kn02ba.h`
- Purpose: `KN02-BA` / DECstation 5000/1xx machine-specific deltas on top of common `kn02xa`.
- Important symbols/config: CPU interrupt assignments, I/O ASIC interrupt meanings, MER/MSR reserved-bit annotations, and additional SSR bits like `KN02BA_IO_SSR_TXDIS*`.
- Dependencies/integration/risk: explicitly includes `kn02xa.h` for shared definitions. Integration is board-specialized decode of common ASIC registers; risks are status bits marked `(*)` that are not actual IRQ sources.

## `sources/bpf-next/arch/mips/include/asm/dec/kn02ca.h`
- Purpose: `KN02-CA` / Maxine-specific definitions, layered over `kn02xa`.
- Important symbols/config: CPU/I/O ASIC interrupt assignments, Maxine memory register bits (`KN02CA_MER_INTR`, `KN02CA_MSR_*`), and SSR bits for ISDN/floppy/video/ACCESS.bus reset and power LED.
- Dependencies/integration/risk: includes `kn02xa.h`; several symbol names use `KN03CA_IO_SSR_*`, which is historically odd but visible here. Same status-vs-IRQ ambiguity exists for starred bits.

## `sources/bpf-next/arch/mips/include/asm/dec/kn02xa.h`
- Purpose: common low-level definitions for `KN02-BA` and `KN02-CA` systems, especially memory/control ASIC addresses.
- Important symbols/config: physical addresses for MER/MSR and CPU control ASIC registers, common MER/MSR bitfields, EAR format, plus bus-error init/handler prototypes.
- Dependencies/integration/risk: depends on `ioasic_addrs.h` for slot layout. Integration is early boot/error handling. Risk is that several registers are only partly documented and must be combined with board-specific extensions.

## `sources/bpf-next/arch/mips/include/asm/dec/kn03.h`
- Purpose: definitions for KN03-class DECstation 5000/2x0 and DECsystem 5900.
- Important symbols/config: CPU interrupt bits, I/O ASIC interrupt meanings, memory control register bits for ECC diagnostics, and SSR LED/transmit-disable bits.
- Dependencies/integration/risk: includes shared ECC and I/O ASIC maps. Integration is board setup for interrupt/ECC paths. Some bits are identification or jumper status rather than IRQs.

## `sources/bpf-next/arch/mips/include/asm/dec/kn05.h`
- Purpose: guessed MB ASIC layout for KN05/KN04 R4k CPU-card systems.
- Important symbols/config: `KN4K_*` slot offsets, MB interrupt/status bits, MB CSR bits with mostly unknown semantics, and firmware-initialized CSR values noted in comments.
- Dependencies/integration/risk: includes `ioasic_addrs.h`; comments explicitly warn documentation is missing and much is inferred from ROM behavior. Study notes should treat these constants as reverse-engineered, not authoritative hardware spec.

## `sources/bpf-next/arch/mips/include/asm/dec/kn230.h`
- Purpose: minimal interrupt-bit definitions for DECsystem 5100 (`KN230` / MIPSmate).
- Important symbols/config: CPU interrupt bit positions for HALT, bus error, RTC, SII/LANCE, DZ11.
- Dependencies/integration/risk: constant-only, but note aliasing: both `KN230_CPU_INR_SII` and `KN230_CPU_INR_LANCE` are `3`, implying shared/overloaded interrupt line semantics.

## `sources/bpf-next/arch/mips/include/asm/dec/machtype.h`
- Purpose: convenience machine-class predicates for DEC platforms.
- Important symbols/config: `TURBOCHANNEL` and `IOASIC` macros test `mips_machtype` against `MACH_*` enums.
- Dependencies/integration/risk: depends on `asm/bootinfo.h` providing `mips_machtype`. Integration is coarse feature gating; risk is that these are simple equality chains, so new machine types need explicit inclusion.

## `sources/bpf-next/arch/mips/include/asm/dec/prom.h`
- Purpose: DECstation PROM/REX firmware interface definitions, including legacy PMAX vectors and REX callback APIs.
- Important symbols/config: PROM entry vector macros, `prom_is_rex()`, REX callback indices, `memmap` type, function-pointer externs, 64-bit `call_o32` trampolines/macros, and firmware init helpers.
- Dependencies/integration/risk: depends on `addrspace.h` and config (`CONFIG_64BIT`, `CONFIG_CPU_R3000`). Integration is boot-time console, memory discovery, command line, and slot probing. Risk is ABI bridging: on 64-bit kernels PROM calls must go through helper shims because firmware uses O32 conventions.

## `sources/bpf-next/arch/mips/include/asm/dec/system.h`
- Purpose: declares shared DEC platform globals for slot geometry and TurboChannel presence.
- Important symbols/config: `dec_kn_slot_base`, `dec_kn_slot_size`, `dec_tc_bus`.
- Dependencies/integration/risk: minimal integration glue for board/TC/I/O code. Consumers rely on early platform init to populate these correctly.

## `sources/bpf-next/arch/mips/include/asm/delay.h`
- Purpose: exported delay-loop interfaces and safe `MAX_UDELAY_MS` bound.
- Important symbols/config: `__delay`, `__ndelay`, `__udelay`, macros `ndelay/udelay`, and HZ-derived `MAX_UDELAY_MS`.
- Dependencies/integration/risk: depends on `linux/param.h`; low-level implementation is elsewhere. The overflow comment is the main study note: callers should chunk larger microsecond delays.

## `sources/bpf-next/arch/mips/include/asm/div64.h`
- Purpose: 32-bit MIPS fast-path for 64/32 division, then falls back to generic helpers.
- Important symbols/config: `do_div64_32()` hand-written inline asm long division; `__div64_32()` uses high-word predivision then updates `*n` with quotient and returns remainder.
- Dependencies/integration/risk: only active when `BITS_PER_LONG == 32`; includes `asm-generic/div64.h` for higher-level API. Risk is assembly complexity and register constraints; comments note no overflow traps.

## `sources/bpf-next/arch/mips/include/asm/dma-direct.h`
- Purpose: declares physical-to-DMA and DMA-to-physical translations for direct DMA mapping.
- Important symbols/config: `phys_to_dma()`, `dma_to_phys()`.
- Dependencies/integration/risk: integration point for generic DMA code; actual address translation rules are platform-specific and not visible here.

## `sources/bpf-next/arch/mips/include/asm/dma-mapping.h`
- Purpose: arch hook returning custom DMA ops when needed.
- Important symbols/config: `jazz_dma_ops` extern and `get_arch_dma_ops()` returning it only for `CONFIG_MACH_JAZZ`, else `NULL`.
- Dependencies/integration/risk: depends on `linux/swiotlb.h`; null means generic direct/SWIOTLB path. Study note: Jazz is a special DMA controller architecture, not normal ISA DMA.

## `sources/bpf-next/arch/mips/include/asm/dma.h`
- Purpose: classic ISA/EISA 8237 DMA controller support for MIPS systems that expose PC-style DMA.
- Important symbols/config: DMA register ports, modes, limits (`MAX_DMA_ADDRESS`, `MAX_DMA_CHANNELS`), lock helpers, inline programming routines (`enable_dma`, `set_dma_addr`, `set_dma_count`, `get_dma_residue`), and request/free prototypes.
- Dependencies/integration/risk: depends on memory-mapped I/O port helpers from `asm/io.h`, spinlocks, and legacy ISA assumptions. Major risks: physical-address-only semantics, 16MB addressing limit, alignment/boundary constraints, and need to hold DMA lock around flip-flop-sensitive sequences.

## `sources/bpf-next/arch/mips/include/asm/dmi.h`
- Purpose: MIPS DMI/SMBIOS mapping/allocation hooks.
- Important symbols/config: early/remap helpers mapped to `ioremap/ioremap_cache`, `dmi_alloc` via `memblock_alloc_low`, optional `SMBIOS_ENTRY_POINT_SCAN_START` for Loongson64.
- Dependencies/integration/risk: used by generic DMI code before SLAB exists. Risk is platform-specific entry-point scan only defined for some machines.

## `sources/bpf-next/arch/mips/include/asm/ds1287.h`
- Purpose: DS1287 RTC/timer service declarations.
- Important symbols/config: timer state query, base-clock setter, and clockevent init.
- Dependencies/integration/risk: thin interface only; integration is board timer/RTC support.

## `sources/bpf-next/arch/mips/include/asm/dsemul.h`
- Purpose: API for branch-delay-slot emulation frames, mainly for emulated FP branch behavior.
- Important symbols/config: `BREAK_MATH()`, `BD_EMUFRAME_NONE`, `mips_dsemul()`, `do_dsemulret()`, thread/mm cleanup and rollback helpers, with `CONFIG_MIPS_FP_SUPPORT` stubs when disabled.
- Dependencies/integration/risk: depends on break encoding, instruction representation, `pt_regs`, task/mm structures. Risk is control-flow fragility: callers must pair emulation-frame lifecycle functions correctly, and behavior compiles out entirely without FP support.

## `sources/bpf-next/arch/mips/include/asm/dsp.h`
- Purpose: save/restore/init helpers for MIPS DSP ASE context in task switch and exception paths.
- Important symbols/config: `__init_dsp`, `init_dsp`, `save_dsp`, `restore_dsp`, `__get_dsp_regs`; uses `mfhi1/mtlo*` and `wrdsp/rddsp`.
- Dependencies/integration/risk: depends on CPU feature detection (`cpu_has_dsp`), hazards, and thread DSP storage layout. Integration is analogous to FPU context management. Risk is silent no-op on non-DSP CPUs, so callers must not assume registers were touched.

## `sources/bpf-next/arch/mips/include/asm/edac.h`
- Purpose: provides an atomic ECC scrub primitive for non-coherent/error-recovery paths.
- Important symbols/config: `edac_atomic_scrub()` loops over `unsigned long` words and uses LL/SC to perform read-modify-write without changing content.
- Dependencies/integration/risk: depends on MIPS2 LL/SC and `GCC_OFF_SMALL_ASM()` constraints from `asm/compiler.h`. Integration is EDAC memory scrubbing. Risk: only scrubs whole machine words; size must be aligned conceptually, and correctness assumes LL/SC availability/emulation.

## `sources/bpf-next/arch/mips/include/asm/elf.h`
- Purpose: core MIPS ELF ABI policy header covering flags/relocations, arch checks, core-dump register formats, personality setup, HWCAP/platform strings, and FP/NaN ELF validation hooks.
- Important symbols/config: large constant set for MIPS ELF extensions; `mips_elf_abiflags_v0`; `elf32_check_arch`/`elf64_check_arch`; `SET_PERSONALITY2`; `ELF_HWCAP`, `ELF_PLATFORM`, `ARCH_DLINFO`; `arch_elf_state` and FP/NAN policy interfaces under `CONFIG_MIPS_FP_SUPPORT`.
- Dependencies/integration/risk: ties together loader, compat ABIs (`o32`, `n32`, `n64`), thread flags, vdso auxv, and FP mode selection. High-risk area: ABI/FP compatibility logic is config-sensitive and easy to break, especially O32 FP64, hybrid FP regs, and legacy-vs-2008 NaN acceptance.

## `sources/bpf-next/arch/mips/include/asm/elfcore-compat.h`
- Purpose: compat core-dump layout glue for MIPS’s dual 32-bit ABIs.
- Important symbols/config: `compat_elf_gregset_t`, `struct o32_elf_prstatus`, `PRSTATUS_SIZE`, `SET_PR_FPVALID`.
- Dependencies/integration/risk: depends on thread flag `TIF_32BIT_REGS` to choose between n32-sized compat layout and true o32 layout. Risk is that consumers must use the macros instead of assuming one fixed struct size.

## `sources/bpf-next/arch/mips/include/asm/errno.h`
- Purpose: arch errno wrapper plus maximum known errno value.
- Important symbols/config: includes `uapi/asm/errno.h`, defines `EMAXERRNO 1133`.
- Dependencies/integration/risk: trivial; `EMAXERRNO` is relevant to validation/range checks.

## `sources/bpf-next/arch/mips/include/asm/eva.h`
- Purpose: assembler hook for Enhanced Virtual Addressing early initialization.
- Important symbols/config: under `CONFIG_EVA`, macro `eva_init` expands to platform-supplied `platform_eva_init` from `kernel-entry-init.h`; otherwise empty.
- Dependencies/integration/risk: assembler-only, platform must provide the macro. Risk is missing/incorrect platform implementation causing early boot address-space failure.

## `sources/bpf-next/arch/mips/include/asm/exec.h`
- Purpose: declares stack-alignment policy hook for exec.
- Important symbols/config: `arch_align_stack(unsigned long sp)`.
- Dependencies/integration/risk: tiny ABI-facing hook; actual policy is elsewhere.

## `sources/bpf-next/arch/mips/include/asm/extable.h`
- Purpose: MIPS exception-table entry layout and fixup entrypoint.
- Important symbols/config: `struct exception_table_entry { insn, nextinsn; }`, `fixup_exception()`.
- Dependencies/integration/risk: integration point for fault fixups in assembly and copy-to/from-user style code. Entry layout is architecture-specific and must match table emitters.

## `sources/bpf-next/arch/mips/include/asm/fixmap.h`
- Purpose: compile-time fixed virtual mapping layout for color maps, kmap slots, and other boot/runtime special mappings.
- Important symbols/config: `enum fixed_addresses`, `FIXADDR_SIZE/START`, `fixrange_init()`, and `CONFIG_HIGHMEM`-dependent `FIX_KMAP_*`.
- Dependencies/integration/risk: depends on `page.h`, `spaces.h`, and highmem sizing. Integration is page-table setup and highmem temporary mappings. Risk is index sizing tied to `KM_MAX_IDX * NR_CPUS`.

## `sources/bpf-next/arch/mips/include/asm/floppy.h`
- Purpose: MIPS-specific glue for the generic floppy driver.
- Important symbols/config: `fd_cacheflush()` uses `dma_cache_wback_inv`, `MAX_BUFFER_SECTORS`, `FLOPPY{0,1}_TYPE`, `FDC1`, `N_FDC`, `N_DRIVE`, then includes generic `<floppy.h>`.
- Dependencies/integration/risk: depends on platform callbacks like `fd_drive_type()`/`fd_getfdaddr1()` supplied elsewhere. Risk is stale machine assumptions; comments note CMOS-based probing is not valid on MIPS.

## `sources/bpf-next/arch/mips/include/asm/fpregdef.h`
- Purpose: assembler register-name aliases for FPU calling conventions under ABI32 vs ABI64/N32.
- Important symbols/config: aliases like `fv0`, `fa0`, `ft*`, `fs*`, and `fcr31`.
- Dependencies/integration/risk: depends on `_MIPS_SIM` and `sgidefs.h`. Integration is assembly readability; wrong ABI selection yields wrong register convention assumptions.

## `sources/bpf-next/arch/mips/include/asm/fpu.h`
- Purpose: main kernel FPU ownership, enable/disable, mode-selection, context save/restore, and lazy-state management API.
- Important symbols/config: `enum fpu_mode`, `__enable_fpu`, `__disable_fpu`, owner checks, `own_fpu*`, `lose_fpu*`, `init_fp_ctx`, `save_fp/restore_fp/get_fpu_regs`; extensive `CONFIG_MIPS_FP_SUPPORT` stubs when disabled.
- Dependencies/integration/risk: depends on CP0 status/config5 bits, hazards, CPU feature macros, thread flags, MSA state, and task thread layout. High-risk code: lazy ownership, FR/FRE mode transitions, NaN mode validation, and interaction with MSA state all need exact sequencing.

## `sources/bpf-next/arch/mips/include/asm/fpu_emulator.h`
- Purpose: declarations and stats plumbing for software FP emulation.
- Important symbols/config: per-CPU `mips_fpu_emulator_stats` under `CONFIG_DEBUG_FS`, `MIPS_FPU_EMU_INC_STATS`, `fpu_emulator_cop1Handler`, signal helpers, `process_fpemu_return`, and `mask_fcr31_x()`.
- Dependencies/integration/risk: depends on delay-slot emulation, instruction decode, task/thread structures. Integration is trap-time FP emulation and debug accounting. Risk is large stats surface and the special FCSR masking semantics; unimplemented exception is always treated as enabled.

## `sources/bpf-next/arch/mips/include/asm/ftrace.h`
- Purpose: MIPS ftrace support, including mcount symbol definitions, safe instruction/data patch helpers, and syscall-symbol matching quirks.
- Important symbols/config: `MCOUNT_ADDR`, `safe_load/safe_store` with fixup/ex-table sections, `prepare_ftrace_return`, empty `dyn_arch_ftrace`, and `arch_syscall_match_sym_name()` for `__sys_` aliases.
- Dependencies/integration/risk: gated by `CONFIG_FUNCTION_TRACER`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FTRACE_SYSCALLS`; relies on `PTR_WD`, exception tables, and inline asm patchability. Risk is patch safety and architecture-specific symbol naming.

## `sources/bpf-next/arch/mips/include/asm/futex.h`
- Purpose: MIPS futex atomic user-memory operations using LL/SC with user-access fixups, plus fallback local implementations.
- Important symbols/config: `arch_futex_atomic_op_inuser`, `futex_atomic_cmpxchg_inatomic`, and large `__futex_atomic_op` macro with special handling for `CONFIG_WAR_R10000_LLSC` and `cpu_has_llsc`.
- Dependencies/integration/risk: depends on user access macros, sync/barrier helpers, `cpu_has_llsc`, and ex-table fixups. High-risk concurrency path: correctness hinges on precise LL/SC, memory barriers, and fault fixup sequences; non-LLSC fallback is explicitly “non-SMP”.

## `sources/bpf-next/arch/mips/include/asm/fw/arc/hinv.h`
- Purpose: ARCS firmware hardware inventory/configuration type system and memory descriptor definitions.
- Important symbols/config: enums `CONFIGCLASS`, `CONFIGTYPE`, `IDENTIFIERFLAG`, `MEMORYTYPE`; `union key_u`; `COMPONENT`, `SYSTEMID`, `MEMORYDESCRIPTOR`, plus ABI-version constants.
- Dependencies/integration/risk: depends on ARC scalar types from `types.h`. Integration is firmware enumeration/parsing during boot. Risk is ABI-order differences under `_NT_PROM` and endianness-sensitive `union key_u` layout.

## `sources/bpf-next/arch/mips/include/asm/fw/arc/types.h`
- Purpose: ARC firmware scalar/pointer type definitions for 32-bit and 64-bit firmware ABIs.
- Important symbols/config: conditional definitions under `CONFIG_FW_ARC32` vs `CONFIG_FW_ARC64`, “fake pointer” integer typedefs for 32-bit firmware on 64-bit kernel builds, and `DISPLAY_STATUS`.
- Dependencies/integration/risk: foundational for ARC firmware structures. Main risk is pointer-width mismatch: ARC32 uses integer placeholders for firmware pointers, so consumers must translate carefully.

## `sources/bpf-next/arch/mips/include/asm/fw/cfe/cfe_api.h`
- Purpose: Broadcom CFE firmware client API declarations and constants.
- Important symbols/config: seal/version/flag constants, `cfe_fwinfo_t`, and service prototypes for console, env, memory enumeration, cache flush, CPU start/stop, block I/O, etc.
- Dependencies/integration/risk: depends on standard Linux integer/string headers. Integration is boot firmware interaction on CFE platforms. Risk is firmware ABI trust: handle numbers, memory types, and function return conventions come from external firmware.

## `sources/bpf-next/arch/mips/include/asm/fw/cfe/cfe_error.h`
- Purpose: canonical CFE error-code list.
- Important symbols/config: negative `CFE_ERR_*` namespace and `CFE_OK`.
- Dependencies/integration/risk: trivial but needed for decoding firmware service results.

## `sources/bpf-next/arch/mips/include/asm/fw/fw.h`
- Purpose: generic firmware argument/environment bridge used by multiple MIPS firmware implementations.
- Important symbols/config: global `fw_argc`, `_fw_argv`, `_fw_envp`, sign-extending `fw_argv()/fw_envp()` macros, and init/getenv/cmdline/console entrypoints.
- Dependencies/integration/risk: depends on firmware passing 32-bit pointers even on wider kernels, which is why the cast path is explicit. Integration is early boot before higher-level platform init.

## `sources/bpf-next/arch/mips/include/asm/ginvt.h`
- Purpose: wrapper for the MIPS `ginvt` instruction family used to invalidate translations globally/by-VA/by-MMID.
- Important symbols/config: `enum ginvt_type`, assembler macro fallback when `TOOLCHAIN_SUPPORTS_GINV` is absent, and inline helpers `ginvt_full/va/mmid/va_mmid`.
- Dependencies/integration/risk: depends on `mipsregs.h`, page masking, and assembler ISA support. Risk is toolchain variance and operand encoding; the header compensates by synthesizing the instruction when needed.

## `sources/bpf-next/arch/mips/include/asm/gio_device.h`
- Purpose: SGI GIO bus device/driver model definitions.
- Important symbols/config: `struct gio_device_id`, `struct gio_device`, `struct gio_driver`, conversion macros, refcount/register/unregister APIs, and driver-data helpers.
- Dependencies/integration/risk: depends on Linux device model and resources. Integration is bus glue for GIO enumeration and drivers. Risk is no header guard visible here; inclusion relies on surrounding discipline.

## `sources/bpf-next/arch/mips/include/asm/gt64120.h`
- Purpose: very large register map and bitfield catalog for the Galileo/Marvell GT64120/641xx system controller.
- Important symbols/config: offsets for CPU decode, SDRAM, DMA, timers, PCI, interrupts, I2O support; many bitfield masks/shifts; `GT_READ/GT_WRITE` wrappers over endian-swapped MMIO; timer helpers.
- Dependencies/integration/risk: depends on `mach-gt64120.h` for platform-specific base/IRQ glue and on endian conversion helpers. Integration spans memory controller, PCI host, timers, IRQ controller. High risk due to size, duplicated defines, and a probable typo (`GT_SDRAM_B0__SHF` in `GT_SDRAM_B0_CASLAT_MSK`) that deserves validation.

## `sources/bpf-next/arch/mips/include/asm/hardirq.h`
- Purpose: arch hardirq wrapper exporting bad-IRQ acknowledgment and generic hardirq support.
- Important symbols/config: `ack_bad_irq` extern/redefine, includes `asm-generic/hardirq.h`.
- Dependencies/integration/risk: tiny integration shim.

## `sources/bpf-next/arch/mips/include/asm/hazards.h`
- Purpose: central hazard-barrier definitions for TLB, CP0, IRQ, instruction, and FPU sequencing across many MIPS core families.
- Important symbols/config: `___ssnop`, `___ehb`, config-specific definitions for `__mtc0_tlbw_hazard`, `instruction_hazard()`, `__enable_fpu_hazard`, plus C and assembler wrappers.
- Dependencies/integration/risk: heavily config-dependent on CPU family and ISA revision. This is correctness-critical infrastructure for exception/TLB/FPU code; wrong selection causes subtle pipeline hazards. Study with actual affected call sites and CPU errata.

## `sources/bpf-next/arch/mips/include/asm/highmem.h`
- Purpose: MIPS highmem/kmap layout and hooks.
- Important symbols/config: `highstart_pfn/highend_pfn`, `pkmap_page_table`, `LAST_PKMAP`, `PKMAP_NR/ADDR`, TLB flush hooks, and local kmap PTE install/unmap helpers.
- Dependencies/integration/risk: depends on CPU cache-alias properties (`cpu_has_dc_aliases`) and page-table/TLB helpers. Risk is aliasing: `flush_cache_kmaps()` BUGs if D-cache aliases exist.

## `sources/bpf-next/arch/mips/include/asm/hpet.h`
- Purpose: RS780-specific HPET register map and bringup constants.
- Important symbols/config: HPET register offsets/bitfields, MMIO address, fixed frequency/compare constants, and `setup_hpet_timer()` under `CONFIG_RS780_HPET`.
- Dependencies/integration/risk: platform-specific; hard-coded physical/MMIO addresses and IRQ routing deserve cross-check with board support.

## `sources/bpf-next/arch/mips/include/asm/hugetlb.h`
- Purpose: MIPS hugepage PTE operations overriding generic hugetlb behavior.
- Important symbols/config: `huge_ptep_get_and_clear`, `huge_ptep_clear_flush`, `huge_pte_none`, `huge_ptep_set_access_flags`, then includes generic hugetlb helpers.
- Dependencies/integration/risk: depends on invalid PTE table sentinel, TLB flush routines, and hugepage size lookup. Risk is that clear/flush ordering is explicitly relied upon for SMP visibility.

## `sources/bpf-next/arch/mips/include/asm/hw_irq.h`
- Purpose: declares global IRQ error counter.
- Important symbols/config: `atomic_t irq_err_count`.
- Dependencies/integration/risk: minimal placeholder for interrupt accounting.

## `sources/bpf-next/arch/mips/include/asm/i8259.h`
- Purpose: i8259 PIC definitions and polling helper for MIPS platforms that still route through legacy PICs.
- Important symbols/config: PIC port constants, `i8259A_lock`, init/IRQ-domain hooks, `i8259_set_poll()`, and inline `i8259_irq()` poll/ack logic including spurious IRQ7 handling.
- Dependencies/integration/risk: depends on raw port I/O and IRQ base constants. Risk is legacy PIC semantics and lock-protected direct hardware polling; platform can override polling for performance/correctness.

## `sources/bpf-next/arch/mips/include/asm/idle.h`
- Purpose: idle/wait-state interface and cpuidle state descriptor.
- Important symbols/config: `cpu_wait` function pointer, `r4k_wait`, `using_skipover_handler()`, `check_wait()`, `mips_cpuidle_wait_enter()`, and `MIPS_CPUIDLE_WAIT_STATE`.
- Dependencies/integration/risk: depends on cpuidle core. Integration is platform CPU idle selection; behavior hinges on `cpu_wait` initialization.

## `sources/bpf-next/arch/mips/include/asm/inst.h`
- Purpose: kernel-side instruction decoding helpers for MIPS and microMIPS.
- Important symbols/config: field extraction macros (`MIPSInst_OPCODE`, `RS`, `RT`, `SIMM`, etc.), `mips_instruction`, `struct mm_decoded_insn`, and `reg16to32[]`.
- Dependencies/integration/risk: depends on UAPI instruction definitions. Integration is emulation, tracing, and exception decoding. Study note: comments mark microMIPS decode structures as internal-only.

## `sources/bpf-next/arch/mips/include/asm/io.h`
- Purpose: core MIPS MMIO/PIO, ioremap, DMA-cache, and string-I/O implementation header.
- Important symbols/config: port-base handling, `virt_to_phys`, `ioremap/_cache/_wc`, huge macro generators for `read[bwlq]/write[bwlq]` and port I/O, DMA cache maintenance hooks, `csr_in32/out32`, and generic-io integration.
- Dependencies/integration/risk: depends on swizzle/address-mangling from `mangle-port.h`, cache/CCA definitions, CPU feature queries, and optional noncoherent DMA hooks. This is a critical ABI/ordering layer: barriers, byte swapping, 64-bit access emulation, and cache maintenance all vary by config and CPU.

## `sources/bpf-next/arch/mips/include/asm/ip32/crime.h`
- Purpose: full register/block description of SGI IP32 CRIME memory/interconnect controller.
- Important symbols/config: `struct sgi_crime` with ID/control/interrupt/watchdog/timer/CPU error/memory controller/ECC registers and bitfields; `CRIME_BASE`, `CRIME_HI_MEM_BASE`, global `crime` pointer.
- Dependencies/integration/risk: used by IP32 interrupt, timer, and memory/ECC code. Risk is that many registers are `unsigned long`, so layout depends on kernel word size assumptions matching hardware access conventions.

## `sources/bpf-next/arch/mips/include/asm/ip32/ip32_ints.h`
- Purpose: flat IRQ enumeration for SGI IP32, covering CRIME, MACE, MACEPCI, and MACEISA sources.
- Important symbols/config: `enum ip32_irq_no` starting after CPU IRQs, with explicit alias `CRIME_SYSCORERR_IRQ = CRIME_SOFT2_IRQ`.
- Dependencies/integration/risk: depends on `asm/irq.h` for base. Integration is IRQ-domain/static numbering for IP32 drivers. Risk is that some enum members prefixed `__` are not actual IRQs but placeholders.

## `sources/bpf-next/arch/mips/include/asm/ip32/mace.h`
- Purpose: detailed SGI MACE multimedia/communications engine register layout.
- Important symbols/config: top-level `struct sgi_mace` and nested blocks for PCI, ethernet, audio, parallel DMA, ISA control, PS/2, I2C, timers, plus many interrupt/status/control bit definitions and memory windows.
- Dependencies/integration/risk: foundational for IP32 platform drivers. High-risk MMIO header because it encodes packed hardware layout with large padding regions; consumers must match access width and endianness exactly.

## `sources/bpf-next/arch/mips/include/asm/irq.h`
- Purpose: main MIPS IRQ-stack and dispatch interface.
- Important symbols/config: IRQ stack sizing and `irq_stack[]`, `on_irq_stack()`, `irq_canonicalize()` for i8259 cascade remap, `plat_irq_dispatch`, `do_IRQ`, domain IRQ support, CP0 timer/perfcnt IRQ globals, and backtrace trigger hook.
- Dependencies/integration/risk: depends on SMP, MIPS MT regs, and generic IRQ core. Risk is architecture-specific assumptions about IRQ stack frame layout and CP0 interrupt numbering on pre-R2 vs R2+.

## `sources/bpf-next/arch/mips/include/asm/irq_cpu.h`
- Purpose: CPU-local interrupt controller init declarations.
- Important symbols/config: `mips_cpu_irq_init()`, optional OF init hook `mips_cpu_irq_of_init()`.
- Dependencies/integration/risk: simple bridge between platform init and CPU IRQ chip/domain code.

## `sources/bpf-next/arch/mips/include/asm/irq_gt641xx.h`
- Purpose: fixed IRQ numbering and init/dispatch declarations for GT641xx controller interrupts.
- Important symbols/config: base-adjusted IRQ constants for DMA/timers/PCI/CPU/PCI INT lines, `gt641xx_irq_dispatch()`, `gt641xx_irq_init()`.
- Dependencies/integration/risk: numbering depends on `GT641XX_IRQ_BASE` defaulting to `8`; board code may override.

## `sources/bpf-next/arch/mips/include/asm/irq_regs.h`
- Purpose: MIPS implementation of current IRQ `pt_regs` accessors.
- Important symbols/config: `ARCH_HAS_OWN_IRQ_REGS`, `get_irq_regs()`, `set_irq_regs()`.
- Dependencies/integration/risk: stored in `current_thread_info()->regs`; integration point for tracing and generic exception helpers.

## `sources/bpf-next/arch/mips/include/asm/irqflags.h`
- Purpose: low-level local interrupt enable/disable/save/restore primitives and assembly tracing hooks.
- Important symbols/config: fast `di/ei` paths for `CONFIG_CPU_HAS_DIEI`, fallback externs otherwise, `arch_local_save_flags`, `arch_irqs_disabled*`, and assembly macros `TRACE_IRQS_*`.
- Dependencies/integration/risk: depends on hazard macros and CPU status register semantics. Highly correctness-sensitive; restore path has separate “slow, safe” and “fast, dangerous” logic depending on `CONFIG_IRQ_MIPS_CPU`.

## `sources/bpf-next/arch/mips/include/asm/isa-rev.h`
- Purpose: compile-time ISA revision exposure.
- Important symbols/config: `MIPS_ISA_REV` from compiler-defined `__mips_isa_rev`, else `0` for pre-MIPS32/64r1.
- Dependencies/integration/risk: tiny but important input to `cpu-features.h`; risk is confusing build-target ISA with runtime CPU ISA.

## `sources/bpf-next/arch/mips/include/asm/isadep.h`
- Purpose: exposes ISA-family-dependent constants for privilege bit encoding in CP0 status.
- Important symbols/config: `KU_MASK`, `KU_USER`, `KU_KERN`, with different values for `CONFIG_CPU_R3000` versus later CPUs.
- Dependencies/integration/risk: small compatibility shim for code touching old/new status layouts; misuse across CPU families would break mode checks.
