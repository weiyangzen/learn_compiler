## `sources/bpf-next/arch/mips/include/asm/stackframe.h`
- Core exception/context-switch assembly macros for saving/restoring `pt_regs` state, stack switching, CFI emission, and CP0 status transitions; this is the low-level contract between entry/return assembly and the C-visible register layout from `asm-offsets.h`.
- Important symbols: `SAVE_SOME/ALL`, `RESTORE_SOME/ALL`, `get_saved_sp`, `set_saved_sp`, `CLI/STI/KMODE`, `STATMASK`, plus many CPU/config branches (`CONFIG_SMP`, `CONFIG_64BIT`, `CONFIG_CPU_*`, `CONFIG_EVA`, Octeon, SmartMIPS, MIPSR6); dependencies include `asm.h`, `asmmacro.h`, `mipsregs.h`, `thread_info.h`, and the `kernelsp` array symbol.
- Risks/study notes: extremely ABI/layout-sensitive to `struct pt_regs` offsets and thread-info placement; speculative-execution and CPU-erratum workarounds are embedded here, so edits can silently break exception return, unwinding, or per-CPU stack handling.

## `sources/bpf-next/arch/mips/include/asm/stackprotector.h`
- Tiny arch glue for GCC stack protector setup on boot: seeds `current->stack_canary` and the global `__stack_chk_guard`.
- Key dependency is `get_random_canary()` plus `current`; the comment notes a MIPS limitation that GCC expects a global guard, so SMP cannot use per-task canaries here.
- Risk/study note: `boot_init_stack_canary()` must stay `__always_inline` and only be called from non-returning boot paths, or compiler/runtime assumptions can break.

## `sources/bpf-next/arch/mips/include/asm/stacktrace.h`
- Declares unwind helpers and provides `prepare_frametrace()` to snapshot general-purpose registers and a synthetic PC into a `pt_regs` buffer for backtrace/debug paths.
- `CONFIG_KALLSYMS` gates real unwinding APIs vs stubbed fallback; inline asm relies on `PTR_LA`, `LONG_S/L`, `LONGSIZE`, `ptrace.h`, and `memset()` when symbols are unavailable.
- Risk/study note: the register dump order must match `pt_regs.regs[]`; incorrect asm stringification or layout drift will corrupt stack traces.

## `sources/bpf-next/arch/mips/include/asm/string.h`
- Arch capability declaration header advertising MIPS-provided `memset`, `memcpy`, and `memmove`.
- The `__HAVE_ARCH_*` macros steer generic kernel headers to prefer these implementations.
- Study note: this file is only an interface surface; performance/correctness live in external arch string routines.

## `sources/bpf-next/arch/mips/include/asm/switch_to.h`
- Scheduler context-switch wrapper: coordinates `resume(prev,next,next_ti)` with FPU affinity cleanup, DSP/COP2 save-restore, LL/SC state clearing, userlocal register updates, and watch register restore.
- Important symbols/macros: `switch_to`, `__mips_mt_fpaff_switch_to`, `__clear_r5_hw_ll_bit`, `__clear_software_ll_bit`, `__sanitize_fcr31`; depends on FPU/DSP/COP2/watch helpers, `KSTK_STATUS`, `task_thread_info`, and many CPU feature flags.
- Risks/study notes: new threads skip all code after `resume()`, so pre-resume ordering matters; LLBit and FP exception sanitization are subtle architectural correctness requirements, not optional optimizations.

## `sources/bpf-next/arch/mips/include/asm/sync.h`
- Defines assembler/preprocessor machinery for emitting MIPS `sync` instructions with architecture- and bug-specific variants for completion/order barriers.
- Key symbols: `__SYNC_full/rmb/wmb/giniv`, reason flags like `__SYNC_weak_ordering`, Loongson and Octeon workaround selectors, and `__SYNC()/__SYNC_ELSE()`; assembly emission is gated by `CONFIG_CPU_HAS_SYNC`.
- Risk/study note: semantics are intentionally conservative today (`full` for most cases); barrier weakening here would affect memory-model correctness across atomic, SMP, and icache/TLB invalidation code.

## `sources/bpf-next/arch/mips/include/asm/syscall.h`
- MIPS syscall register ABI helper layer implementing the asm-generic syscall access hooks for tracing, seccomp, ptrace, audit, and restart paths.
- Important pieces: indirect O32 `syscall()` detection via `regs->regs[2] == __NR_syscall`, per-task cached syscall number in `thread_info->syscall`, argument extraction from `regs[4..]` vs `regs->args[]`, and arch audit tagging in `syscall_get_arch()`.
- Risks/study notes: O32/N32/N64 and 32-bit-register compat handling are intertwined; changing register selection or sign-extension rules would break tracing, seccomp filtering, or userspace ABI.

## `sources/bpf-next/arch/mips/include/asm/syscalls.h`
- Prototype surface for MIPS-specific syscall entry points and compat helpers.
- Highlights include signal-return trampolines, MIPS MT affinity syscalls, and 32-bit compat entry points for `fallocate`, `fadvise64_64`, `readahead`, and `sync_file_range`.
- Study note: this header is ABI-facing glue; symbol names must match assembly/syscall-table references exactly.

## `sources/bpf-next/arch/mips/include/asm/thread_info.h`
- Defines the low-level per-thread structure shared with the kernel stack and exception entry code, along with thread flag bits and stack-size geometry.
- Important symbols: `struct thread_info`, `INIT_THREAD_INFO`, `$28`-backed `current_thread_info()`, `THREAD_SIZE/THREAD_MASK`, `TIF_*` and `_TIF_*` flags, syscall/work masks, and CP0 CPU-ID extraction constants for SMP entry.
- Risks/study notes: comments explicitly warn that assembly constants must track struct layout; the `$28/$gp` register contract is fundamental to MIPS kernel entry, VDSO exclusions, and fast current lookup.

## `sources/bpf-next/arch/mips/include/asm/time.h`
- Declares board/CPU timer initialization hooks and lightweight wrappers for clockevent/clocksource setup.
- Key symbols: `plat_time_init`, `mips_hpt_frequency`, `perf_irq`, `get_c0_compare_int`, `r4k_clockevent_init`, `init_r4k_clocksource`, and `clockevent_set_clock()`.
- Study note: most behavior is config-gated (`CONFIG_CEVT_R4K`, `CONFIG_CSRC_R4K`), so this header mainly standardizes arch timer integration points.

## `sources/bpf-next/arch/mips/include/asm/timex.h`
- Provides cycle-counter access policy and entropy fallback logic around CP0 count/random registers.
- Important symbols: `CLOCK_TICK_RATE`, `cycles_t`, `can_use_mips_counter()`, `get_cycles()`, `random_get_entropy()`; depends on CPU feature macros, `read_c0_prid/count/random`, and known R4000 compare erratum handling.
- Risks/study notes: `can_use_mips_counter()` is optimized to avoid touching slow global feature data on the fast path; counter availability and errata are architecture-sensitive.

## `sources/bpf-next/arch/mips/include/asm/tlb.h`
- Small TLB helper header defining unique `EntryHi` generators and wired-entry counting.
- Key symbols: `UNIQUE_ENTRYHI`, `UNIQUE_GUEST_ENTRYHI`, `num_wired_entries()`, with R6 masking of `read_c0_wired()`.
- Study note: integration is via inclusion of `asm-generic/tlb.h`; these helpers feed low-level TLB refill/flush code.

## `sources/bpf-next/arch/mips/include/asm/tlbdebug.h`
- Declares TLB debugging dump routines.
- Interface is minimal: `dump_tlb_regs()` and `dump_tlb_all()`.
- Study note: purely diagnostic surface; implementation details are elsewhere.

## `sources/bpf-next/arch/mips/include/asm/tlbex.h`
- Interface for runtime construction of TLB refill/exception handlers using the MIPS micro-assembler (`uasm`).
- Important symbols: `enum tlb_write_entry`, builder functions such as `build_get_ptep`, `build_update_entries`, `build_tlb_write_entry`, `build_tlb_refill_handler`, plus exported handler bounds like `handle_tlbl_end[]`.
- Risks/study notes: generated exception code is instruction-encoding sensitive; this header sits at the boundary between MM code and dynamic trap-handler synthesis.

## `sources/bpf-next/arch/mips/include/asm/tlbflush.h`
- Declares local and SMP-aware TLB flush APIs for page/range/mm/kernel invalidation.
- Integration role: on SMP it exposes real cross-CPU flush functions; on UP it aliases generic names to local flushes or `drop_mmu_context(mm)`.
- Study note: correctness depends on matching MM context invalidation semantics, especially the UP `flush_tlb_mm(mm)` shortcut.

## `sources/bpf-next/arch/mips/include/asm/tlbmisc.h`
- Declares `add_wired_entry()` for installing fixed TLB mappings and advancing the wired register.
- This is a narrow hardware-management interface used by board/platform or MM init code.
- Study note: wired TLB manipulation is global CPU state and inherently low-level.

## `sources/bpf-next/arch/mips/include/asm/topology.h`
- SMP topology mapping helpers exposing package/core/sibling relationships from `cpu_data[]`.
- Key macros: `topology_physical_package_id`, `topology_core_id`, `topology_core_cpumask`, `topology_sibling_cpumask`, plus `cpu_primary_thread_mask`.
- Study note: purely arch-to-generic topology glue; correctness depends on populated `cpu_data` and cpumask arrays.

## `sources/bpf-next/arch/mips/include/asm/traps.h`
- Central declaration header for trap/exception handling callbacks, board exception setup hooks, NMI notifier registration, and core trap entry points.
- Important symbols: `MIPS_BE_*` backend statuses, board hook function pointers, `reserve_exception_space`, `VECTORSPACING`, `nmi_notifier(...)`, and many `do_*` handlers (`do_page_fault`, `do_fpe`, `do_reserved`, etc.).
- Risks/study notes: this is the public contract between board code, low-level vectors, and C trap handlers; signatures and exported vector symbols are ABI-like inside the arch port.

## `sources/bpf-next/arch/mips/include/asm/txx9/boards.h`
- Board-vector registration stub for Toshiba TXx9 boards, only emitting `BOARD_VEC(...)` entries when `CONFIG_TOSHIBA_RBTX4927` is enabled.
- Integration role: likely included by board-selection machinery to enumerate supported board vectors.
- Study note: macro-driven and config-only; no runtime logic here.

## `sources/bpf-next/arch/mips/include/asm/txx9/dmac.h`
- Public DMAC platform-data definitions for Toshiba TXx9 SoCs.
- Key symbols: `txx9dmac_platform_data`, per-channel `txx9dmac_chan_platform_data`, slave descriptor `txx9dmac_slave`, channel limit `TXX9_DMA_MAX_NR_CHANNELS`, and `txx9_dmac_init(...)`.
- Study note: this is Linux DMAEngine integration glue; 64-bit register support is a notable configuration knob.

## `sources/bpf-next/arch/mips/include/asm/txx9/generic.h`
- Shared TXx9 platform abstraction layer exposing clock/resource globals, board vector callbacks, device init helpers, and small utility code.
- Important symbols: `txx9_ce_res`/`TXX9_CE`, clocks (`txx9_master_clock`, `txx9_cpu_clock`, `txx9_gbus_clock`), `struct txx9_board_vec`, many peripheral init hooks, and helper `__fls8()`.
- Risks/study notes: broad integration hub for board bring-up; much of TXx9 board code depends on these globals and callback slots being initialized in the right order.

## `sources/bpf-next/arch/mips/include/asm/txx9/pci.h`
- TXx9 PCI host-controller interface and policy definitions.
- Key symbols: `txx9_primary_pcic`, `txx9_alloc_pci_controller`, PCI clock/error option flags, `enum txx9_pci_err_action`, and optional board-specific `txx9_board_pcibios_setup`.
- Study note: combines host bridge resource setup with command-line/board policy hooks.

## `sources/bpf-next/arch/mips/include/asm/txx9/rbtx4927.h`
- Board-specific address map and IRQ definitions for the RBTX4927 platform.
- Important content: PCI MEM/IO windows, IOC register MMIO addresses, interrupt bit/IRQ mappings, ISA I/O offset selection, RTL8019 Ethernet base/IRQ, and prototypes for PROM/IRQ/PCI IRQ-map setup.
- Risks/study notes: these constants are hard board ABI; wrong offsets or interrupt mappings would break basic device discovery.

## `sources/bpf-next/arch/mips/include/asm/txx9/smsc_fdc37m81x.h`
- Register map and config helpers for the SMSC FDC37M81x Super I/O chip.
- Key symbols: config register numbers, logical device IDs, enter/exit keys, chip ID, and accessor/init prototypes (`smsc_fdc37m81x_config_get/set`, `init`).
- Study note: direct port-programming interface; correctness depends on chip-specific sequencing.

## `sources/bpf-next/arch/mips/include/asm/txx9/tx4927.h`
- Main SoC register map and bitfield definitions for Toshiba TX4927, plus low-level MMIO helper functions.
- Important symbols: register base addresses, interrupt numbering, `struct tx4927_*_reg`, large sets of `CCFG/PCFG/CLKCTR` bit masks, MMIO pointer macros, geometry helpers (`TX4927_SDRAMC_*`, `TX4927_EBUSC_*`), and `txx9_clear64/set64` plus `tx4927_ccfg_*`.
- Risks/study notes: mixes 32/64-bit-safe raw MMIO access with interrupt disabling on 32-bit builds; many board and peripheral drivers will treat these register layouts as fixed hardware ABI.

## `sources/bpf-next/arch/mips/include/asm/txx9/tx4927pcic.h`
- Detailed PCI controller register layout and bit definitions for the TX4927 host bridge.
- Important symbols: `struct tx4927_pcic_reg`, status/mask bits for host/PCI/DMA paths, window-enable flags, IDSEL-slot conversion, and setup/debug/IRQ prototypes such as `tx4927_pcic_setup()` and `tx4927_pcierr_interrupt()`.
- Study note: this is binary-tooling relevant because register packing and offsets must exactly match hardware; driver logic will depend on these masks.

## `sources/bpf-next/arch/mips/include/asm/txx9/tx4938.h`
- TX4938/TX4937 SoC register map layered on top of TX4927 compatibility, with added SRAMC/NDFMC/second PCI/DMA/SPI/Ethernet features.
- Important symbols: expanded register bases, IRQ map, `CCFG/PCFG/CLKCTR` bits, DMA controller bitfields, pointer macros, and init/setup prototypes (`tx4938_*`).
- Risks/study notes: heavy reuse of TX4927 helpers makes shared assumptions easy to miss; board code must distinguish same-address compatibility from genuinely new peripherals and clocks.

## `sources/bpf-next/arch/mips/include/asm/txx9irq.h`
- TX39/TX49 interrupt-controller base numbering and public API.
- Key symbols: `TXX9_IRQ_BASE` derived from CPU or i8259 base, `TXx9_MAX_IR`, and prototypes `txx9_irq_init`, `txx9_irq`, `txx9_irq_set_pri`.
- Study note: this is the bridge from generic IRQ numbering into TXx9-specific controller state.

## `sources/bpf-next/arch/mips/include/asm/txx9pio.h`
- Register layout for TXx9 GPIO/PIO controller and a GPIO init prototype.
- `struct txx9_pio_reg` describes direct MMIO register ordering used by low-level code.
- Study note: no policy here; only hardware layout and init entry point.

## `sources/bpf-next/arch/mips/include/asm/txx9tmr.h`
- TXx9 timer register layout, mode/status bit definitions, and init prototypes for clocksource/clockevent/timer bring-up.
- Important symbols: `struct txx9_tmr_reg`, `TXx9_TMTCR_*`, `TXx9_TMITMR_*`, `TXx9_TMWTMR_*`, `TXX9_TIMER_BITS`, and `txx9_clocksource_init/clockevent_init/tmr_init`.
- Study note: timer mode constants are shared by watchdog and interval paths, so misuse could alter both timekeeping and reset behavior.

## `sources/bpf-next/arch/mips/include/asm/types.h`
- Simple arch type bridge pulling in `asm-generic/int-ll64.h`.
- Integration role: establishes MIPS integer type model without adding local typedefs.
- Study note: intentionally thin header.

## `sources/bpf-next/arch/mips/include/asm/uaccess.h`
- Main MIPS user-access implementation: `get_user/put_user`, raw copy helpers, clear-user, string-from-user, exception-table based fault recovery, and module-safe call stubs for assembly helpers.
- Important symbols: `TASK_SIZE_MAX`, `__UA_*` address-mode macros, `__get_data_asm/__put_data_asm`, 32/64-bit doubleword special cases, `raw_copy_{from,to}_user`, `__clear_user`, `strncpy_from_user`, `strnlen_user`; depends on `asm-eva.h`, `extable.h`, `access_ok`, and external asm routines.
- Risks/study notes: this file is highly ABI- and exception-path-sensitive; fixup sections and `__ex_table` entries are the fault-containment mechanism, and 32-bit vs 64-bit inline asm paths differ materially.

## `sources/bpf-next/arch/mips/include/asm/uasm.h`
- Public interface to the MIPS micro-assembler used to emit instructions and patch relocations/labels at runtime.
- Important symbols: hundreds of `uasm_i*` instruction emitters, convenience ISA-width aliases (`UASM_i_*`), safe 64-bit shift/rotate helpers, `struct uasm_label`, `struct uasm_reloc`, and relocation/branch helper APIs.
- Risks/study notes: this is effectively a code-generation ABI for exception/TLB handler builders; argument ordering macros and 32/64-bit aliases must match actual encoding functions precisely.

## `sources/bpf-next/arch/mips/include/asm/unaligned-emul.h`
- Macro library for emulating unaligned loads/stores in kernel or user address spaces with endian-aware inline asm and fault fixups.
- Important symbols: `LoadHW/W/WU/DW`, `StoreHW/W/DW` families, big- vs little-endian implementations, and fallbacks for CPUs lacking `lwl/lwr/ldl/ldr` or `swl/swr/sdl/sdr`.
- Risks/study notes: this is extremely subtle: endianness, CPU capability, and exception-table coverage all affect correctness; these macros underpin trap emulation paths and must preserve sign/zero extension semantics.

## `sources/bpf-next/arch/mips/include/asm/unistd.h`
- MIPS syscall namespace and arch feature-selection header.
- Important symbols: syscall base numbers for O32/N64/N32, `NR_syscalls` selection by config, and `__ARCH_WANT_*` feature knobs that shape generic syscall exposure.
- Study note: this is part build/config and part ABI definition; wrong base values would desynchronize syscall tables and userspace numbering.

## `sources/bpf-next/arch/mips/include/asm/unroll.h`
- Compile-time explicit loop-unrolling macro for hot paths, implemented as a large `switch` with `fallthrough`.
- Key behavior: enforces compile-time constant iteration count, supports 0..32 only, and calls a `__compiletime_error` stub on unsupported counts.
- Study note: used when compiler heuristics are not trusted; code-size vs performance tradeoff is explicit.

## `sources/bpf-next/arch/mips/include/asm/uprobes.h`
- MIPS uprobes arch state definition, including software-breakpoint encodings and per-probe/per-task saved state.
- Important symbols: `uprobe_opcode_t`, `MAX_UINSN_BYTES`, `UPROBE_BRK_UPROBE`, `UPROBE_SWBP_INSN_SIZE`, `struct arch_uprobe`, `struct arch_uprobe_task`.
- Risk/study note: comments explicitly exclude microMIPS handling here; classic 4-byte instruction assumptions could be a porting boundary.

## `sources/bpf-next/arch/mips/include/asm/vdso.h`
- Kernel-side metadata structure for a built MIPS VDSO image and declarations for ABI-specific images.
- Important symbols: `struct mips_vdso_image`, offsets for `sigreturn` trampolines, embedded `vm_special_mapping`, and optional `vdso_image_o32/n32`.
- Study note: build system autogenerates much of the underlying image data; kernel runtime fills mapping page arrays.

## `sources/bpf-next/arch/mips/include/asm/vdso/clocksource.h`
- Declares the MIPS VDSO clock modes exported to generic VDSO time code.
- Modes listed are `VDSO_CLOCKMODE_R4K` and `VDSO_CLOCKMODE_GIC`.
- Study note: tiny config surface, but it constrains which counters userspace fastpaths may consume.

## `sources/bpf-next/arch/mips/include/asm/vdso/gettimeofday.h`
- Userspace/VDSO-side fallback syscall stubs and hardware counter readers for time syscalls.
- Important symbols: `gettimeofday_fallback`, `clock_gettime*_fallback`, `clock_getres*_fallback`, `read_r4k_count`, `read_gic_count`, `__arch_get_hw_counter`, `mips_vdso_hres_capable`, and `__arch_get_vdso_u_time_data`; depends on ABI (`_MIPS_SIM`) and clocksource configs.
- Risks/study notes: register-clobber lists and syscall numbers are ABI-critical; the fastpath must tolerate concurrent VDSO data updates and explicitly falls back on races.

## `sources/bpf-next/arch/mips/include/asm/vdso/processor.h`
- Defines `cpu_relax()` for VDSO/userspace spin loops.
- Special case: Loongson64 uses `smp_mb()` to flush the SFB write buffer; other CPUs use plain `barrier()`.
- Study note: this documents an architecture-specific forward-progress workaround exposed even in VDSO code.

## `sources/bpf-next/arch/mips/include/asm/vdso/vdso.h`
- VDSO-side support for locating the shared time-data page and, optionally, the GIC counter MMIO page.
- Important symbols: `__VDSO_PAGES`, `get_vdso_time_data()`, and `get_gic()`; implementation uses PC-relative tricks for pre-R6 and `lapc` on R6 because ld.so does not relocate the VDSO.
- Risks/study notes: this is relocation-sensitive handcrafted asm; any accidental GOT or absolute relocation use would break the VDSO.

## `sources/bpf-next/arch/mips/include/asm/vdso/vsyscall.h`
- Thin wrapper around asm-generic VDSO/vsyscall support after including MIPS page definitions and datapage types.
- Integration role: establishes the right include order and arch constants for generic VDSO helpers.
- Study note: mostly plumbing.

## `sources/bpf-next/arch/mips/include/asm/vermagic.h`
- Builds the architecture-specific module vermagic string from CPU family and 32/64-bit kernel type.
- Important symbols: large `CONFIG_CPU_*` selector tree for `MODULE_PROC_FAMILY`, `MODULE_KERNEL_TYPE`, and `MODULE_ARCH_VERMAGIC`.
- Risk/study note: missing a CPU config triggers a build-time `#error`; this directly affects module load compatibility checks.

## `sources/bpf-next/arch/mips/include/asm/vga.h`
- MIPS VGA text-memory helpers mapping VGA RAM into uncached KSEG1 and forcing little-endian access semantics for text mode.
- Important symbols: `VGA_MAP_MEM`, `vga_readb/writeb`, `scr_writew`, `scr_readw`, `scr_memsetw`, and `VT_BUF_HAVE_*` flags.
- Study note: the explicit endian conversions matter because VGA/MDA text memory is little-endian regardless of CPU endianness.

## `sources/bpf-next/arch/mips/include/asm/video.h`
- Framebuffer/video arch glue adding `pgprot_framebuffer()` and 64-bit `fb_readq/fb_writeq` that generic helpers cannot synthesize for MIPS.
- `pgprot_framebuffer()` unconditionally selects noncached mappings.
- Study note: the comment highlights a broader architectural gap: MIPS lacks generic `__raw_` I/O macro integration expected by asm-generic video helpers.

## `sources/bpf-next/arch/mips/include/asm/vmalloc.h`
- Empty arch vmalloc header.
- Integration role is simply satisfying include structure for generic code.
- Study note: absence of overrides implies generic vmalloc behavior is sufficient here.

## `sources/bpf-next/arch/mips/include/asm/vpe.h`
- Public interface and state definitions for the MIPS VPE loader/runtime, including virtual processing elements, thread contexts, notifications, and program memory sizing.
- Important symbols: `struct vpe`, `struct tc`, `struct vpe_notifications`, `struct vpe_control`, `P_SIZE`, `MAX_VPES`, state enums, and APIs such as `alloc_vpe`, `vpe_run`, `vpe_notify`, `vpe_alloc/start/stop/free`.
- Risks/study notes: this is concurrency-heavy control-plane state guarded by spinlocks and lists; loader memory sizing differs by config and may affect ELF loading behavior.

## `sources/bpf-next/arch/mips/include/asm/watch.h`
- Watchpoint register management API and lazy-restore hook used on context switch.
- Important symbols: install/read/clear/probe functions and `__restore_watch(task)` gated by `CONFIG_HARDWARE_WATCHPOINTS` plus `TIF_LOAD_WATCH`.
- Study note: the lazy restore ties debug state directly into thread flags and `switch_to()`.

## `sources/bpf-next/arch/mips/include/asm/wbflush.h`
- Write-buffer flush abstraction.
- If `CONFIG_CPU_HAS_WB`, `wbflush()` becomes `__sync(); __wbflush();`; otherwise it falls back to `fast_iob()`. Setup is via `wbflush_setup()`.
- Study note: ordering semantics are explicit; this is one of the few places combining compiler/CPU barrier and platform-specific flush callback.

## `sources/bpf-next/arch/mips/include/asm/xtalk/xtalk.h`
- Platform-independent SGI Xtalk/Crosstalk type and address-packing definitions for widget-based interconnects.
- Important symbols: widget number/part/revision/manufacturer typedefs, `XIO_*` masks/macros, and packed-port address helpers.
- Study note: this is a userspace-visible or driver-visible hardware abstraction layer, so packed address encoding is effectively ABI.

## `sources/bpf-next/arch/mips/include/asm/xtalk/xwidget.h`
- Xtalk widget register map, identification constants, known-widget table, and typed register/ID layouts.
- Important symbols: widget config register offsets, bit masks, manufacturer/part IDs, `struct widget_ident`, `widget_idents[]`, `widget_cfg_t`, `w_err_cmd_word_u`, and `XWIDGET_HARDWARE_ID_MATCH`.
- Risks/study notes: register access is specified as 32-bit only; the built-in identification table is `__initconst`, so it is intended for discovery/bring-up rather than long-lived runtime mutation.

## `sources/bpf-next/arch/mips/include/asm/yamon-dt.h`
- Interfaces for converting YAMON firmware-provided command line, memory map, and serial config into FDT nodes/properties.
- Important symbols: `struct yamon_mem_region` and append helpers for `/chosen` and `/memory`.
- Study note: this is boot-time firmware translation glue; zero-size-terminated memory-region arrays are part of the visible contract.

## `sources/bpf-next/arch/mips/include/uapi/asm/Kbuild`
- UAPI build recipe declaring generated syscall-number headers for N32/N64/O32 and re-exporting generic `kvm_para.h`.
- Integration role: controls installed userspace headers during kernel header generation.
- Study note: this is build configuration, not runtime code, but it defines which ABI header artifacts userspace sees.

## `sources/bpf-next/arch/mips/include/uapi/asm/auxvec.h`
- UAPI auxiliary-vector additions for MIPS.
- Defines `AT_SYSINFO_EHDR` and `AT_VECTOR_SIZE_ARCH`.
- Study note: `AT_SYSINFO_EHDR` is userspace ABI for locating the VDSO image.

## `sources/bpf-next/arch/mips/include/uapi/asm/bitfield.h`
- Endianness-dependent helper macro for laying out C bitfields in MIPS UAPI structs.
- `__BITFIELD_FIELD(field, more)` reverses member order based on `__MIPSEB__` vs `__MIPSEL__`.
- Risk/study note: many instruction/register layout structs depend on this; wrong endianness selection would corrupt binary decoding.

## `sources/bpf-next/arch/mips/include/uapi/asm/bitsperlong.h`
- UAPI definition of `__BITS_PER_LONG` from `_MIPS_SZLONG`, then defers to asm-generic helpers.
- Integration role: propagates ABI word size into userspace-visible type/layout logic.
- Study note: tightly coupled to the selected MIPS ABI.

## `sources/bpf-next/arch/mips/include/uapi/asm/break.h`
- UAPI enumeration of MIPS `break` codes used by debuggers, probes, BUG traps, and emulators.
- Important symbols: `BRK_USERBP`, `BRK_BUG`, `BRK_UPROBE`, `BRK_KPROBE_*`, `BRK_MEMU`, `BRK_MULOVF`.
- Study note: these values are instruction-encoding ABI; probe/trap machinery elsewhere keys off them.

## `sources/bpf-next/arch/mips/include/uapi/asm/byteorder.h`
- Userspace-visible endian selection for MIPS, including Linux big- or little-endian byteorder headers.
- Build fails if neither `__MIPSEB__` nor `__MIPSEL__` is set.
- Study note: foundational include for all endian-sensitive UAPI structs.

## `sources/bpf-next/arch/mips/include/uapi/asm/cachectl.h`
- UAPI constants for `cacheflush`/`cachectl` operations.
- Important symbols: `ICACHE`, `DCACHE`, `BCACHE`, `CACHEABLE`, `UNCACHEABLE`; comment notes `cachectl(2)` itself is not supported and returns `ENOSYS`.
- Study note: still ABI-relevant despite partial implementation.

## `sources/bpf-next/arch/mips/include/uapi/asm/errno.h`
- MIPS-specific errno number assignments layered on top of generic base errors.
- Important features: non-generic numbering, aliases such as `EWOULDBLOCK`, filesystem aliases like `EFSCORRUPTED`, and high-valued `EDQUOT`.
- Risk/study note: pure userspace ABI; renumbering is impossible without breaking compatibility.

## `sources/bpf-next/arch/mips/include/uapi/asm/fcntl.h`
- MIPS UAPI open/fcntl flag and command definitions, including MIPS-specific `O_SYNC` history.
- Important symbols: file flags (`O_APPEND`, `O_DSYNC`, `__O_SYNC`, `O_SYNC`, `O_DIRECT`), lock commands, 64-bit lock variants on 32-bit, and ABI-specific flock padding macros.
- Study note: the `O_SYNC` compatibility comment is important for historical userspace behavior.

## `sources/bpf-next/arch/mips/include/uapi/asm/hwcap.h`
- UAPI hardware capability bit definitions exposed to userspace.
- Includes ISA and extension bits for R6, MSA, CRC32, DSP generations, SmartMIPS, Loongson extensions, and CPUCFG.
- Study note: used by loaders/libc/runtime dispatch.

## `sources/bpf-next/arch/mips/include/uapi/asm/inst.h`
- Large UAPI instruction-decoding header defining opcode enums, minor-function enums, instruction-format structs, and unions for MIPS, microMIPS, MIPS16e, MSA, Loongson, and MXU encodings.
- Important symbols: `enum major_op` and many subordinate enums, format structs using `__BITFIELD_FIELD`, `union mips_instruction`, and `union mips16e_instruction`.
- Risks/study notes: this is binary-tooling critical for debuggers, emulators, kprobes/uprobes, and instruction decoders; every field width/order is ABI-sensitive and endianness-dependent.

## `sources/bpf-next/arch/mips/include/uapi/asm/ioctl.h`
- MIPS UAPI `_IOC_*` bit-width and direction-bit definitions, then includes asm-generic ioctl helpers.
- Notable detail: `_IOC_NONE` is `1U`, not zero, for OSF/1 compatibility and old-ioctl detection.
- Study note: ioctl number packing is a stable userspace ABI.

## `sources/bpf-next/arch/mips/include/uapi/asm/ioctls.h`
- MIPS-specific ioctl number assignments for tty, serial, pty, and file-descriptor operations.
- Covers classic termio/termios commands, packet mode flags, RS485/ISO7816 serial ioctls, and serial-driver configuration controls.
- Study note: pure UAPI namespace; comments document clashes/compat quirks.

## `sources/bpf-next/arch/mips/include/uapi/asm/kvm.h`
- MIPS KVM userspace ABI: general register layout, one-reg encoding scheme, timer control registers, FPU/MSA register IDs, and small auxiliary structs.
- Important symbols: `struct kvm_regs`, `KVM_REG_MIPS_*` namespaces, CP0/MAAR IDs, `COUNT_CTL/RESUME/HZ` semantics, FPR/FCR/MSA register IDs, and `struct kvm_mips_interrupt`.
- Risks/study notes: this is virtualization ABI and tooling-critical; the one-reg bit layout is explicitly documented and must remain stable for VMMs.

## `sources/bpf-next/arch/mips/include/uapi/asm/mman.h`
- MIPS UAPI memory-management flags for `mmap`, `mprotect`, `msync`, `mlock*`, and `madvise`.
- Important details: MIPS-specific flag numeric assignments (`MAP_FIXED`, `MAP_AUTOGROW`, etc.), modern Linux flags (`MAP_FIXED_NOREPLACE`, `MADV_POPULATE_*`, `MADV_COLLAPSE`), and protection-key masks.
- Study note: these numeric values define the userspace syscall ABI.

## `sources/bpf-next/arch/mips/include/uapi/asm/msgbuf.h`
- MIPS UAPI layout for `msqid64_ds`, with separate 64-bit and 32-bit endian-specific packing.
- Key detail: 32-bit big- and little-endian variants split time fields into low/high words differently.
- Risks/study notes: structure layout is ABI-critical for SysV IPC; endian packing is the main study target.

## `sources/bpf-next/arch/mips/include/uapi/asm/param.h`
- UAPI arch parameter header setting `EXEC_PAGESIZE` to `65536` and then including asm-generic parameters.
- Study note: `EXEC_PAGESIZE` can matter for loaders and legacy userland assumptions.

## `sources/bpf-next/arch/mips/include/uapi/asm/perf_regs.h`
- UAPI enumeration of MIPS register indices for perf sample register capture.
- Covers `PC` and GPRs `R1..R31`, with `PERF_REG_MIPS_MAX`.
- Study note: tooling ABI for perf record/report and unwinding consumers.

## `sources/bpf-next/arch/mips/include/uapi/asm/poll.h`
- Small poll UAPI tweak defining `POLLWRNORM` and `POLLWRBAND` before deferring to asm-generic poll definitions.
- Study note: preserves expected userspace constants.

## `sources/bpf-next/arch/mips/include/uapi/asm/posix_types.h`
- UAPI arch POSIX type header adding `__kernel_daddr_t` then including asm-generic POSIX types.
- Depends on `sgidefs.h` for ABI context.
- Study note: lightweight type bridge.

## `sources/bpf-next/arch/mips/include/uapi/asm/ptrace.h`
- Userspace ptrace ABI for MIPS register sets, request numbers, and hardware watchpoint register formats.
- Important symbols: `struct pt_regs`/`user_pt_regs`, `FPR_BASE` etc., `PTRACE_GET/SETREGS`, compat 32-on-64 peek/poke requests, `struct pt_watch_regs`, and watch-style enums.
- Risks/study notes: register struct and watch-register layouts are debugger ABI; comments note sign extension and shared 32/64-bit format expectations.

## `sources/bpf-next/arch/mips/include/uapi/asm/reg.h`
- Register-offset definitions for debuggers/core readers across MIPS32 and MIPS64 exception-frame layouts, with ABI aliases `EF_*`.
- Important symbols: `MIPS32_EF_*`, `MIPS64_EF_*`, `EF_SIZE`, and `_MIPS_SIM`-selected aliases.
- Study note: binary-tooling critical; offsets must match actual saved-frame layout used by the kernel.

## `sources/bpf-next/arch/mips/include/uapi/asm/resource.h`
- MIPS-specific resource-limit numbering and `RLIM_INFINITY` compatibility override on 32-bit.
- Important symbols: reordered `RLIMIT_NOFILE/AS/RSS/NPROC/MEMLOCK`.
- Study note: this is syscall ABI; numbering differs from some other architectures.

## `sources/bpf-next/arch/mips/include/uapi/asm/sembuf.h`
- UAPI layout for `semid64_ds` with different 64-bit vs 32-bit packing.
- Key detail: 32-bit layout uses trailing high-word fields for times instead of spare 64-bit padding.
- Study note: another SysV IPC ABI structure where packing details matter more than logic.

## `sources/bpf-next/arch/mips/include/uapi/asm/setup.h`
- UAPI boot/setup constant header.
- Defines `COMMAND_LINE_SIZE` as `4096`.
- Study note: simple ABI/config constant exposed to boot-related user tooling.

## `sources/bpf-next/arch/mips/include/uapi/asm/sgidefs.h`
- Core UAPI definitions for MIPS ISA levels and calling-convention/ABI IDs.
- Important symbols: `_MIPS_ISA_*` and `_MIPS_SIM_*`; comment warns ISA values are not ordered subsets and should only be compared with `==`.
- Study note: foundational ABI header used by many other UAPI files.

## `sources/bpf-next/arch/mips/include/uapi/asm/shmbuf.h`
- UAPI SysV shared-memory structure layouts for MIPS, including `shmid64_ds` and `shminfo64`.
- Important detail: 32-bit layout repurposes padding/high bits for time fields because older MIPS lacked clean 64-bit time padding.
- Risks/study notes: libc translation for time64 compatibility is explicitly called out in comments.

## `sources/bpf-next/arch/mips/include/uapi/asm/sigcontext.h`
- UAPI signal-context structures for O32 and N32/N64 ABIs, plus flags describing saved FP/extended context state.
- Important symbols: `USED_FP`, `USED_FR1`, `USED_HYBRID_FPRS`, `USED_EXTCONTEXT`, and ABI-specific `struct sigcontext` layouts including GPRs, FPRs, DSP/HI/LO state, and PC/FCSR fields.
- Risks/study notes: signal frame layout is strict userspace ABI; comments explicitly tie these structs to `asm-offsets.c` fragments, so any divergence would break signal delivery/return and debuggers.
