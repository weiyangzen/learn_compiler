## `sources/bpf-next/arch/mips/include/uapi/asm/siginfo.h`
- Purpose: MIPS UAPI override layer for signal info ABI, layered on `asm-generic/siginfo.h`.
- Important symbols: `__ARCH_SIGEV_PREAMBLE_SIZE`, `__ARCH_HAS_SWAPPED_SIGINFO`, and IRIX-compatible redefinitions of `SI_ASYNCIO`, `SI_TIMER`, `SI_MESGQ`.
- Dependencies/integration: depends on generic siginfo layout, but changes user-visible `si_code` values for MIPS userland compatibility.
- Risks/study notes: these constants are ABI surface; changing values would break userspace expecting MIPS/IRIX numbering.

## `sources/bpf-next/arch/mips/include/uapi/asm/signal.h`
- Purpose: defines MIPS user-visible signal numbers, signal sets, `sigaction`, and alternate signal stack ABI.
- Important symbols: `_NSIG`, `sigset_t`, full signal numbering table, `SA_*` flags, `SIGRTMIN/MAX`, `MINSIGSTKSZ`, `SIGSTKSZ`, `stack_t`.
- Dependencies/integration: pulls in `linux/types.h` and `asm-generic/signal-defs.h`; used by libc/syscall ABI, signal frame setup, and assembly offset generation elsewhere.
- Risks/study notes: comments note removed `SA_RESTORER` functionality but preserved bit reservation; signal numbering and structure layout are strict ABI.

## `sources/bpf-next/arch/mips/include/uapi/asm/socket.h`
- Purpose: MIPS socket option UAPI definitions for `setsockopt`, `getsockopt`, and socket timestamp/timeouts.
- Important symbols: `SOL_SOCKET`, large `SO_*` option table, `SCM_*` aliases, old/new timestamp/timeo option numbers, userland `SO_TIMESTAMP*`/`SO_RCVTIMEO` selection logic.
- Dependencies/integration: includes `linux/posix_types.h` and `asm/sockios.h`; the `__BITS_PER_LONG`, `time_t`, `__kernel_long_t` logic is part of y2038-compatible userspace ABI selection.
- Risks/study notes: the conditional remapping of old/new timeout/timestamp options is easy ABI footgun territory on 32-bit userspace.

## `sources/bpf-next/arch/mips/include/uapi/asm/sockios.h`
- Purpose: declares socket-level ioctl numbers for MIPS.
- Important symbols: `FIOGETOWN`, `FIOSETOWN`, `SIOCATMARK`, `SIOCSPGRP`, `SIOCGPGRP`, `SIOCGSTAMP_OLD`, `SIOCGSTAMPNS_OLD`.
- Dependencies/integration: built on `_IOR/_IOW` from `asm/ioctl.h`; consumed by networking and tty/socket ioctl paths.
- Risks/study notes: ioctl numbers are ABI-stable; only old timestamp ioctls are exposed here in the visible snippet.

## `sources/bpf-next/arch/mips/include/uapi/asm/stat.h`
- Purpose: MIPS `stat`/`stat64` UAPI structure definitions, split by `_MIPS_SIM` ABI mode.
- Important symbols: ABI32/NABI32 `struct stat` and `struct stat64`, ABI64 `struct stat`, `STAT_HAVE_NSEC`.
- Dependencies/integration: keyed by `asm/sgidefs.h` ABI selection macros and kernel scalar typedefs from `linux/types.h`.
- Risks/study notes: layout is heavily padded for glibc/kernel compatibility; comments explicitly call out matching old glibc and 64-bit kernel layouts, so field order/padding is critical.

## `sources/bpf-next/arch/mips/include/uapi/asm/statfs.h`
- Purpose: MIPS filesystem stats UAPI, including 32/64-bit variants.
- Important symbols: `fsid_t`, `struct statfs`, ABI-specific `struct statfs64`, and ABI64 `compat_statfs64`.
- Dependencies/integration: depends on `_MIPS_SIM` selection and kernel integer types; used by `statfs` syscalls and compat layers.
- Risks/study notes: ABI32 and ABI64 use different 64-bit forms; comments indicate LFAPI cleanup versus legacy ABI baggage.

## `sources/bpf-next/arch/mips/include/uapi/asm/swab.h`
- Purpose: architecture-optimized byte-swap primitives for MIPS UAPI-visible headers.
- Important symbols: `__SWAB_64_THRU_32__`, inline `__arch_swab16`, `__arch_swab32`, optional `__arch_swab64`.
- Dependencies/integration: guarded on ISA revision and `__mips16`; uses inline assembly (`wsbh`, `rotr`, `dsbh`, `dshd`) for compiler-visible optimized swaps.
- Risks/study notes: availability depends on ISA revision/Loongson; code generation and ABI assumptions differ between 32- and 64-bit builds.

## `sources/bpf-next/arch/mips/include/uapi/asm/sysmips.h`
- Purpose: exposes `sysmips(2)` command numbers still supported by Linux/MIPS.
- Important symbols: `SETNAME`, `FLUSH_CACHE`, `MIPS_FIXADE`, `MIPS_RDNVRAM`, `MIPS_ATOMIC_SET`.
- Dependencies/integration: standalone UAPI constants used by the deprecated `sysmips` syscall.
- Risks/study notes: the comment is important: syscall is deprecated and only this limited command subset is supported.

## `sources/bpf-next/arch/mips/include/uapi/asm/termbits.h`
- Purpose: defines MIPS termios bitfields and termios structure layouts.
- Important symbols: `struct termios`, `termios2`, `ktermios`, `NCCS`, `V*` control indices, `I*`/`O*`/`C*`/`L*` flag bits, baud constants, `TCSANOW/TCSADRAIN/TCSAFLUSH`.
- Dependencies/integration: extends `asm-generic/termbits-common.h`; forms the UAPI contract for tty ioctl handling.
- Risks/study notes: `tcflag_t` is `unsigned int`; `NCCS` is 23; both are ABI-significant. `BOTHER` shares `CBAUDEX`, so userspace parsing must follow Linux semantics.

## `sources/bpf-next/arch/mips/include/uapi/asm/termios.h`
- Purpose: higher-level MIPS tty UAPI structures and modem-line constants.
- Important symbols: `sgttyb`, `tchars`, `ltchars`, `winsize`, `termio`, `TIOCM_*`.
- Dependencies/integration: includes `asm/termbits.h` and `asm/ioctls.h`; supports legacy tty interfaces alongside termios.
- Risks/study notes: comment notes `sg_flags` is SGI-specific `int`, not `short`; `termio.c_cc` uses `NCCS` rather than `NCC`, which is unusual and worth verifying when studying compat paths.

## `sources/bpf-next/arch/mips/include/uapi/asm/types.h`
- Purpose: selects the userspace integer model for MIPS UAPI.
- Important symbols: conditional inclusion of `asm-generic/int-l64.h` versus `int-ll64.h`, controlled by `_MIPS_SZLONG` and `__SANE_USERSPACE_TYPES__`.
- Dependencies/integration: affects userspace-visible scalar type widths for non-kernel builds only.
- Risks/study notes: this header exists to preserve historical userspace expectations; tooling like `perf` can opt into saner types via `__SANE_USERSPACE_TYPES__`.

## `sources/bpf-next/arch/mips/include/uapi/asm/ucontext.h`
- Purpose: defines MIPS `ucontext` plus extensible signal-context payload format.
- Important symbols: `struct extcontext`, `struct msa_extcontext`, `MSA_EXTCONTEXT_MAGIC`, `END_EXTCONTEXT_MAGIC`, `struct ucontext`.
- Dependencies/integration: integrates signal delivery ABI with `stack_t`, `sigcontext`, `sigset_t`; extended contexts are appended after base `ucontext`.
- Risks/study notes: the extensible `magic`/`size` scheme is forward-compatibility infrastructure; parsing must walk variable-sized records safely.

## `sources/bpf-next/arch/mips/include/uapi/asm/unistd.h`
- Purpose: selects syscall number base and syscall table header by MIPS ABI.
- Important symbols: `__NR_Linux` values `4000`/`5000`/`6000`, inclusion of `unistd_o32.h`, `unistd_n64.h`, `unistd_n32.h`.
- Dependencies/integration: driven by `_MIPS_SIM`; this is the top-level syscall numbering ABI selector for userspace.
- Risks/study notes: syscall numbers differ per ABI even on one architecture; analysis of syscalls must always know the active `_MIPS_SIM`.

## `sources/bpf-next/arch/mips/ingenic/Kconfig`
- Purpose: Kconfig menu for Ingenic SoC/board selection.
- Important symbols/config: machine choice entries such as `INGENIC_GENERIC_BOARD`, `JZ4740_QI_LB60`, `JZ4780_CI20`, `X1830_CU1830_NEO`; SoC capability configs like `MACH_JZ4770`, `MACH_X1000`.
- Dependencies/integration: uses `select` to pull CPU generation (`SYS_HAS_CPU_MIPS32_R1/R2`), cache, and highmem support based on board/SoC.
- Risks/study notes: board symbols imply SoC symbols indirectly; configuration review should track `select` chains, not just visible prompts.

## `sources/bpf-next/arch/mips/jazz/Kconfig`
- Purpose: board support toggles for Jazz-family machines.
- Important symbols/config: `ACER_PICA_61`, `MIPS_MAGNUM_4000`, `OLIVETTI_M700`, all gated by `MACH_JAZZ`.
- Dependencies/integration: each selects `DMA_NONCOHERENT`; Magnum also selects `SYS_SUPPORTS_BIG_ENDIAN`.
- Risks/study notes: help text is descriptive only; the real integration effect is the selected platform capability symbols.

## `sources/bpf-next/arch/mips/jazz/Makefile`
- Purpose: build list for Jazz platform code.
- Important symbols/config: `obj-y := irq.o jazzdma.o reset.o setup.o`.
- Dependencies/integration: this is the platform aggregation point; enabled Jazz support links interrupt, DMA, reset, and setup code.
- Risks/study notes: absence of conditional objects means these files are the fixed minimal Jazz support set.

## `sources/bpf-next/arch/mips/jazz/irq.c`
- Purpose: Jazz interrupt controller and timer initialization/dispatch.
- Important symbols: `r4030_lock`, `enable_r4030_irq`, `disable_r4030_irq`, `init_r4030_ints`, `arch_init_irq`, `plat_irq_dispatch`, `r4030_clockevent`, `plat_time_init`.
- Dependencies/integration: uses R4030/Jazz MMIO helpers, i8259 init, CPU IRQ init, wired TLB mappings, and Linux clockevents/request_irq APIs.
- Risks/study notes: dispatch relies on hardwired interrupt priority (`IRQ4` timer, `IRQ2` EISA, `IRQ1` local IO). `plat_time_init` hard-asserts `HZ == 100`.

## `sources/bpf-next/arch/mips/jazz/jazzdma.c`
- Purpose: Jazz R4030 virtual DMA translation and Linux `dma_map_ops` implementation.
- Important symbols: `vdma_init`, `vdma_alloc/free`, `vdma_phys2log/log2phys`, channel control helpers, and exported `jazz_dma_ops`.
- Dependencies/integration: uses an uncached software translation table programmed into R4030 registers; bridges platform DMA hardware to generic DMA API.
- Risks/study notes: allocation uses a simple first-fit page-table allocator with limited bounds; `map_sg` has partial-failure risk because already-mapped entries are not unwound in the visible code.

## `sources/bpf-next/arch/mips/jazz/reset.c`
- Purpose: hard reset path for Jazz machines via keyboard controller.
- Important symbols: `jazz_write_output`, `jazz_write_command`, `kb_wait`, `jazz_machine_restart`.
- Dependencies/integration: uses `jazz_kh` MMIO state from platform headers and is installed as `_machine_restart` in setup code.
- Risks/study notes: restart loops forever issuing controller reset sequence; timeout only prevents waiting forever on input-buffer-full, not exiting the reset loop.

## `sources/bpf-next/arch/mips/jazz/setup.c`
- Purpose: Jazz platform early memory/IO setup and device registration.
- Important symbols: `plat_mem_setup`, `jazz_io_resources`, serial `plat_serial8250_port` table, platform devices for SCSI (`jazz_esp`), Sonic NIC, CMOS RTC, and PC speaker.
- Dependencies/integration: installs wired TLB mappings, IO port base, optional `EISA_bus`, restart handler, preferred console, and `device_initcall` registration of platform devices.
- Risks/study notes: hardware descriptions are static and board-wide; serial clock choice differs for `CONFIG_OLIVETTI_M700`, which is easy to miss when debugging UART issues.

## `sources/bpf-next/arch/mips/kernel/Makefile`
- Purpose: top-level build manifest for generic MIPS kernel objects.
- Important symbols/config: core always-built objects, config-gated clockevent/clocksource/IRQ/SMP/FPU/kexec/perf/etc objects, special `sw-y` switch code selection, `vmlinux.lds` generation, custom `CFLAGS_cpu-bugs64.o`.
- Dependencies/integration: this file expresses architecture feature composition and is the map from Kconfig symbols to implementation units.
- Risks/study notes: many subsystems are mutually exclusive or ABI-specific (`scall32-o32.o`, compat signal files, R3K probe split); build behavior is dominated by config combinatorics here.

## `sources/bpf-next/arch/mips/kernel/access-helper.h`
- Purpose: tiny helpers to fetch addresses and instructions from user or kernel memory without duplicating access-mode branches.
- Important symbols: `__get_addr`, `__get_inst16`, `__get_inst32`.
- Dependencies/integration: wraps `get_user` versus `get_kernel_nofault`; likely consumed by exception/decoder code.
- Risks/study notes: helpers return fault codes directly; callers must propagate failure carefully because they are often used in exception paths.

## `sources/bpf-next/arch/mips/kernel/asm-offsets.c`
- Purpose: compile-time generator of structure offsets/constants for assembly code.
- Important symbols: many `output_*_defines()` functions covering `pt_regs`, `task_struct`, `thread_info`, `thread_struct`, FPU state, MM, `sigcontext`, signal numbers, Octeon COP2, hibernation, PM, KVM, CPS boot config.
- Dependencies/integration: uses `linux/kbuild.h` macros like `OFFSET`/`DEFINE`; emitted constants feed assembly files such as exception entry and boot vectors.
- Risks/study notes: any C structure layout change that is consumed by assembly must be reflected here; config guards mirror assembly consumers and are part of the ABI between C and asm.

## `sources/bpf-next/arch/mips/kernel/bmips_5xxx_init.S`
- Purpose: low-level BMIPS5000 secondary-core initialization, especially cache and Broadcom-specific CP0 setup.
- Important symbols: cache sizing routines `size_i_cache`/`size_d_cache`, `enable_ID`, `l1_init`, `set_branch_pred`, `set_luc`, `set_cwf_tse`, `set_clock_ratio`, `set_zephyr`, `set_llmb`, `core_init`, `clear_jump_target_buffer`, `bmips_5xxx_init`.
- Dependencies/integration: tied to Broadcom BMIPS CP0 extensions and cache op semantics; used from BMIPS reset/SMP vectors.
- Risks/study notes: heavy use of raw CP0 encodings and magic constants; this is silicon-specific bringup code where wrong sequencing can be fatal very early.

## `sources/bpf-next/arch/mips/kernel/bmips_vec.S`
- Purpose: BMIPS reset/NMI/SMP startup vectors and warm restart handling.
- Important symbols: `bmips_smp_movevec`, `bmips_reset_nmi_vec`, `bmips_smp_entry`, `bmips_secondary_reentry`, `bmips_smp_int_vec`, `bmips_enable_xks01`.
- Dependencies/integration: interfaces with BMIPS-specific reset behavior, relocation registers, `start_secondary`, wired TLB setup, and optional `bmips_5xxx_init`.
- Risks/study notes: code distinguishes NMI, soft reset, warm boot, and SMP boot through fragile CP0 state; incorrect platform assumptions here would strand secondary CPUs very early.

## `sources/bpf-next/arch/mips/kernel/branch.c`
- Purpose: branch-delay-slot/exception EPC computation and branch emulation across classic MIPS, microMIPS, MIPS16e, R6 compact branches, DSP/FPU/Octeon variants.
- Important symbols: `__isa_exception_epc`, `__mm_isBranchInstr`, `__microMIPS_compute_return_epc`, `__MIPS16e_compute_return_epc`, `__compute_return_epc_for_insn`, `__compute_return_epc`, `__insn_is_compact_branch`.
- Dependencies/integration: depends on instruction format headers, pt_regs, FPU ownership/state, DSP control, current task state, and userspace instruction fetch via `__get_user`.
- Risks/study notes: this is correctness-critical exception logic; the file mixes ISA emulation, ABI mode bits, branch-likely semantics, and signal forcing on fault, so architecture corner cases dominate.

## `sources/bpf-next/arch/mips/kernel/cacheinfo.c`
- Purpose: exposes MIPS cache hierarchy through generic `cacheinfo`.
- Important symbols: `init_cache_level`, `populate_cache_leaves`, `fill_cpumask_siblings`, `fill_cpumask_cluster`, `populate_cache` macro.
- Dependencies/integration: consumes `current_cpu_data` cache descriptors and sibling/cluster topology helpers; fills `cpu_cacheinfo` used by sysfs/cache topology reporting.
- Risks/study notes: hierarchy assumptions are simple: L1/Vcache per core, Scache per cluster, Tcache system-wide/unified in this view. If platform topology differs, reporting could be misleading.

## `sources/bpf-next/arch/mips/kernel/cevt-bcm1480.c`
- Purpose: BCM1480 per-CPU timer clockevent driver.
- Important symbols: `sibyte_set_periodic`, `sibyte_shutdown`, `sibyte_next_event`, `sibyte_counter_handler`, per-CPU `sibyte_hpt_clockevent`, `sb1480_clockevent_init`.
- Dependencies/integration: uses SiByte/Broadcom SCD timer registers, IRQ mapping/masking helpers, and Linux clockevents API.
- Risks/study notes: assumes four general-purpose timers max (`BUG_ON(cpu > 3)`); interrupt is remapped to IP4 explicitly.

## `sources/bpf-next/arch/mips/kernel/cevt-ds1287.c`
- Purpose: DS1287 RTC-backed periodic clockevent driver.
- Important symbols: `ds1287_timer_state`, `ds1287_set_base_clock`, shutdown/periodic methods, `ds1287_interrupt`, `ds1287_clockevent_init`.
- Dependencies/integration: built around CMOS RTC register access and generic clockevent registration.
- Risks/study notes: oneshot is effectively unsupported (`set_next_event` returns `-EINVAL`); driver is periodic-only despite exposing generic clockevent structure.

## `sources/bpf-next/arch/mips/kernel/cevt-gt641xx.c`
- Purpose: GT641xx timer0 clockevent support.
- Important symbols: base clock setter/state checker, timer0 shutdown/oneshot/periodic handlers, `gt641xx_timer0_clockevent`, init via `arch_initcall`.
- Dependencies/integration: uses raw GT register macros and a raw spinlock around timer control register updates.
- Risks/study notes: initialization silently does nothing if `gt641xx_base_clock` was never set; correctness depends on external platform code calling the setter first.

## `sources/bpf-next/arch/mips/kernel/cevt-r4k.c`
- Purpose: CP0 Count/Compare-based per-CPU oneshot clockevent support for generic MIPS.
- Important symbols: `mips_next_event`, `calculate_min_delta`, `c0_compare_interrupt`, `c0_compare_int_usable`, `get_c0_compare_int`, cpufreq notifier, `r4k_clockevent_init`.
- Dependencies/integration: couples CP0 counter/compare semantics, perf counter sharing, per-CPU clockevent devices, IRQ routing hook, and cpufreq updates.
- Risks/study notes: virtualization and shared perf IRQs are explicit complexity drivers; `calculate_min_delta` exists to avoid too-small deltas under emulation/hypervisor latency.

## `sources/bpf-next/arch/mips/kernel/cevt-sb1250.c`
- Purpose: SB1250 per-CPU timer clockevent driver, closely related to BCM1480 variant.
- Important symbols: shutdown/periodic/next_event methods, `sibyte_counter_handler`, per-CPU clockevent/name storage, `sb1250_clockevent_init`.
- Dependencies/integration: uses SB1250 SCD timer and interrupt map registers plus Linux clockevents/IRQ APIs.
- Risks/study notes: `BUG_ON(cpu > 2)` because timer 3 is reserved as HPT; unlike BCM1480, only CPUs 0-2 get event timers in the visible design.

## `sources/bpf-next/arch/mips/kernel/cevt-txx9.c`
- Purpose: Toshiba TXx9 timer clocksource + clockevent implementation.
- Important symbols: `txx9_clocksource`, `txx9_clocksource_init`, `txx9_clock_event_device`, timer state methods, `txx9_clockevent_init`, `txx9_tmr_init`.
- Dependencies/integration: uses MMIO timer registers, `sched_clock`, and generic clocksource/clockevent APIs.
- Risks/study notes: one hardware block serves both clocksource and clockevent roles; initialization order matters because `txx9_tmr_init` hard-resets timer state.

## `sources/bpf-next/arch/mips/kernel/cmpxchg.c`
- Purpose: implements sub-word exchange/compare-exchange by looping over aligned 32-bit `arch_cmpxchg`.
- Important symbols: `__xchg_small`, `__cmpxchg_small`.
- Dependencies/integration: relies on `arch_cmpxchg`, `GENMASK`, endianness-sensitive shift calculation, and natural alignment assumptions.
- Risks/study notes: sub-word atomics are synthesized, not native; misalignment is only warned, not prevented, so callers must obey alignment contracts.

## `sources/bpf-next/arch/mips/kernel/cps-vec-ns16550.S`
- Purpose: minimal UART output routines for CPS BEV exception dumping via NS16550-compatible hardware.
- Important symbols: `_mips_cps_putc`, `_mips_cps_puts`, `_mips_cps_putx4/8/16/32/64`, `mips_cps_bev_dump`.
- Dependencies/integration: parameterized by `CONFIG_MIPS_CPS_NS16550_*`; used from CPS BEV exception vectors when early memory/stack may be unsafe.
- Risks/study notes: intentionally stackless/minimal except for register juggling; register width and bus width are compile-time configuration-sensitive.

## `sources/bpf-next/arch/mips/kernel/cps-vec.S`
- Purpose: MIPS CPS core boot, exception vectors, MT/VP startup, cache init, and optional suspend helpers.
- Important symbols: `mips_cps_core_boot`, exception stubs, `mips_cps_core_init`, `mips_cps_get_bootcfg`, `mips_cps_boot_vpes`, `mips_cps_cache_init`, optional `mips_cps_pm_save/restore`.
- Dependencies/integration: ties together CM/CPC/GCR registers, EVA init, boot config structs from `asm-offsets`, MT ASE or VP support, and optional NS16550 BEV dump helpers.
- Risks/study notes: highly config- and ISA-sensitive. It mixes cluster/core/VPE topology logic with very early cache/coherency transitions, so it is a prime place for boot-order bugs.

## `sources/bpf-next/arch/mips/kernel/cpu-probe.c`
- Purpose: main CPU feature/ISA/cache/TLB/FPU/virtualization capability detection for modern MIPS families.
- Important symbols: boot-arg toggles (`nodsp`, `nohtw`, `noftlb`), config decoders `decode_config0..5`, family-specific `cpu_probe_*` functions, `cpu_probe`, `cpu_report`, MMID disable path.
- Dependencies/integration: consumes CP0 config space, vendor-specific registers, feature macros, FPU/MSA probing, ELF platform strings, exception-space reservation, and virtualization guest capability probing.
- Risks/study notes: this is central architecture feature synthesis. Small mis-detections cascade into ABI, TLB, FPU, and scheduler behavior. The FTLB/MMID probing and family quirks are especially subtle.

## `sources/bpf-next/arch/mips/kernel/cpu-r3k-probe.c`
- Purpose: reduced CPU probing path for R2000/R3000 configurations.
- Important symbols: `cpu_probe`, `cpu_report`, `cpu_has_confreg`.
- Dependencies/integration: much simpler than `cpu-probe.c`; only legacy PRID decoding, FPU presence, TLB size, and exception-space reservation are handled.
- Risks/study notes: separate file exists because R3K lacks later config-register model; consumers must not assume features available in the generic probe path.

## `sources/bpf-next/arch/mips/kernel/crash.c`
- Purpose: crash/kexec shutdown coordination, especially SMP CPU stop and register capture.
- Important symbols: `crashing_cpu`, `cpus_in_crash`, `crash_shutdown_secondary`, `crash_kexec_prepare_cpus`, `crash_smp_send_stop`, `default_machine_crash_shutdown`.
- Dependencies/integration: hooks into panic/kexec flow, `crash_save_cpu`, SMP IPIs, per-CPU online state, and `kexec_ready_to_reboot`.
- Risks/study notes: secondary CPUs busy-wait until reboot-ready; partial register fallback logic uses IRQ regs or top-of-stack regs, so captured state may be approximate.

## `sources/bpf-next/arch/mips/kernel/crash_dump.c`
- Purpose: exposes old-memory page copying for crash dump reads.
- Important symbols: `copy_oldmem_page`.
- Dependencies/integration: uses `kmap_local_pfn`, `copy_to_iter`, `kunmap_local`; participates in `CONFIG_CRASH_DUMP` oldmem access.
- Risks/study notes: minimal wrapper, but correctness depends on caller-provided PFN/offset bounds and iterator handling.

## `sources/bpf-next/arch/mips/kernel/csrc-bcm1480.c`
- Purpose: BCM1480 clocksource using the ZBbus cycle counter.
- Important symbols: `bcm1480_hpt_read`, `bcm1480_clocksource`, `sb1480_read_sched_clock`, `sb1480_clocksource_init`.
- Dependencies/integration: derives frequency from system PLL config registers and registers both clocksource and `sched_clock`.
- Risks/study notes: frequency computation is platform-specific and inferred from PLL divider bits; if those semantics change, timekeeping breaks.

## `sources/bpf-next/arch/mips/kernel/csrc-ioasic.c`
- Purpose: DEC I/O ASIC free-running counter clocksource.
- Important symbols: `dec_ioasic_hpt_read`, `clocksource_dec`, `dec_ioasic_read_sched_clock`, `dec_ioasic_clocksource_init`.
- Dependencies/integration: calibrates against DS1287 periodic timer state, then registers clocksource and `sched_clock`.
- Risks/study notes: early ASIC revisions may lack the counter; init returns `-ENXIO` if calibration yields zero frequency.

## `sources/bpf-next/arch/mips/kernel/csrc-r4k.c`
- Purpose: generic R4K CP0 Count-based clocksource and optional `sched_clock`.
- Important symbols: `clocksource_mips`, `rdhwr_count`, `rdhwr_count_usable`, cpufreq instability handling, `init_r4k_clocksource`.
- Dependencies/integration: uses CP0 Count, optional user-mode RDHWR exposure for VDSO, and cpufreq notifier to mark the source unstable.
- Risks/study notes: VDSO use is gated by a QEMU-bug probe; `sched_clock` is disabled when CPU frequency changes or multi-CPU stability guarantees are absent.

## `sources/bpf-next/arch/mips/kernel/csrc-sb1250.c`
- Purpose: SB1250 free-running high-precision timer clocksource.
- Important symbols: `sb1250_hpt_get_cycles`, `bcm1250_clocksource`, `sb1250_read_sched_clock`, `sb1250_clocksource_init`.
- Dependencies/integration: repurposes timer #3 as continuous down-counter and converts it to increasing cycle count.
- Risks/study notes: timer 3 is dedicated here, which constrains clockevent allocation elsewhere; width is only 23 bits, so wrap behavior matters for consumers.

## `sources/bpf-next/arch/mips/kernel/early_printk.c`
- Purpose: generic PROM-backed early console registration.
- Important symbols: `early_console_write`, `early_console_prom`, `setup_early_printk`.
- Dependencies/integration: depends on architecture `prom_putchar` and global `early_console`; registers a boot console with newline-to-CRLF translation.
- Risks/study notes: trivial but foundational for very early diagnostics before full console bringup.

## `sources/bpf-next/arch/mips/kernel/early_printk_8250.c`
- Purpose: 8250-based implementation of `prom_putchar` for early printk.
- Important symbols: `setup_8250_early_printk_port`, `serial_in`, `serial_out`, `prom_putchar`, static base/reg_shift/timeout config.
- Dependencies/integration: provides the backend used by `early_printk.c` on platforms routing early output to an 8250 UART.
- Risks/study notes: if `serial8250_base` is unset, output is silently dropped; timeout-based polling avoids hard hangs but may lose characters.

## `sources/bpf-next/arch/mips/kernel/elf.c`
- Purpose: MIPS ELF loader policy for FP ABI mode selection, NaN personality, and executable-stack implied exec behavior.
- Important symbols: `mips_use_nan_legacy`, `mips_use_nan_2008`, `arch_elf_pt_proc`, `arch_check_elf`, `mips_set_personality_fp`, `mips_set_personality_nan`, `mips_elf_read_implies_exec`.
- Dependencies/integration: parses `PT_MIPS_ABIFLAGS`, ELF header flags, current CPU/FPU capabilities, and thread flags/FCR31 state during exec.
- Risks/study notes: this is ABI-policy code, not mere parsing. O32 FP64/FRE/FR0/FR1 compatibility rules are subtle, and interpreter/executable combinations are explicitly validated.

## `sources/bpf-next/arch/mips/kernel/entry.S`
- Purpose: common return-from-exception/IRQ/syscall assembly path and hazard barrier helper.
- Important symbols: `ret_from_exception`, `ret_from_irq`, `resume_userspace`, `work_pending`, `syscall_exit`, `restore_all`, `syscall_exit_partial`, `mips_ihb`.
- Dependencies/integration: tightly coupled to `thread_info` flags, `pt_regs` layout, scheduler entry points, signal/notify resume, tracing, and preemption config.
- Risks/study notes: this is core control-flow glue. Small flag/ordering mistakes here affect interrupt return, syscall exit work, and preemption safety across the whole architecture.
