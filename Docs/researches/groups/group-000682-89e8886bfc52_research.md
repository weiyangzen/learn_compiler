## `sources/bpf-next/arch/arc/include/uapi/asm/signal.h`
ARC UAPI signal header adds one architecture-specific user ABI flag, `SA_RESTORER`, then defers the rest to `<asm-generic/signal.h>`. The comment explains its purpose: let libc supply a user-mode sigreturn stub so the kernel avoids synthesizing executable trampolines on the user stack. Integration-wise this is consumed by ARC signal delivery code and libc ABI. Risk: `SA_RESTORER` value is ABI-visible and must stay stable across toolchains/libcs and kernel signal handling.

## `sources/bpf-next/arch/arc/include/uapi/asm/swab.h`
This UAPI header provides ARC’s 32-bit byte-swap primitive via `__arch_swab32(x)`, implemented with the `swape` instruction in inline asm. It includes `<linux/types.h>` and conditionally enables `__SWAB_64_THRU_32__` outside strict ANSI or inside the kernel, signaling generic code to build 64-bit swaps from 32-bit pieces. Integration role is low-level endian conversion for networking and generic helpers. Risk: correctness depends on compiler/asm constraints and on `swape` availability matching the targeted ARC core/toolchain.

## `sources/bpf-next/arch/arc/include/uapi/asm/unistd.h`
This UAPI file is only a thin include wrapper over `asm/unistd_32.h`, so ARC userland syscall numbering is defined elsewhere. Its purpose is ABI exposure rather than logic. Integration role is to feed libc and userspace builds the syscall table layout. Study note: any syscall ABI questions must be traced into the included 32-bit header, not this file.

## `sources/bpf-next/arch/arc/kernel/Makefile`
The kernel Makefile defines the ARC kernel object list and config-gated composition for ISA variants (`entry-compact.o` vs `entry-arcv2.o`, matching interrupt controller objects) plus optional subsystems like SMP, unwind, kprobes, perf, FPU save/restore, and hostlink. `always-$(KBUILD_BUILTIN) := vmlinux.lds` ensures the architecture linker script is always generated for built-in kernels. Integration-wise this is the switchboard that selects the correct low-level runtime per core/feature matrix. Risk: many files are mutually ISA-specific, so config mismatches can silently produce wrong low-level behavior.

## `sources/bpf-next/arch/arc/kernel/arc_hostlink.c`
This is a pseudo-driver exposing a statically allocated, page-aligned `__HOSTLINK__` buffer through a misc device named `"hostlink"`. `arc_hl_ioctl()` returns the buffer address to userspace, and `arc_hl_mmap()` remaps pages noncached with `io_remap_pfn_range()`. Its role is a simulator/host-tool bridge for systems without normal peripherals. Risks: ioctl ignores `cmd`, error handling around `put_user()` is absent, and the mmap path relies on raw page-offset usage without much validation.

## `sources/bpf-next/arch/arc/kernel/arcksyms.c`
This file exports ARC-needed symbols that are not naturally exported from their defining sources, especially libgcc helper routines like `__ashldi3`, `__divdf3`, `__udivdi3`, plus optimized asm libc-style routines such as `memset`, `memcpy`, and `strlen`. Purpose is module linkage support. Dependencies are the toolchain-generated helper symbols and the architecture string/memory routines from `arch/arc/lib`. Risk: symbol set is tightly coupled to compiler codegen expectations; missing or stale exports would break module loading/runtime.

## `sources/bpf-next/arch/arc/kernel/asm-offsets.c`
`asm-offsets.c` emits structure offsets and sizes into generated assembler constants using `DEFINE()`/`OFFSET()` for `task_struct`, `thread_struct`, `thread_info`, `mm_struct`, and `pt_regs`. It is the ABI bridge between C layout and handwritten assembly in context switch, trap entry, and return code. Config gates add ARCv2-only and accelerator/DSP register offsets. Risk: any C struct layout change without regenerating/consuming these constants correctly will corrupt low-level save/restore paths.

## `sources/bpf-next/arch/arc/kernel/ctx_sw_asm.S`
This is the handwritten implementation of `__switch_to`, saving previous task frame/callee state, storing `thread_info.ksp`, switching current task state, loading next task `ksp`, and restoring the next task’s kernel callee/frame state before returning. It depends on macros from `<asm/entry.h>` and offsets from generated `<asm/asm-offsets.h>`. Integration role is the core scheduler context-switch primitive. Risk is extremely high: stack layout, current-task caching, and save/restore order must exactly match `copy_thread()`, unwind assumptions, and entry/exit code.

## `sources/bpf-next/arch/arc/kernel/devtree.c`
This file performs early machine selection from a flattened device tree using `setup_machine_fdt()`, `early_init_dt_scan()`, and `of_flat_dt_match_machine()`. Under `CONFIG_SERIAL_EARLYCON` it also infers a fixed early UART base clock for a small set of compatible roots via `arc_set_early_base_baud()`. Integration-wise it binds boot-time DT contents to ARC `machine_desc` callbacks and early console setup. Risk: clock defaults are board-specific heuristics; unsupported compatibles fall back to 50 MHz.

## `sources/bpf-next/arch/arc/kernel/disasm.c`
This is ARC’s instruction decoder for kernel consumers like unaligned-access emulation, kprobes, and kgdb, compiled only when those features are enabled. Core entrypoints are `disasm_instr()`, `get_reg()`, `set_reg()`, and `disasm_next_pc()`, which decode mixed 16/32-bit ARC instructions, branch targets, delay slots, limm operands, and memory access forms. Dependencies are `<asm/disasm.h>`, `pt_regs`, optional `callee_regs`, and configuration for ARCompact vs ARCv2 register layout. Risks: it dereferences raw instruction addresses aggressively, userspace fetch handling is subtle, and any ISA decode bug directly breaks single-step, branch prediction of next PC, and unaligned fixups.

## `sources/bpf-next/arch/arc/kernel/entry-arcv2.S`
This ARCv2-specific low-level entry file defines the vector table, interrupt entry (`handle_interrupt`), several exception handlers, and the ARCv2 return-from-exception logic. It relies heavily on macros from `<asm/entry.h>` and on shared logic included from `entry.S`; notable special cases include soft IRQ bookkeeping, misaligned access handling, page fault redirection, and delay-slot return workarounds. Integration role is first-stage trap/IRQ control flow for HS/ARCv2 cores. Risks are architectural: STATUS/AUX_IRQ_ACT semantics, delay-slot edge cases, and any mismatch with `pt_regs` layout will cause catastrophic control-flow bugs.

## `sources/bpf-next/arch/arc/kernel/entry-compact.S`
This is the ARCompact counterpart to the ARCv2 entry code, with a different vector layout and two-level interrupt model support. It implements level-1/level-2 IRQ entry, memory service, protection violation vs misalignment dispatch, and the ARCompact-specific return path that handles nested A1/A2 interrupt state and preemption-count adjustments. It includes shared syscall/exception logic from `entry.S`. Risks center on complex L1/L2 interrupt interactions and the need to preserve hardware context rules unique to ARC700-class cores.

## `sources/bpf-next/arch/arc/kernel/entry.S`
This shared assembly file provides syscall wrappers (`sys_clone_wrapper`, `sys_clone3_wrapper`), `ret_from_fork`, non-TLB exception handlers, trap/syscall dispatch, syscall tracing hooks, signal/resume work checks, and the Linux-specific pre-return slow paths. It integrates assembly trap entry with C helpers such as `syscall_trace_enter/exit`, `do_signal`, `do_notify_resume`, `schedule`, and `preempt_schedule_irq`. This is the main boundary where low-level saved state becomes Linux task/signal/scheduler semantics. Risk: it mixes user-return policy, tracing, signal delivery, and restart semantics, so small changes can regress ptrace, restartable syscalls, or preemption.

## `sources/bpf-next/arch/arc/kernel/fpu.c`
This file handles task-switch FPU state, with separate implementations for ARCompact and non-ARCompact/ARCv2. ARCompact uses `dexcl*`/`daddh*` instruction tricks to exchange double-precision FP regs without serializing `SR`; ARCv2-style code saves/restores FPU control and status aux regs and initializes FPU state in `fpu_init_task()`. Integration role is architecture-specific thread FPU context management. Risk: these routines assume exact hardware register semantics and config gating (`CONFIG_ARC_FPU_SAVE_RESTORE`); mistakes corrupt floating-point state across tasks.

## `sources/bpf-next/arch/arc/kernel/head.S`
`head.S` is ARC’s earliest boot assembly: it performs cache setup, vector base installation, status/config tweaks, optional HSDK CCM remapping, DSP init, clears BSS, records U-Boot ABI arguments, initializes `current`, and sets up the first kernel stack before jumping to `start_kernel`. Under SMP it also diverts secondary CPUs into a wait path and later `first_lines_of_secondary`. Dependencies include many arch register and helper macros. Risk: this is pre-C-runtime code, so ordering is critical and any wrong early register state can prevent boot or corrupt subsequent MMU/cache behavior.

## `sources/bpf-next/arch/arc/kernel/intc-arcv2.c`
This file implements the ARCv2 in-core interrupt controller: early hardware setup in `arc_init_IRQ()`, mask/unmask/enable methods, IRQ domain mapping, and DT registration via `IRQCHIP_DECLARE`. It programs interrupt priorities, autosave policy, and distinguishes private per-CPU IRQs from externally routed ones when assigning handlers. Integration role is the root irqchip for ARCv2 cores. Risks: aux-register programming is per-core and hardware-specific; default priority assumptions and early masking of private lines must match platform expectations.

## `sources/bpf-next/arch/arc/kernel/intc-compact.c`
This is the ARCompact/ARC700 in-core interrupt controller implementation. `arc_init_IRQ()` sets level-2 mask policy and disables all incoming lines early; irqchip ops manipulate `AUX_IENABLE`, and the IRQ domain maps timer IRQ as per-CPU while others use level handlers. Under `CONFIG_ARC_COMPACT_IRQ_LEVELS` it also overrides `arch_local_irq_enable()` to preserve interrupt-level semantics inside ISRs. Risk: priority inversion and nested L1/L2 behavior are hardware-specific and easy to mishandle.

## `sources/bpf-next/arch/arc/kernel/irq.c`
`init_IRQ()` performs late interrupt-tree initialization with `irqchip_init()` and then invokes SMP and machine per-CPU init hooks for the boot CPU. `arch_do_IRQ()` is the common C IRQ entry: it wraps `generic_handle_domain_irq()` with `irq_enter()/irq_exit()` and `set_irq_regs()`. Integration role is small but central: low-level asm vectors hand off here. Risk is low in size but high in consequence if irqregs nesting or domain mapping is wrong.

## `sources/bpf-next/arch/arc/kernel/jump_label.c`
This file implements ARC static key patching by generating either a 32-bit NOP (`arc_gen_nop()`) or a branch (`arc_gen_branch()`) and atomically overwriting the instruction in `arch_jump_label_transform()`. It validates cache-line alignment for safe atomic patching and flushes I-cache afterward. Optional self-tests under `CONFIG_ARC_DBG_JUMP_LABEL` verify branch encoding against known cases. Risk: instruction encoding and patch atomicity are architecture-critical; bad offsets or crossing cache lines can crash kernel text execution.

## `sources/bpf-next/arch/arc/kernel/kgdb.c`
ARC kgdb support translates between kernel `pt_regs`/`callee_regs` and GDB register arrays, manages software breakpoints, and emulates single-step by planting temporary traps at next-PC and branch target addresses using `disasm_next_pc()`. Key entrypoints are `pt_regs_to_gdb_regs()`, `gdb_regs_to_pt_regs()`, `kgdb_arch_handle_exception()`, and `kgdb_trap()`. It depends on the disassembler, cache flush support, and current task saved callee regs. Risk: single-step logic is inherently delicate around delay slots and branch targets, and the global `single_step_data` is a notable shared state point.

## `sources/bpf-next/arch/arc/kernel/kprobes.c`
This file implements ARC kprobes and kretprobes using instruction replacement with `UNIMP_S_INSTRUCTION` and temporary `TRAP_S_2_INSTRUCTION` single-step traps. It tracks active probes per CPU, supports reentry bookkeeping, computes next execution points with `disasm_next_pc()`, and installs a kretprobe trampoline. Integration role is dynamic instrumentation atop the trap/exception layer. Risks: self-modifying code, cache flush dependence, branch/delay-slot corner cases, and probe reentrancy all make this path fragile.

## `sources/bpf-next/arch/arc/kernel/mcip.c`
This file contains two related subsystems built around ARC ARConnect/MCIP: SMP platform ops for IPIs/debug/GFRC coordination, and the ARCv2 Interrupt Distribution Unit (IDU) irqchip. SMP code provides `plat_smp_ops` methods like `ipi_send`, `ipi_clear`, and per-CPU setup; IDU code manages common external IRQ routing, affinity, masking, and cascade handling from core IRQs. It depends on MCIP command registers, raw spinlocks, root irqdomains, and SMP config. Risks: shared hardware command interface requires strict serialization, and IRQ affinity/distribution mode logic directly affects delivery correctness.

## `sources/bpf-next/arch/arc/kernel/module.c`
This is ARC’s module-loader backend. It records section-string metadata, applies relocations in `apply_relocate_add()` for `R_ARC_32_ME`, `R_ARC_32`, and `R_ARC_32_PCREL`, and optionally registers `.eh_frame` unwind info during `module_finalize()`. `arc_write_me()` handles middle-endian 32-bit relocation stores. Integration role is essential for loadable module text/data fixups and unwind support. Risks: relocation support is intentionally narrow and assumes module toolchain conventions like `-mlong-calls`; unsupported relocation types fail module load.

## `sources/bpf-next/arch/arc/kernel/perf_event.c`
This is a substantial ARC PMU driver for perf, mapping generic/cache/raw perf events onto ARC PCT hardware conditions discovered at probe time from counter-condition name registers. It implements event init/add/del/start/stop/read, overflow interrupt handling on ARCv2, sysfs event/format exposure, and callchain collection via ARC unwind for kernel stacks. Dependencies span aux registers, perf core, OF platform probing, and stack unwinding. Risks: the hardware event-name mapping is dynamic and fragile, overflow support is ISA-dependent, and counter semantics differ by core generation.

## `sources/bpf-next/arch/arc/kernel/process.c`
This file covers ARC-specific process/thread helpers: TLS syscalls (`arc_settls`, `arc_gettls`), a user cmpxchg syscall fallback for old UP cores, idle entry, `copy_thread()`, `start_thread()`, and ELF ABI validation in `elf_check_arch()`. `copy_thread()` is especially important because it constructs the exact child kernel stack layout consumed by `__switch_to` and `ret_from_fork`. Integration role is task creation and user-thread bootstrap. Risks: stack layout coupling with assembly is strict, and syscall restart/TLS/ELF ABI assumptions are user-visible.

## `sources/bpf-next/arch/arc/kernel/ptrace.c`
ARC ptrace/regset support defines register name-offset tables, `user_regset` get/set handlers for common and ARCv2-specific registers, thread-area access, syscall trace hooks, and helpers to query kernel stack/register metadata. It depends on `task_pt_regs()`, saved callee regs in `thread.callee_reg`, and tracepoint infrastructure. Integration role is debugger/ptracer ABI and syscall tracing. Risk: regset layouts are ABI-facing; this code also casts away constness around register writes and assumes saved callee-register storage exists when inspected.

## `sources/bpf-next/arch/arc/kernel/reset.c`
This provides minimal machine power control hooks: `machine_halt()` executes `flag 1`, while `machine_restart()` and `machine_power_off()` currently just log or fall through to halt. It exports `pm_power_off`. Integration role is kernel reboot/shutdown plumbing for ARC platforms lacking richer reset support. Risk: restart is effectively stubbed, so actual platform reboot behavior must be supplied elsewhere.

## `sources/bpf-next/arch/arc/kernel/setup.c`
`setup.c` is the main architecture bring-up file: it stores boot ABI globals, holds `_current_task[]`, describes CPU feature reporting, validates hardware-vs-config options, parses U-Boot arguments and DT selection, runs `setup_arch()`, initializes clocks/timers, and exposes `/proc/cpuinfo`. It depends on nearly every ARC subsystem: DT, SMP, MMU, caches, interrupts, unwind, clocks, and machine descriptors. Integration role is top-level architecture initialization and CPU topology registration. Risks: feature sanity checks can panic on config/hardware mismatch, and boot-argument/DT validation is security- and boot-critical.

## `sources/bpf-next/arch/arc/kernel/signal.c`
This is ARC signal delivery/return logic, centered on `rt_sigreturn`, `setup_rt_frame()`, `stash_usr_regs()`, `restore_usr_regs()`, `do_signal()`, and `do_notify_resume()`. It copies ARC register state into `ucontext`, handles ARCv2 extra registers, relies on `SA_RESTORER` user stubs, clears delay-slot state before entering handlers, and rewrites restartable syscalls by backing up `ret` by ISA-specific trap length. Integration role is the user-visible signal ABI. Risks: user-copy and frame layout are ABI-critical, and the delay-slot / syscall-restart handling is easy to regress.

## `sources/bpf-next/arch/arc/kernel/smp.c`
This file implements ARC generic SMP orchestration above platform hooks: CPU possible/present parsing from DT, secondary boot wait/kick, secondary CPU C entry, IPI message queuing, reschedule/call-function/stop delivery, and per-CPU IPI IRQ setup. `plat_smp_ops` is the extension point for hardware-specific SMP blocks like MCIP. Integration role is inter-CPU lifecycle and messaging. Risks: boot synchronization via `wake_flag`, cmpxchg-based IPI coalescing, and IRQ setup ordering are all subtle concurrency points.

## `sources/bpf-next/arch/arc/kernel/stacktrace.c`
This file provides stack trace APIs on top of the ARC DWARF unwinder when `CONFIG_ARC_DW2_UNWIND` is enabled. `arc_unwind_core()` seeds unwind state for current tasks, trapped contexts, or sleeping tasks switched out in `__switch_to`, then feeds callbacks used by `show_stacktrace()`, `save_stack_trace()`, `save_stack_trace_tsk()`, and `__get_wchan()`. Integration role is debugging, scheduler diagnostics, and perf callchains indirectly. Risk: sleeping-task unwinding depends on specific `__switch_to` prologue/layout assumptions.

## `sources/bpf-next/arch/arc/kernel/sys.c`
This file defines `sys_call_table` for ARC, wiring clone syscalls to assembly wrappers and `sys_mmap2` to `sys_mmap_pgoff`, then including the generated syscall table. It provides the low-level syscall dispatch table consumed from trap entry. Dependencies are `<asm/syscalls.h>` and `<asm/syscall_table_32.h>`. Risk is mainly ABI stability: syscall numbering and wrapper aliases must stay aligned with userspace headers and trap logic.

## `sources/bpf-next/arch/arc/kernel/traps.c`
`traps.c` is the C-side exception/trap policy layer. It implements generic `unhandled_exception()`, specific fault wrappers via `DO_ERROR_INFO`, misaligned-access emulation dispatch, machine-check termination, non-SWI trap classification for breakpoints/kprobes/kgdb, and instruction-error differentiation for kprobes. Integration role is turning low-level exception vectors into Linux signals, fixups, or fatal kernel dies. Risk: fault provenance must be classified correctly or user faults can panic the kernel, and kprobe/kgdb trap multiplexing shares the same vector family.

## `sources/bpf-next/arch/arc/kernel/troubleshoot.c`
This file emits rich fault diagnostics: register dumps, executable path reporting, faulting VMA lookup, verbose ECR decoding, `show_regs()`, and `show_kernel_fault_diag()`. It depends on `current->thread.callee_reg`, VM lookups, path helpers, and `show_stacktrace()`. Integration role is post-fault observability for crashes and warnings. Risk: some helper calls can sleep, so the code explicitly toggles preemption state; diagnostic-only, but subtle in panic contexts.

## `sources/bpf-next/arch/arc/kernel/unaligned.c`
This is the software emulation path for user-mode unaligned memory accesses when `CONFIG_ARC_EMUL_UNALIGNED` is enabled. It provides bytewise load/store fixup macros with exception tables, decodes the faulting instruction via `disasm_instr()`, emulates load/store semantics including writeback modes, updates PC including delay-slot and loop behavior, and reports `PERF_COUNT_SW_ALIGNMENT_FAULTS`. Integration role is architectural compatibility/performance fallback. Risks: only user-mode is handled, decode coverage is partial by design, and any bug can silently corrupt data or control flow.

## `sources/bpf-next/arch/arc/kernel/unaligned.h`
This header just declares `misaligned_fixup()` or supplies a stub that always returns failure when emulation is disabled. It is the compile-time abstraction used by trap handlers. Integration role is simple feature gating. Study note: behavior differences are entirely config-driven here.

## `sources/bpf-next/arch/arc/kernel/unwind.c`
This is the full ARC DWARF2 unwinder implementation, including unwind-table registration for the kernel and modules, `.eh_frame` header synthesis, CIE/FDE parsing, LEB128 decoding, CFA rule execution, and frame-state application in `arc_unwind()`. It depends on linker-provided unwind sections, module lifecycle hooks, and kernel/user memory access helpers. Integration role is foundational for stack traces, perf callchains, and module unwind metadata. Risks are high: malformed unwind data or parser mistakes can break debugging or crash unwinding paths; the code is dense and very stateful.

## `sources/bpf-next/arch/arc/kernel/vmlinux.lds.S`
This linker script defines ARC kernel layout: vector table placement, optional ICCM/DCCM sections, init sections, percpu area, text/rodata/rwdata/bss, optional `.eh_frame`, debug discards, and architecture-specific symbols like `_int_vec_base_lds`, `__start_unwind`, and `__arc_dccm_base`. It depends on generic linker macros and ARC cache/page/thread constants. Integration role is binary layout and section contract for early boot, exception vectors, unwind, and CCM placement. Risk: address/section alignment choices are hardware-visible and tightly coupled to boot assembly and memory-map assumptions.

## `sources/bpf-next/arch/arc/lib/Makefile`
This Makefile selects ARC optimized libc-style assembly implementations by ISA and alignment capability. Common objects include `memcmp`, `strlen`, etc.; `memcpy`/`memset`/`strcmp` variants switch between ARCompact and ARCv2, and unaligned-memory-enabled ARCv2 selects `memcpy-archs-unaligned.o`. Integration role is providing exported fast-path primitives referenced by the rest of the kernel and by `arcksyms.c`. Risk: wrong config selection changes semantics/performance for all callers.

## `sources/bpf-next/arch/arc/lib/memcmp.S`
This is a hand-optimized `memcmp` for ARC, with wordwise and bytewise paths, endianness-specific compare extraction, ZOL loops, and ARCv2 loop-structure workarounds because ARCv2 disallows a branch as the last ZOL instruction. It depends on ARC register/loop semantics and returns signed difference semantics as expected by C. Integration role is core string/memory comparison, exported for modules too. Risk: the control flow is dense and highly ISA-sensitive; off-by-one or endian mistakes would be pervasive.

## `sources/bpf-next/arch/arc/lib/memcpy-700.S`
This ARCompact/ARC700 `memcpy` uses alignment checks, 32-bit word copying when possible, and bytewise fallback otherwise. It preserves the destination pointer in `r5` as return value and handles tail bytes with endian-aware masking/merge of the last loaded word. Integration role is the main `memcpy` on ARCompact builds. Risk: tail handling is subtle and depends on alignment and endianness; overlap is not handled, consistent with `memcpy` contract.

## `sources/bpf-next/arch/arc/lib/memcpy-archs-unaligned.S`
This ARCv2 `memcpy` variant assumes unaligned memory accesses are efficient/allowed and therefore implements a much simpler bulk-copy loop using `ldd/std` or `ld/st` plus byte tail copy. `CONFIG_ARC_HAS_LL64` changes the transfer width and loop chunk size. Integration role is the fast memcpy path when `CONFIG_ARC_USE_UNALIGNED_MEM_ACCESS` is enabled. Risk: correctness/performance depends on the CPU truly tolerating unaligned accesses as configured.

## `sources/bpf-next/arch/arc/lib/memcpy-archs.S`
This is the general ARCv2 `memcpy` that handles aligned destinations and arbitrarily aligned sources without relying on unaligned accesses. It aligns the destination, then has separate source-offset cases (0, 1, 2, 3 bytes) using shifts/merges with endian-specific macros and wide-copy loops. Integration role is the safe optimized memcpy for ARCv2 when unaligned accesses are not assumed. Risks: the case-split logic is intricate, and endian-specific merge/extract macros are easy places for latent corruption bugs.

## `sources/bpf-next/arch/arc/lib/memset-archs.S`
ARCv2 `memset`/`memzero` implementation optimized around cache line behavior; when `L1_CACHE_SHIFT == 6`, it emits `prefetchw`/`prealloc` hints for 64-byte D-cache lines. It aligns the destination, expands the fill byte to word/dword patterns, then stores in 64-byte and 32-byte chunks before byte tails. Integration role is fast bulk memory initialization on ARCv2. Risk: optimization is explicitly tuned only for 64-byte cache lines, and the prefetch/prealloc assumptions are config-guarded but still hardware-coupled.

## `sources/bpf-next/arch/arc/lib/memset.S`
This is the ARCompact-style `memset`/`memzero`, handling tiny sizes, alignment, and word stores after replicating the fill byte. It uses simpler alignment logic than the ARCv2 version and shares the same `memzero` tail-call pattern. Integration role is baseline memory fill for ARCompact builds. Risk is moderate: alignment and small-size corner cases dominate correctness here, and all kernel code depends on it.
