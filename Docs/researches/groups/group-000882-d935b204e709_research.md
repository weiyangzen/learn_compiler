## `sources/bpf-next/arch/sh/kernel/cpu/shmobile/cpuidle.c`
- Purpose: registers a `cpuidle_driver` for SH Mobile with three advertised idle states (`C1` sleep, `C2` sleep+self-refresh, `C3` standby+self-refresh); `sh_mobile_setup_cpuidle()` clears `CPUIDLE_FLAG_UNUSABLE` based on `sh_mobile_sleep_supported`.
- Integration: all states enter through `cpuidle_sleep_enter()` and ultimately call `sh_mobile_call_standby()`. Risk/study: `allowed_mode` is hard-coded to `SUSP_SH_SLEEP`, so state selection appears to collapse to index 0 regardless of enabled flags; audit whether clock-dependency logic was intentionally stubbed.

## `sources/bpf-next/arch/sh/kernel/cpu/shmobile/pm.c`
- Purpose: SH Mobile suspend glue; defines pre/post sleep notifier chains, supported sleep-mode bitmasks, on-chip RAM base selection, and the platform suspend entrypoint `sh_pm_enter()`.
- Integration: `sh_mobile_register_self_refresh()` copies common assembly entry/resume stubs plus board-specific self-refresh snippets into on-chip RAM, then extends `sh_mobile_sleep_supported`; `late_initcall(sh_pm_init)` installs `platform_suspend_ops` and cpuidle. Risk/study: tightly coupled to hard-coded MMIO addresses and the memory layout expected by `sleep.S`.

## `sources/bpf-next/arch/sh/kernel/cpu/shmobile/sleep.S`
- Purpose: self-contained suspend/resume assembly copied into on-chip RAM; `sh_mobile_sleep_enter_start..end` saves CPU/MMU/cache/register state, optionally invokes self-refresh hooks, programs standby mode, then executes `sleep`; `sh_mobile_sleep_resume_start..end` restores state and returns with `rte`.
- Integration: layout depends on `struct sh_sleep_data` offsets/macros from `asm/suspend.h`, and on `pm.c` placing entry code, board hooks, and resume code at precise offsets. Risk/study: this is ABI-like firmware code inside the kernel; any offset/register mismatch breaks suspend resume catastrophically.

## `sources/bpf-next/arch/sh/kernel/crash_dump.c`
- Purpose: implements `copy_oldmem_page()` for crash dump reading by mapping the old physical page with `ioremap()`, copying via `copy_to_iter()`, then unmapping.
- Integration: small arch hook for `linux/crash_dump.h`. Risk/study: relies on callers to supply sane `offset`/`csize`; no extra bounds checking beyond page-sized mapping.

## `sources/bpf-next/arch/sh/kernel/debugtraps.S`
- Purpose: defines `debug_trap_table`, a 16-entry jump table for trap vectors `0x30..0x3f`.
- Integration: `entry-common.S` indexes this table for debug traps; `CONFIG_KGDB` and `CONFIG_SH_STANDARD_BIOS` change whether singlestep and BIOS traps are routed to dedicated handlers or the generic debug handler.

## `sources/bpf-next/arch/sh/kernel/disassemble.c`
- Purpose: SH instruction disassembler used for diagnostics; `sh_table[]` encodes mnemonics, operand formats, and nibble patterns, while `print_sh_insn()` decodes a 16-bit instruction and `show_code()` prints a window around `regs->pc`.
- Integration: depends on `asm/ptrace.h` register state and kernel symbol printing (`%pS`). Risk/study: opcode matching is a linear table scan and includes aliases/duplicates intentionally; PC-relative loads dereference with `__get_user`, so malformed addresses degrade output quality rather than decode coverage.

## `sources/bpf-next/arch/sh/kernel/dma-coherent.c`
- Purpose: arch DMA cache-maintenance helpers: `arch_dma_prep_coherent()` purges a newly coherent buffer, and `arch_sync_dma_for_device()` selects invalidate/writeback/purge based on `dma_data_direction`.
- Integration: wraps SH cache ops via `sh_cacheop_vaddr()` and region flush helpers. Risk/study: default case is `BUG()`, so bad direction values are fatal.

## `sources/bpf-next/arch/sh/kernel/dumpstack.c`
- Purpose: stack/memory dump support; `dump_mem()` prints stack words, `show_trace()` runs the active unwinder, `show_stack()` combines raw stack dump plus symbolic trace, and `stack_reader_dump()` scans a stack for kernel text addresses.
- Integration: hooks into `asm/unwinder.h`, ftrace graph tracing, and lock-debug reporting. Risk/study: `stack_reader_dump()` is heuristic scanning, while `show_trace()` is the authoritative unwinder-facing path.

## `sources/bpf-next/arch/sh/kernel/dwarf.c`
- Purpose: full DWARF `.eh_frame` unwinder: parses CIE/FDE entries into RB trees, allocates per-frame/per-register state from mempools, executes CFA instructions, and registers a `dwarf-unwinder` early at boot.
- Integration: serves stack tracing, `return_address()`, perf callchains, and module unwind info via `module_dwarf_finalize()/cleanup()`. Risks/study: file explicitly notes DWARF64 and `DWARF_VAL_OFFSET` limitations; malformed data tends to hit `UNWINDER_BUG()`, and unwinding is intentionally cut short across `ret_from_irq` because interrupt-frame DWARF info is considered unreliable.

## `sources/bpf-next/arch/sh/kernel/entry-common.S`
- Purpose: main low-level exception, interrupt-return, debug-trap, and syscall dispatch path for SH32; includes `ret_from_exception`, `system_call`, userspace resume/work handling, and `sys_call_table` dispatch.
- Integration: ties together `debug_trap_table`, `do_notify_resume`, `do_syscall_trace_enter/leave`, scheduler/preemption hooks, and the precise `pt_regs` stack layout used by ptrace and signal code. Risk/study: trap-number ABI and saved-register ordering are hard contracts across multiple files.

## `sources/bpf-next/arch/sh/kernel/ftrace.c`
- Purpose: dynamic ftrace text patching and function-graph support for SH; `ftrace_make_nop/call()` swap callsites, `ftrace_update_ftrace_func()` repoints `ftrace_call`, and `prepare_ftrace_return()` hooks return addresses for graph tracing.
- Integration: uses NMI-safe deferred text modification (`nmi_running`, `MOD_CODE_WRITE_FLAG`) plus cache flushing after patching; function-graph mode also patches `ftrace_graph_call`. Risk/study: correctness depends on exact instruction templates (`MCOUNT_INSN_SIZE`, `GRAPH_INSN_OFFSET`) and careful concurrent text modification rules.

## `sources/bpf-next/arch/sh/kernel/head_32.S`
- Purpose: early SH32 boot entry `_stext`; initializes SR/stack/thread-info, optionally reprograms PMB mappings, clears BSS, optionally initializes FDT early, runs `cpu_init`, then jumps to `start_kernel`.
- Integration: exports `boot_params_page` and `stack_start`, which later SMP code reuses for secondary CPU bootstrap. Risk/study: PMB setup is architecture-critical and filled with hard-coded register semantics; misprogramming here breaks the entire virtual-memory model.

## `sources/bpf-next/arch/sh/kernel/hw_breakpoint.c`
- Purpose: perf/ptrace-facing hardware breakpoint support for the SH UBC; manages per-CPU slot assignment, attr translation, alignment validation, exception dispatch, and one-shot ptrace semantics.
- Integration: central object is `struct sh_ubc *sh_ubc`, registered later by SoC code through `register_sh_ubc()`; trap notifications route through `hw_breakpoint_exceptions_notify()`. Risk/study: the dummy `ubc_dummy` makes early calls safe but inert, and slot count/clock lifecycle are entirely delegated to the UBC backend.

## `sources/bpf-next/arch/sh/kernel/idle.c`
- Purpose: generic SH idle path; `default_idle()` sets BL, enables IRQs, executes `cpu_sleep()`, then disables IRQs again; `select_idle_routine()` installs it unless a platform override already populated `sh_idle`.
- Integration: `arch_cpu_idle()` simply calls the selected function, while hotplug/dead-CPU paths reuse `cpu_sleep()` loops. Risk/study: comment already notes the enable/sleep sequencing may be racy.

## `sources/bpf-next/arch/sh/kernel/io.c`
- Purpose: machine-independent I/O memory helpers `memcpy_fromio()`, `memcpy_toio()`, and `memset_io()`, including an SH4-specific fast path for aligned large reads.
- Integration: core exported memory-I/O primitives used by drivers. Risk/study: alignment logic is 32-bit specific (`u32` casts), and `memset_io()` is intentionally simple/unoptimized.

## `sources/bpf-next/arch/sh/kernel/io_trapped.c`
- Purpose: trapped-I/O framework that maps fake inaccessible virtual pages to I/O resources and emulates accesses in the address-error handler via `handle_trapped_io()`.
- Integration: maintains `trapped_io`/`trapped_mem` lists, uses `vmap(..., PAGE_NONE)` to force faults, then decodes the faulting instruction through `handle_unaligned_access()` with custom `mem_access` callbacks. Risk/study: `size` is unused in `match_trapped_io_handler()`, and `register_trapped_io()` fills every `pages[k]` with `virt_to_page(tiop)` rather than advancing per page, which is worth auditing.

## `sources/bpf-next/arch/sh/kernel/ioport.c`
- Purpose: SH `ioport_map()` implementation; first checks trapped-I/O mappings, otherwise returns `port + sh_io_port_base`.
- Integration: tiny ABI bridge between generic port I/O and SH’s memory-mapped port base. Risk/study: `sh_io_port_base` defaults to `-1`, so platform initialization must set it correctly.

## `sources/bpf-next/arch/sh/kernel/irq.c`
- Purpose: core IRQ entry/dispatch, `/proc/interrupts` arch lines, IRQ-stack/softirq-stack handling, hotplug IRQ migration, and `init_IRQ()`.
- Integration: `do_IRQ()` enters generic IRQ accounting, demuxes via `irq_lookup()/irq_demux()`, dispatches, then exits; optional `CONFIG_IRQSTACKS` switches to per-CPU hardirq/softirq stacks via inline assembly. Risk/study: stack-switch code is low-level and register-sensitive; hotplug migration forces affinity when masks no longer match online CPUs.

## `sources/bpf-next/arch/sh/kernel/irq_32.c`
- Purpose: SHcompact IRQ flag primitives; `arch_local_irq_restore()` reconstructs SR interrupt-mask state, and `arch_local_save_flags()` captures just the mask bits.
- Integration: exported arch IRQ helpers used widely by locking and low-level code. Risk/study: only IRQ-disable bits are preserved/restored, not a full SR snapshot.

## `sources/bpf-next/arch/sh/kernel/kdebugfs.c`
- Purpose: creates the top-level debugfs directory `sh` and exports `arch_debugfs_dir`.
- Integration: small initialization anchor for SH-specific debugfs users.

## `sources/bpf-next/arch/sh/kernel/kgdb.c`
- Purpose: SH KGDB backend: register descriptions, breakpoint instruction bytes, single-step emulation by patching the next instruction with `STEP_OPCODE`, and die-notifier integration.
- Integration: handles trap-based debug entry and exposes register get/set helpers expected by generic KGDB. Risk/study: single-step for branch/delay-slot instructions is approximate by design, and `stepped_address/stepped_opcode` are global state, so review assumptions about single-CPU debugger execution.

## `sources/bpf-next/arch/sh/kernel/kprobes.c`
- Purpose: software kprobes/kretprobes implementation using SH breakpoints; arms/disarms probes, emulates single-step by planting temporary probes on successor instructions, and provides a trampoline for return probes.
- Integration: per-CPU `current_kprobe` and saved-opcode slots coordinate nested probes and post-step restoration; exception notifications stop generic handling when a probe consumed the trap. Risk/study: branch-target calculations in `prepare_singlestep()` deserve scrutiny, especially sign handling for displacement-based branches and delay-slot cases.

## `sources/bpf-next/arch/sh/kernel/machine_kexec.c`
- Purpose: SH kexec/crashkernel support; normal path rewrites the page list to virtual addresses, copies `relocate_new_kernel` into the control page, flushes caches, reloads VBR from BIOS, and jumps into the relocation stub.
- Integration: pairs with `relocate_kernel.S`; `reserve_crashkernel()` parses/reserves crashkernel memory and can disable `memory_limit` when the crash region overlaps it. Risk/study: `native_machine_crash_shutdown()` is explicitly a no-op for UP and “definitely broken for SMP”.

## `sources/bpf-next/arch/sh/kernel/machvec.c`
- Purpose: machine-vector selection and defaulting; parses `sh_mv=` early param, searches the `.machvec.init` section, and fills missing callbacks with generic implementations in `sh_mv_setup()`.
- Integration: establishes `sh_mv`, which `setup.c`, IRQ init, memory init, and mode-pin queries all consume. Risk/study: invalid `sh_mv=` panics after printing available vectors; section alignment is explicitly sanity-checked.

## `sources/bpf-next/arch/sh/kernel/module.c`
- Purpose: SH module relocation support; `apply_relocate_add()` handles a small set of `Elf32_Rela` relocation types, and finalize/cleanup hook module DWARF unwind metadata.
- Integration: ABI/tooling-critical for SH module loading, especially immediate-field relocations and `.eh_frame` unwind registration. Risk/study: unsupported relocation types fail module load with `-ENOEXEC`.

## `sources/bpf-next/arch/sh/kernel/nmi_debug.c`
- Purpose: boot-parameter-driven NMI debugging helper; `nmi_debug=` registers a die notifier and can print task state, registers, add debounce delay, or turn the NMI into `NOTIFY_BAD`.
- Integration: pure diagnostics layer over `DIE_NMI`. Risk/study: parameter parsing mutates the input string in place and enables the notifier whenever the option is present.

## `sources/bpf-next/arch/sh/kernel/perf_callchain.c`
- Purpose: perf callchain collection for kernel samples; records `regs->pc` and then feeds reliable unwound addresses into `perf_callchain_store()`.
- Integration: thin wrapper around the active SH unwinder via `unwind_stack()`. Risk/study: unreliable frames are dropped entirely.

## `sources/bpf-next/arch/sh/kernel/perf_event.c`
- Purpose: generic SH PMU framework for hardware counters; allocates per-CPU event slots, reserves/releases PMC hardware, maps generic perf event types to backend encodings, and drives start/stop/read hooks.
- Integration: backends register via `register_sh_pmu()`, supplying `event_map`, cache-event tables, read/enable/disable methods, and event count. Risk/study: PMU is marked `PERF_PMU_CAP_NO_INTERRUPT`, so this only supports counting, not interrupt-driven sampling.

## `sources/bpf-next/arch/sh/kernel/process.c`
- Purpose: architecture-specific task-struct duplication and extended-state lifetime management; copies lazy FPU state on fork, frees xstate on task release, and sizes the xstate cache based on hardware/soft FPU support.
- Integration: shared between process creation and FPU context-management code. Risk/study: `task_xstate_cachep` remains `NULL` when `xstate_size` is zero, so callers must respect the no-FPU path.

## `sources/bpf-next/arch/sh/kernel/process_32.c`
- Purpose: SH32 process/thread routines: register dump, userspace thread start, thread flush, `copy_thread()`, `__switch_to()`, and wait-channel lookup.
- Integration: kernel-thread creation uses `ret_from_kernel_thread`; normal fork uses `ret_from_fork`; switch code restores banked kernel register context and may eagerly restore FPU state. Risk/study: `copy_thread()` mixes user, kernel-thread, DSP, TLS, and FPU setup in one path, so this is a key fork ABI file.

## `sources/bpf-next/arch/sh/kernel/ptrace.c`
- Purpose: simple register metadata helpers that translate between register names and offsets using `regoffset_table`.
- Integration: depends on `regoffset_table` defined in `ptrace_32.c`; used by generic ptrace/register-inspection code.

## `sources/bpf-next/arch/sh/kernel/ptrace_32.c`
- Purpose: full SH32 ptrace backend: regset views, legacy `PTRACE_PEEKUSR/POKEUSR`, user single-step via hardware breakpoints, and syscall trace enter/leave hooks.
- Integration: exports the authoritative `regoffset_table`, integrates with `perf_event` breakpoints through `ptrace_triggered()`, and emits syscall tracepoints/audit records. Risk/study: single-step is implemented with a ptrace-owned hardware breakpoint slot (`ptrace_bps[0]`), not software trap patching.

## `sources/bpf-next/arch/sh/kernel/reboot.c`
- Purpose: default SH `machine_ops` for restart/shutdown/poweroff/halt; restart disables IRQs, flushes global TLBs, triggers an address error, then falls back to watchdog reset or infinite sleep.
- Integration: exposes `machine_restart()`, `machine_shutdown()`, `machine_halt()`, `machine_power_off()`, and optional crash shutdown through the `machine_ops` table. Risk/study: restart logic is deliberately multi-stage because not all platforms support the same reset mechanism.

## `sources/bpf-next/arch/sh/kernel/relocate_kernel.S`
- Purpose: relocation stub copied into the kexec control page; saves complete register state, walks the kexec indirection list, swaps/copies pages into place, jumps to the new kernel, and optionally swaps back for kexec-jump.
- Integration: called directly from `machine_kexec()`; exports `relocate_new_kernel` and `relocate_new_kernel_size`. Risk/study: page handling uses swapping rather than one-way copying to support resume-to-old-kernel semantics.

## `sources/bpf-next/arch/sh/kernel/return_address.c`
- Purpose: `return_address(depth)` implementation for SH using the DWARF unwinder when enabled, otherwise always returning `NULL`.
- Integration: repeatedly calls `dwarf_unwind_stack()` and frees intermediate frames. Risk/study: warns if requested depth cannot be fully unwound, so callers should treat it as best-effort.

## `sources/bpf-next/arch/sh/kernel/setup.c`
- Purpose: main arch setup path: boot parameter decoding, initrd validation, command-line construction, machine-vector setup, early device/FDT init, paging setup, memory-resource registration, and final CPU-name formatting.
- Integration: central bootstrap nexus for `enable_mmu()`, `setup_initial_init_mm()`, `paging_init()`, `sh_mv_setup()`, `plat_early_device_setup()`, and SMP setup. Risk/study: `__add_active_range()` currently assumes at most one active range per node and also bolts PMB mappings for newly activated RAM.

## `sources/bpf-next/arch/sh/kernel/sh_bios.c`
- Purpose: wrapper for LinuxSH BIOS/GDB trap services via `trapa #0x3f`; supports console writes, node-address fetch, shutdown, GDB detach, and VBR discovery/reload.
- Integration: tied to the debug trap table entry for vector `0x3f`; also provides an early console backend under `CONFIG_EARLY_PRINTK`. Risk/study: everything is gated on `gdb_vbr_vector` being discovered from the preexisting VBR.

## `sources/bpf-next/arch/sh/kernel/sh_ksyms_32.c`
- Purpose: exports SH32 libc/compiler helper symbols and selected MM symbols to modules, including memcpy/memset, delay helpers, checksum code, division/shift helpers, and optional `mcount`.
- Integration: module ABI surface for compiler-generated runtime calls and low-level assembly helpers. Risk/study: this export list is architecture- and toolchain-specific.

## `sources/bpf-next/arch/sh/kernel/signal_32.c`
- Purpose: SH32 signal delivery and return paths; builds/restores `sigframe`/`rt_sigframe`, manages FPU state in signal contexts, synthesizes sigreturn trampolines when needed, and handles syscall restart rules.
- Integration: consumes `pt_regs`, FDPIC function descriptors, VDSO sigreturn helpers, and ptrace/single-step state; `do_notify_resume()` is the userspace-return hook. Risk/study: the manual return stub encodings and `UNWINDGUARD` are ABI-relevant details, especially for old compilers/unwinders.

## `sources/bpf-next/arch/sh/kernel/smp.c`
- Purpose: SH SMP core: CPU maps, boot CPU and secondary CPU bring-up, hotplug disable/die/play-dead, IPI send/receive, stop-the-world helpers, and SMP-aware TLB shootdowns.
- Integration: heavily delegates to platform `mp_ops`; secondary startup depends on `stack_start` exported by `head_32.S`. Risk/study: this file owns most cross-CPU TLB semantics on MMU builds, so platform IPI correctness is critical.

## `sources/bpf-next/arch/sh/kernel/stacktrace.c`
- Purpose: generic stack-trace capture helpers `save_stack_trace()` and `save_stack_trace_tsk()` using the active unwinder and optional scheduler-frame filtering.
- Integration: built on `unwind_stack()` and `stacktrace_ops`. Risk/study: task trace path uses `tsk->thread.sp` but passes `current` as the task argument to `unwind_stack()`, which is worth checking against unwinder expectations.

## `sources/bpf-next/arch/sh/kernel/swsusp.c`
- Purpose: minimal SH hibernation hooks; identifies `__nosave` PFNs, saves processor state by forcing FPU init, and restores by flushing all local TLB state.
- Integration: used by generic swsusp/kexec-jump paths. Risk/study: restore path is intentionally sparse, implying most CPU state is reconstructed elsewhere.

## `sources/bpf-next/arch/sh/kernel/sys_sh.c`
- Purpose: SH-specific syscall wrappers for nonstandard ABIs: legacy `old_mmap`, `sys_mmap2`, and user-exposed `sys_cacheflush`.
- Integration: `sys_cacheflush` validates the user range against a VMA, then performs D-cache/I-cache operations via SH cache helpers. Risk/study: `mmap2` uses a fixed 4K-shift ABI independent of `PAGE_SIZE`, which is a user ABI contract.

## `sources/bpf-next/arch/sh/kernel/sys_sh32.c`
- Purpose: SH32 syscall calling-sequence adapters: `sys_sh_pipe`, `sys_pread_wrapper`, `sys_pwrite_wrapper`, `sys_fadvise64_64_wrapper`, and `sh_sync_file_range6`.
- Integration: pure ABI glue between SH register conventions and generic kernel helpers. Risk/study: endian-sensitive 64-bit argument reconstruction is explicit in `sys_fadvise64_64_wrapper`.

## `sources/bpf-next/arch/sh/kernel/syscalls/Makefile`
- Purpose: build-time generator for SH syscall headers: emits UAPI `unistd_32.h` and internal `syscall_table.h` from `syscall.tbl` using `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.
- Integration: tooling-critical for keeping the syscall ABI list and the assembly syscall table in sync.

## `sources/bpf-next/arch/sh/kernel/syscalls/syscall.tbl`
- Purpose: authoritative SH syscall-number table; maps syscall numbers to ABI (`common`), public names, and entry symbols.
- Integration: drives generated UAPI numbering and `sys_call_table` contents, including SH-specific wrappers (`old_mmap`, `sys_sh_pipe`, `sys_sh_sync_file_range6`) and modern time64/syscall additions. Risk/study: this is the user-visible syscall ABI source of truth.

## `sources/bpf-next/arch/sh/kernel/syscalls_32.S`
- Purpose: materializes `sys_call_table` in assembly by including generated `asm/syscall_table.h`.
- Integration: consumed by `system_call` in `entry-common.S`; tightly coupled to the generated header from `syscalls/Makefile`.

## `sources/bpf-next/arch/sh/kernel/time.c`
- Purpose: SH time initialization; runs `timer_probe()`, `clk_init()`, and installs a late init hook that probes up to two `"earlytimer"` platform devices for clockevent/clocksource registration.
- Integration: part of the boot timekeeping path. Risk/study: comments document that lack of a real clocksource falls back transparently to jiffies.

## `sources/bpf-next/arch/sh/kernel/topology.c`
- Purpose: exports basic CPU topology and registers per-CPU devices; `cpu_core_map[]` is populated by `arch_update_cpu_topology()`, and `topology_init()` registers CPUs in sysfs.
- Integration: currently very coarse: `cpu_coregroup_map()` returns `cpu_possible_mask` for every CPU. Risk/study: topology reporting is intentionally simplistic and should not be read as accurate package/core discovery.
