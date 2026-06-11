## `sources/bpf-next/arch/microblaze/include/asm/unistd.h`
Kernel-side syscall feature selector: it includes the generated UAPI numbers and sets `__ARCH_WANT_*` knobs that tell generic syscall code which legacy/stat/time/socketcall variants MicroBlaze still exposes. Integration is with the syscall table/build-generated headers; the main risk is ABI drift if these wants stop matching `syscall.tbl` and compat behavior.

## `sources/bpf-next/arch/microblaze/include/asm/unwind.h`
Public unwind interface: declares `struct trap_handler_info`, trap-range symbols from `entry.S`, and `microblaze_unwind()`. It is the contract between `unwind.c`, stacktrace/trap code, and assembly trap metadata; study note: `microblaze_trap_handlers` is treated like the start of a table, not a single standalone record.

## `sources/bpf-next/arch/microblaze/include/asm/vmalloc.h`
Empty arch placeholder for vmalloc hooks. Its role is mainly include-path completeness; no visible MicroBlaze-specific policy or risk here.

## `sources/bpf-next/arch/microblaze/include/asm/xilinx_mb_manager.h`
Header for the Xilinx MB manager/TMR error-injection path: `xmb_manager_register()` seeds assembly globals used by the break/reset handlers, `xmb_inject_err()` triggers injection, and `XMB_INJECT_ERR_OFFSET` fixes the injected PC offset at `0x200`. It depends on OF-address types and integrates tightly with `entry.S`; risk is strong coupling to physical addresses, vector layout, and callback ABI.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/Kbuild`
UAPI header build rules: marks `unistd_32.h` as generated and `ucontext.h` as generic. This is part of exported userspace ABI packaging; generated-header availability is the main build dependency.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/auxvec.h`
Empty UAPI auxvec header. It indicates no MicroBlaze-specific aux vector additions are exposed here.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/byteorder.h`
Userspace-visible endian selector: chooses `little_endian.h` vs `big_endian.h` via `__MICROBLAZEEL__`. This is ABI-critical for struct layout and libgcc helpers; a wrong compile-time endian macro would corrupt data interpretation everywhere.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/elf.h`
MicroBlaze ELF ABI definition: machine IDs (`EM_MICROBLAZE`, old `0xbaab`), `elf_check_arch()`, core-dump register types from `struct pt_regs`, endianness/class, `ELF_ET_DYN_BASE`, and zeroing `ELF_PLAT_INIT`. It depends on `asm/ptrace.h` and byte order, and drives exec/core-dump/toolchain compatibility; risks are the legacy machine-ID fallback, `HWCAP=0`/`ELF_PLATFORM=NULL` minimalism, and several “TBD” comments around FP/platform details.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/posix_types.h`
MicroBlaze UAPI type override for `__kernel_mode_t`, then defers to `asm-generic/posix_types.h`. Small but ABI-relevant because userspace-visible type widths must stay fixed.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/ptrace.h`
Defines the userspace-visible `struct pt_regs` layout and `PT_*` byte offsets used by ptrace/GDB stubs. This is one of the most ABI-sensitive headers because assembly entry code, `asm-offsets.c`, KGDB, and ptrace all depend on exact ordering; any field movement must regenerate offsets and keep tool expectations aligned.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/setup.h`
Exports `COMMAND_LINE_SIZE` as `256`. Its integration role is boot argument copying in early assembly/C init; risk is just fixed-size truncation semantics.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/sigcontext.h`
Signal ABI wrapper: `struct sigcontext` contains `struct pt_regs` plus `oldmask`. It depends on the ptrace layout and is consumed by signal frame build/restore; any register-layout change directly changes signal ABI.

## `sources/bpf-next/arch/microblaze/include/uapi/asm/unistd.h`
UAPI syscall-number wrapper that includes generated `asm/unistd_32.h`. It is the userspace-facing top of the syscall ABI and depends on `kernel/syscalls/Makefile` generation.

## `sources/bpf-next/arch/microblaze/kernel/Makefile`
Core kernel build list for the architecture, plus tracing exclusions and optional objects for modules, stacktrace, ftrace, and KGDB. It defines the integration map of nearly every source in this subset; study note: `vmlinux.lds` is always built, and `entry.o` is explicitly appended after other core objects.

## `sources/bpf-next/arch/microblaze/kernel/asm-offsets.c`
Generates numeric offsets for `pt_regs`, `task_struct`, `thread_info`, `cpu_context`, and `cpuinfo` into assembly-readable headers via `DEFINE()`. This is the hard ABI bridge between C structs and `entry.S`/`hw_exception_handler.S`; risk is total breakage if structs change without rebuilding generated offsets.

## `sources/bpf-next/arch/microblaze/kernel/cpu/Makefile`
Build rules for CPU-support objects and `ccflags-y` injecting `CPU_MAJOR/MINOR/REV` from Kbuild variables. It ties configuration-time CPU versioning into C compilation; config mismatch is the main risk.

## `sources/bpf-next/arch/microblaze/kernel/cpu/cache.c`
Implements MicroBlaze cache control via inline assembly and a runtime-selected `struct scache *mbc` dispatch table. Key pieces are the `CACHE_*` loop macros, MSR vs non-MSR enable/disable helpers, WB/WT model tables, and `microblaze_cache_init()` choosing behavior from `cpuinfo`/PVR flags; this integrates with DMA sync, signal trampolines, module finalization, and general cacheflush APIs. Risks are high: hardware-version quirks (`7.20.*` WB warning), subtle alignment/count math, and heavy dependence on exact cache/MSR semantics.

## `sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo-pvr-full.c`
Populates `struct cpuinfo` from hardware PVR registers using `get_pvr()` and `PVR_*` extraction macros, while warning if PVR and DTS disagree. It integrates after static/DTS initialization to refine hardware truth; the fallback path for broken PVRs is explicit, and the main risk is overwriting DTS-derived expectations with register data that may be incomplete or buggy.

## `sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo-static.c`
Builds `cpuinfo` from device-tree properties plus `CONFIG_XILINX_MICROBLAZE0_*` constants, then resolves version/family strings through lookup tables. This is the non-PVR or baseline path and depends on a helper like `fcpu()` plus Kconfig-generated strings; risks are DTS/Kconfig mismatches, heuristic cache-line defaults when properties are missing, and legacy special-case fixups such as the mb3/spartan2 multiplier rule.

## `sources/bpf-next/arch/microblaze/kernel/cpu/cpuinfo.c`
Holds the authoritative CPU-version and FPGA-family lookup tables, global `cpuinfo`, and setup functions for CPU features and clock rate. `setup_cpuinfo()` chooses static vs PVR-backed population, while `setup_cpuinfo_clk()` pulls clock from CCF or DTS; notable study risk: comments in `cpu_has_pvr()`/switch handling disagree on “simple/full” return meanings, and the saved `cpu` node is `of_node_put()`’d before later clock use, which is a lifetime smell.

## `sources/bpf-next/arch/microblaze/kernel/cpu/mb.c`
Provides `/proc/cpuinfo` formatting through `seq_operations`, denormalizing version/family codes back to strings and printing cache/MMU/debug/PVR capability state. It depends on global `cpuinfo` and the lookup tables; integration is purely reporting, with minor risk of odd formatting/interpretation rather than control-flow breakage.

## `sources/bpf-next/arch/microblaze/kernel/cpu/pvr.c`
Low-level PVR access: `get_single_pvr` uses hardcoded `mfs rpvrN` assembly, `cpu_has_pvr()` inspects MSR/PVR bits, and `get_pvr()` reads all 12 slots. This is the hardware-introspection root for `cpuinfo-pvr-full.c` and KGDB; main risks are assembler-encoding assumptions and the confusing documented return-value semantics around simple/full PVR support.

## `sources/bpf-next/arch/microblaze/kernel/dma.c`
Defines direct-mapped DMA cache maintenance via `arch_sync_dma_for_device()` and `arch_sync_dma_for_cpu()`, both delegating to cache flush/invalidate by direction. It depends on `asm/cacheflush.h` and assumes physical addresses map correctly to those cache ops; that direct-mapped assumption is the key integration constraint.

## `sources/bpf-next/arch/microblaze/kernel/entry.S`
Central low-level control path for syscalls, traps, interrupts, context switching, KGDB, MB manager, cache helpers, and vector-table installation. Important symbols/macros include `SAVE_REGS`, `SAVE_STATE`, `ret_from_trap`, `ret_from_exc`, `_interrupt`, `_switch_to`, `sys_call_table`, and the `microblaze_trap_handlers` metadata consumed by the unwinder; it depends on generated offsets, per-CPU slots, MMU/MSR semantics, and signal/ptrace helpers. This file is the highest-risk integration point in the subset because every C/asm ABI, return-state bit, and vector offset must agree exactly.

## `sources/bpf-next/arch/microblaze/kernel/exceptions.c`
C-side exception policy: `die()`, `_exception()`, `sw_exception()`, and `full_exception()` translate hardware exception types into fatal kernel paths or user signals. It depends on `struct pt_regs`, signal helpers, and cache flush APIs; study notes are the explicit FPU `fsr` remapping, user/kernel split, and the software-breakpoint path flushing both D/I cache around the trap site.

## `sources/bpf-next/arch/microblaze/kernel/ftrace.c`
Implements MicroBlaze-specific ftrace text patching and function-graph return hooking. Core pieces are `prepare_ftrace_return()`, `ftrace_modify_code()`, `ftrace_make_nop()`, `ftrace_make_call()`, and dynamic updates to `ftrace_call`/`ftrace_call_graph`; it integrates directly with `mcount.S` and cacheflush. Risk centers on runtime text modification, exception-table fault recovery around patch stores, and global saved-instruction state that assumes uniform instrumentation shape.

## `sources/bpf-next/arch/microblaze/kernel/head.S`
Boot entry and earliest MMU setup: disables state inherited from the bootloader, validates/copies FDT and command line, invalidates TLBs, builds early kernel mappings, switches into virtual mode, and eventually calls `machine_early_init`, `mmu_init`, then `start_kernel`. It depends on linker symbols, MMU macros, FDT layout, and reset/vector conventions; the risk is very high because physical/virtual address math, TLB sizing, and early-endian/FDT handling are all hand-coded.

## `sources/bpf-next/arch/microblaze/kernel/hw_exception_handler.S`
Real-mode hardware exception dispatcher plus fast handlers for unaligned access and MMU storage/TLB faults. Important symbols are `_MB_HW_ExceptionVectorTable`, `_hw_exception_handler`, `handle_*_exception`, `finish_tlb_load`, `tlb_skip`, and the `lw_table`/`sw_table` register-specific fixup trampolines; it depends on page-table bit definitions, `CURRENT_TASK`, and `asm-offsets`. Risks are dense: manual page-table walking, mixed MMU/noMMU assumptions, fixup tables, and register-precise unaligned emulation.

## `sources/bpf-next/arch/microblaze/kernel/irq.c`
Minimal interrupt wrapper: `do_IRQ()` brackets `handle_arch_irq()` with tracing, `irq_enter()/irq_exit()`, and `set_irq_regs()`, while `init_IRQ()` bootstraps the irqchip tree. Integration is with `_interrupt` in `entry.S` and generic IRQ core; risk is low and mostly in external irqchip configuration.

## `sources/bpf-next/arch/microblaze/kernel/kgdb.c`
MicroBlaze KGDB register marshalling and exception entry logic. It maps `pt_regs` to GDB register slots, handles `microblaze_kgdb_break()`, supports continue-with-address, seeds PVR state, and defines `arch_kgdb_ops.gdb_bpt_instr`; integration is with `_debug_exception` in assembly and PVR helpers. The main ABI risk is the hardcoded register numbering/layout and the fact that some special registers are exposed read-only or only partially.

## `sources/bpf-next/arch/microblaze/kernel/mcount.S`
Assembly-side ftrace engine: `_mcount`, `ftrace_caller`, `ftrace_call`, optional graph-tracing branch sites, and `return_to_handler`. It depends on exact instruction patch points used by `ftrace.c`; the hard-coded save frame and specific nop/jump placeholders make this very sensitive to any calling-sequence change.

## `sources/bpf-next/arch/microblaze/kernel/microblaze_ksyms.c`
Exports architecture helpers to modules: `_mcount`, copy/user helpers, optional optimized memcpy/memmove, `mbc`, compiler runtime routines, and MB manager entry points. Integration is module symbol ABI; risk is conditional export surface changing with config.

## `sources/bpf-next/arch/microblaze/kernel/misc.S`
Small MMU utility assembly: `_tlbia` flushes all non-reserved TLB entries using `tlb_skip`, `_tlbie` flushes one translation via `rtlbsx/rtlbx`. It integrates with MMU management elsewhere; correctness depends on `tlb_skip` matching reserved boot mappings.

## `sources/bpf-next/arch/microblaze/kernel/module.c`
MicroBlaze module relocation handler. `apply_relocate_add()` patches `R_MICROBLAZE_32`, `R_MICROBLAZE_64`, and `R_MICROBLAZE_64_PCREL` relocation forms, and `module_finalize()` flushes D-cache after load; it depends on ELF relocation encoding and cacheflush. Risk is limited relocation coverage: unknown or lightly handled types fail load or silently no-op.

## `sources/bpf-next/arch/microblaze/kernel/process.c`
Task/process primitives: `show_regs()`, `copy_thread()`, `start_thread()`, idle hooks, and minimal thread/FPU helpers. It depends on `task_pt_regs()`, `cpu_context`, and assembly return labels like `ret_from_fork`; the most important logic is MSR shaping for child tasks and kernel threads, which is subtle and tightly coupled to `entry.S` restore behavior.

## `sources/bpf-next/arch/microblaze/kernel/prom.c`
Early device-tree bootstrap wrapper: scans the FDT, copies `cmd_line` into `boot_command_line` if needed, and allows memblock resizing. It integrates directly with `machine_early_init()` and standard OF early boot; low risk beyond correct FDT placement.

## `sources/bpf-next/arch/microblaze/kernel/ptrace.c`
Implements MicroBlaze ptrace register access and syscall-tracing hooks. `arch_ptrace()` exposes `PT_*` offsets plus special `PT_TEXT_*`/`PT_DATA_ADDR` pseudo-registers, while `do_syscall_trace_enter/leave()` integrate ptrace, audit, and strict seccomp with syscall entry/exit. Risks: direct writes into saved register images, commented-out cache maintenance for POKEUSR, and reliance on the `pt_regs` layout being complete enough for debugger expectations.

## `sources/bpf-next/arch/microblaze/kernel/reset.c`
Fallback machine power/reset operations. `machine_shutdown()`, `machine_halt()`, and `machine_power_off()` just spin after logging; `machine_restart()` delegates to `do_kernel_restart()` then halts if it fails. Integration is generic reboot hooks; there is no platform-specific power control here.

## `sources/bpf-next/arch/microblaze/kernel/setup.c`
Top-level arch init glue plus very early machine setup. Important items are the per-CPU saved-state variables, `.data` `cmd_line`, `setup_arch()`, `machine_early_init()`, `time_init()`, and optional debugfs exposure of `tlb_skip`; it depends on memory setup, OF, CPU/cache init, PCI init, timer registration, and linker symbols. Risks are concentrated in `machine_early_init()`: BSS clearing, ROMFS relocation for uClinux, IVT copying into low memory, and boot-time MSR/vector assumptions.

## `sources/bpf-next/arch/microblaze/kernel/signal.c`
Signal delivery and return path for MicroBlaze. It defines `rt_sigframe`, copies `sigcontext` to/from userspace, emits a two-instruction `rt_sigreturn` trampoline onto the user stack, flushes caches for that code, and handles syscall restart semantics in `do_notify_resume()`. Integration is with trap return in `entry.S`; risk is high because user-stack code injection, page-table lookup for cache maintenance, and register/PC/r15 conventions must all align.

## `sources/bpf-next/arch/microblaze/kernel/stacktrace.c`
Thin generic stacktrace wrappers over `microblaze_unwind()`. It integrates with the Linux stacktrace API and exports task/current trace capture; the only notable study note is the deliberate `trace->skip += 2` helper-frame adjustment.

## `sources/bpf-next/arch/microblaze/kernel/sys_microblaze.c`
Architecture syscall shims for `mmap` and `mmap2`. They validate page-offset granularity then forward to `ksys_mmap_pgoff()`, so the file’s role is mostly ABI adaptation between 32-bit userspace calling conventions and generic MM code.

## `sources/bpf-next/arch/microblaze/kernel/syscall_table.S`
Assembly definition of `sys_call_table` by including generated `asm/syscall_table.h`. This is the dispatch table consumed by `_user_exception` in `entry.S`; generation correctness is the main dependency.

## `sources/bpf-next/arch/microblaze/kernel/syscalls/Makefile`
Build machinery that turns `syscall.tbl` into exported `unistd_32.h` and kernel-internal `syscall_table.h` using shared scripts. It is the source-generation step behind the syscall ABI; ordering/build completeness matters more than runtime behavior.

## `sources/bpf-next/arch/microblaze/kernel/syscalls/syscall.tbl`
Authoritative MicroBlaze syscall-number map. It fixes numbering, ABI name, and implementation symbol for legacy 32-bit calls, time32/time64 transitions, socket syscalls, new syscalls up through `rseq_slice_yield`, and many `sys_ni_syscall` holes; this table is the ABI source of truth, so renumbering is effectively forbidden.

## `sources/bpf-next/arch/microblaze/kernel/timer.c`
Xilinx timer driver used as clockevent, clocksource, sched_clock, and timecounter. It probes endian mode, requires a two-timer hardware block, sets up periodic/oneshot timer0 for events and free-running timer1 for timekeeping, and integrates through `TIMER_OF_DECLARE`; risks are hardware assumptions (`xlnx,one-timer-only` must be false), endian autodetect heuristics, and fallback to CPU clock when timer clocks are absent.

## `sources/bpf-next/arch/microblaze/kernel/traps.c`
Trap bootstrap and human-readable stack dumping. `trap_init()` enables hardware exceptions, `show_stack()` hex-dumps remaining thread stack and invokes `microblaze_unwind()`, and the `kstack=` boot parameter limits dump depth; integration is with unwind and lock-debug reporting. Risk is mainly diagnostic fidelity when frame recovery heuristics fail.

## `sources/bpf-next/arch/microblaze/kernel/unwind.c`
Instruction-scanning stack unwinder for MicroBlaze, built around finding `addik r1, r1, -FRAME_SIZE` prologues and stepping caller frames without frame pointers. Key symbols are `find_frame_creation()`, `lookup_prev_stack_frame()`, `microblaze_unwind_inner()`, and `microblaze_unwind()`; it depends on trap metadata from `entry.S`, `_switch_to`, and task/cpu-context layouts. Biggest study note: `unwind_trap()` is a stub, so unwinding through trap frames is intentionally incomplete.

## `sources/bpf-next/arch/microblaze/kernel/vmlinux.lds.S`
Architecture linker script controlling kernel virtual/physical layout, DT blob reservation, small-data anchors, percpu placement, init/IVT sections, BSS, and exported symbols like `microblaze_start`, `_fdt_start`, `_KERNEL_SDA_BASE_`, and `__ivt_start`. This is binary-format critical and tightly coupled to early assembly, MMU setup, and ABI assumptions around `.sdata/.sbss`.

## `sources/bpf-next/arch/microblaze/lib/Makefile`
Selects the arch lib implementation set: `memset`, optimized copy routines, old uaccess, and libgcc-style arithmetic helpers. Integration is straightforward build composition; config flips between C and assembly memcpy/memmove backends.

## `sources/bpf-next/arch/microblaze/lib/ashldi3.c`
Compiler-runtime helper for 64-bit left shift using `DWunion`. It depends on the endian-sensitive layout in `libgcc.h` and is exported for general kernel/module use.

## `sources/bpf-next/arch/microblaze/lib/ashrdi3.c`
Compiler-runtime helper for signed 64-bit arithmetic right shift. Same integration as other libgcc helpers; study note is the explicit sign-fill path when shifting by 32+ bits.

## `sources/bpf-next/arch/microblaze/lib/cmpdi2.c`
Compiler-runtime signed 64-bit compare returning libgcc’s `0/1/2` convention. It is small but ABI-relevant because generated code may depend on exactly those return encodings.

## `sources/bpf-next/arch/microblaze/lib/divsi3.S`
Assembly implementation of signed 32-bit division with register save/restore and a bit-serial algorithm. It is exported as compiler support; the notable semantic risk is that divide-by-zero returns `0` instead of trapping.

## `sources/bpf-next/arch/microblaze/lib/fastcopy.S`
Large hand-optimized assembly `memcpy`/`memmove` replacement with ascending/descending, aligned/unaligned, and block/word/tail paths. It integrates when `CONFIG_OPT_LIB_ASM=y`; the main risk is complexity, especially around unaligned endian-sensitive merge logic and overlap-safe reverse copies.

## `sources/bpf-next/arch/microblaze/lib/libgcc.h`
Shared header for the arch libgcc helpers. It defines `word_type`, endian-dependent `DWstruct`, `DWunion`, and helper prototypes; every 64-bit arithmetic helper depends on this layout being consistent with the selected byte order.

## `sources/bpf-next/arch/microblaze/lib/lshrdi3.c`
Compiler-runtime helper for unsigned 64-bit logical right shift. Same integration/risk profile as the other shift helpers.

## `sources/bpf-next/arch/microblaze/lib/memcpy.c`
C optimized `memcpy()` for aligned and misaligned copies, with endian-specific word-reassembly when source and destination offsets differ. It is only used under `CONFIG_OPT_LIB_FUNCTION`; key risk is performance/correctness sensitivity on cores without barrel shifters, which the comments explicitly call out.

## `sources/bpf-next/arch/microblaze/lib/memmove.c`
C optimized `memmove()` with ascending fast-path via `memcpy()` and descending overlap-safe copy otherwise. It mirrors the unaligned word-merging logic of `memcpy.c`; the embedded `FIXME` notes signal lower confidence in the backward-copy path.

## `sources/bpf-next/arch/microblaze/lib/memset.c`
C optimized `memset()` that aligns to word boundaries and then fills repeated 32-bit patterns. It is simple, widely reused, and low risk compared with the copy routines.

## `sources/bpf-next/arch/microblaze/lib/modsi3.S`
Assembly implementation of signed 32-bit modulo using the same style of bit-serial division support as `divsi3.S`. It is compiler-runtime glue; again, divide-by-zero returns `0`, which is a noteworthy semantic choice.

## `sources/bpf-next/arch/microblaze/lib/muldi3.c`
Compiler-runtime 64-bit multiply built from half-word partial products via `DWunion`. It depends on `libgcc.h` layout and exists for configurations without native 64-bit multiply support; correctness hinges on the multiword arithmetic macros rather than hardware features.
