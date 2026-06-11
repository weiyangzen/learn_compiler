## `sources/bpf-next/arch/sparc/kernel/sigutil_64.c`
- Purpose: saves/restores 64-bit SPARC signal-frame FPU state and register-window spill state between kernel `thread_info` storage and user `__siginfo_*` buffers.
- Important symbols: `save_fpu_state()`, `restore_fpu_state()`, `save_rwin_state()`, `restore_rwin_state()`, `FPRS_DL/FPRS_DU`, `TSTATE_PEF`, `NSWINS`, `set_thread_wsaved()`, `synchronize_user_stack()`.
- Dependencies: `current_thread_info()` layout (`fpregs`, `fpsaved`, `xfsr`, `gsr`, `reg_window`, `rwbuf_stkptrs`), low-level usercopy helpers, and SPARC FPU/window conventions.
- Integration/risk/study: strict 8-byte alignment checks gate restores; usercopy failures are accumulated via `err |= ...`; `restore_fpu_state()` clears hardware FPU enable and ORs `fpsaved[0]` with restored `fprs`, so stale state handling is worth tracing in callers.

## `sources/bpf-next/arch/sparc/kernel/smp_32.c`
- Purpose: generic 32-bit SPARC SMP bring-up/control layer shared across sun4m, sun4d, and LEON backends.
- Important symbols: `sparc32_ipi_ops`, `smp_prepare_cpus()`, `__cpu_up()`, `smp_callin()`, `sparc_start_secondary()`, `arch_send_call_function_*()`, `arch_smp_send_reschedule()`, `smp_setup_cpu_possible_map()`.
- Dependencies: backend hooks (`smp4m_*`, `smp4d_*`, `leon_*`), PROM CPU discovery (`cpu_find_by_instance`, `cpu_find_by_mid`), per-CPU `cpu_data`, and generic Linux SMP/IRQ helpers.
- Integration/risk/study: dispatch is heavily `sparc_cpu_model`-switched with `BUG()` on unsupported models; secondary boot ordering depends on `smp_commenced_mask`, `cpu_online()`, and architecture-specific pre-start/pre-online hooks.

## `sources/bpf-next/arch/sparc/kernel/smp_64.c`
- Purpose: 64-bit SPARC SMP implementation covering CPU bring-up, xcalls/IPIs, tick synchronization, cache/TLB shootdowns, hotplug, and percpu-area setup.
- Important symbols: topology masks (`cpu_sibling_map`, `cpu_core_map`, `cpu_core_sib_map`, `cpu_core_sib_cache_map`), `xcall_deliver()`, `smp_boot_one_cpu()`, `smp_synchronize_one_tick()`, `hypervisor_xcall_deliver()`, `smp_flush_tlb_*()`, `arch_smp_send_reschedule()`, `setup_per_cpu_areas()`.
- Dependencies: trap-block metadata, hypervisor/PROM CPU start APIs, `tick_ops`, TLB/cache helpers, CPU hotplug framework, and sun4u/sun4v-specific interrupt mechanisms.
- Integration role: central cross-CPU transport for function calls, scheduler IPIs, TLB/cache invalidation, KGDB capture, and stop/poke paths; `smp_setup_processor_id()` selects the xcall transport by `tlb_type`.
- Risks/study: retry/timeout logic in `spitfire`, `cheetah`, and `sun4v` mondo delivery is delicate; hotplug mutates sibling/core maps; the visible snippet contains `unsigned long pfn = folio_pfn(folio)` without a semicolon, which would be a compile-time issue if this is the exact source.

## `sources/bpf-next/arch/sparc/kernel/sparc_ksyms.c`
- Purpose: exports SPARC-specific symbol(s) to loadable modules.
- Important symbols: `EXPORT_SYMBOL(saved_command_line)`.
- Dependencies: module export infrastructure; comment indicates `drivers/sbus/char/openprom.c` needs this symbol.
- Integration/risk/study: minimal file, but symbol export is ABI-relevant for out-of-tree/in-tree modules expecting `saved_command_line`.

## `sources/bpf-next/arch/sparc/kernel/spiterrs.S`
- Purpose: trap-entry assembly for Spitfire error conditions: access errors, correctable ECC traps, and instruction/data access exceptions at TL0/TL1.
- Important symbols: `__spitfire_access_error`, `__spitfire_cee_trap`, `__spitfire_*_access_exception[_tl1]`, ASIs for `AFSR/AFAR/UDB*`, and trap exits `etrap`, `etraptl1`, `rtrap`.
- Dependencies: SPARC privileged registers (`%tt`, `%tl`, `%pil`), chipset error registers, and C handlers like `spitfire_access_error()` / `spitfire_data_access_exception_*()`.
- Integration role: latches hardware error state, clears sticky bits, raises PIL/enters trap framing, then hands decoded state to C for logging/recovery.
- Risks/study: ordering is critical to avoid recursive traps or RED-state transitions; comments document distinct UE vs CE handling and dual-UDB behavior on UltraSPARC-I/II.

## `sources/bpf-next/arch/sparc/kernel/sstate.c`
- Purpose: reports guest soft-state transitions to the sun4v hypervisor during boot, reboot, halt, poweroff, and panic.
- Important symbols: `do_set_sstate()`, `hv_supports_soft_state`, message strings aligned to 32 bytes, reboot/panic notifier blocks, `sstate_init()`, `sstate_running()`.
- Dependencies: `sun4v_hvapi_register()`, `sun4v_mach_set_soft_state()`, `prom_sun4v_guest_soft_state()`, reboot notifier chain, panic notifier list.
- Integration/risk/study: only active when `tlb_type == hypervisor`; early `core_initcall` registers support and emits `"Linux booting"`, later `late_initcall` transitions to `"Linux running"`.

## `sources/bpf-next/arch/sparc/kernel/stacktrace.c`
- Purpose: kernel stack walker for current or foreign tasks on SPARC, with optional scheduler-frame skipping.
- Important symbols: `__save_stack_trace()`, `save_stack_trace()`, `save_stack_trace_tsk()`, `kstack_valid()`, `kstack_is_trap_frame()`, `TSTATE_PRIV`, `STACK_BIAS`.
- Dependencies: SPARC stack-frame layout (`sparc_stackf`, `pt_regs`), thread-info `ksp`, scheduler symbol filtering, and optional function-graph tracer recovery via `return_to_handler`.
- Integration/risk/study: trap frames stop unwinding at user mode; foreign-task traces use saved `ksp`; function-graph mode synthesizes traced return PCs, so trace consumers must understand duplicated/adjusted frames.

## `sources/bpf-next/arch/sparc/kernel/starfire.c`
- Purpose: Starfire/E10000 platform support for detecting the machine and translating interrupt routing metadata.
- Important symbols: global `this_is_starfire`, `check_if_starfire()`, `starfire_hookup()`, `starfire_translate()`, `struct starfire_irqinfo`.
- Dependencies: PROM device tree (`/ssp-serial`), UPA I/O helpers `upa_readl()/upa_writel()`, and Starfire-specific UPAID/HWMID translation rules.
- Integration role: provides board-local translation register bookkeeping used by interrupt setup/xcall paths on Starfire-capable systems.
- Risks/study: uses linked-list global state with panic/halt-on-failure behavior; `imap_slots` reuse logic and sentinel `0xdeadbeaf` are worth checking when auditing interrupt routing corner cases.

## `sources/bpf-next/arch/sparc/kernel/sun4d_irq.c`
- Purpose: sun4d interrupt controller implementation for SS1000/SC2000, including SBUS dispatch, timer setup, IRQ masking, and device IRQ construction.
- Important symbols: `sun4d_handler_irq()`, `sun4d_sbus_handler_irq()`, `sun4d_mask_irq()/unmask_irq()`, `_sun4d_build_device_irq()`, `sun4d_init_timers()`, `sun4d_init_sbi_irq()`, `sun4d_init_IRQ()`.
- Dependencies: BW/SBI hardware helpers (`bw_*`, `acquire_sbi`, `release_sbi`, `set_sbi_tid`), OF properties (`board#`, `device-id`, `reg`), generic IRQ core, and `sparc_config`.
- Integration role: wires platform-specific hardware into generic Linux IRQ/timer abstractions, including clockevent/clocksource feature flags and timer IRQ registration.
- Risks/study: SBUS pending-bit clearing is explicitly noted as potentially double-acking; SMP masking uses `sun4d_imsk_lock`; timer init patches trap-table entries for level-14 ticker behavior.

## `sources/bpf-next/arch/sparc/kernel/sun4d_smp.c`
- Purpose: sun4d SMP backend providing boot sequencing, IPIs, cross-calls, per-CPU profiling timer handling, and CPU LED/status feedback.
- Important symbols: `sun4d_cpu_pre_starting()`, `sun4d_cpu_pre_online()`, `smp4d_boot_cpus()`, `smp4d_boot_one_cpu()`, `sun4d_ipi_interrupt()`, `sun4d_cross_call()`, `smp4d_percpu_timer_interrupt()`, `sun4d_init_smp()`.
- Dependencies: common 32-bit SMP layer (`cpu_callin_map`, `smp_commenced_mask`, `sparc32_ipi_ops`), boot PROM startup, cross-call shared buffer `ccall_info`, and sun4d interrupt generator registers.
- Integration role: installs the sun4d-specific `sparc32_ipi_ops` methods consumed by `smp_32.c` and routes timer interrupts into per-CPU `clock_event_device`s.
- Risks/study: cross-calls are globally serialized and spin on per-CPU completion bytes; startup waits on `current_set[]` and `cpu_callin_map[]`, so ordering bugs here can hard-hang AP boot.

## `sources/bpf-next/arch/sparc/kernel/sun4m_irq.c`
- Purpose: sun4m interrupt-controller and timer backend for onboard/SBUS/VME IRQ mapping and masking.
- Important symbols: register maps `sun4m_irq_percpu[]` / `sun4m_irq_global`, `sun4m_imask[]`, `sun4m_build_device_irq()`, `sun4m_mask_irq()/unmask_irq()`, `sun4m_init_timers()`, `sun4m_init_IRQ()`, `sun4m_nmi()`.
- Dependencies: OF `"interrupt"`/`"counter"` nodes, SBUS register accessors, generic IRQ allocation/linking, and `sparc_config`.
- Integration role: translates OF IRQ encodings into hardware mask bits, exposes clock/timer operations, and provides support hooks later used by `sun4m_smp.c`.
- Risks/study: many IRQ semantics are encoded in the static `sun4m_imask[]` table; global vs per-CPU masking is decided by `real_irq < OBP_INT_LEVEL_ONBOARD`; NMI path is diagnostic and halts the machine.

## `sources/bpf-next/arch/sparc/kernel/sun4m_smp.c`
- Purpose: sun4m SMP backend for CPU bring-up, software-IPI delivery, cross-calls, and per-CPU timer interrupts.
- Important symbols: IPI levels `IRQ_IPI_SINGLE/MASK/RESCHED/CROSS_CALL`, `smp4m_boot_cpus()`, `smp4m_boot_one_cpu()`, `sun4m_cross_call()`, `smp4m_cross_call_irq()`, `smp4m_percpu_timer_interrupt()`, `sun4m_init_smp()`.
- Dependencies: `sun4m_irq_percpu[]` from IRQ backend, common `sparc32_ipi_ops`, PROM `prom_startcpu()`, shared `current_set[]`, and per-CPU clockevent instances.
- Integration role: plugs sun4m-specific IPI transport into the generic 32-bit SMP layer and uses level-14 per-CPU timers for clockevent delivery in SMP mode.
- Risks/study: cross-call state is a single global buffer protected by `cross_call_lock`; AP startup adjusts trampoline entry per CPU by offsetting `sun4m_cpu_startup`.

## `sources/bpf-next/arch/sparc/kernel/sun4v_ivec.S`
- Purpose: assembly handlers for sun4v interrupt queues: CPU mondo, device mondo, resumable and non-resumable error queues.
- Important symbols: `sun4v_cpu_mondo`, `sun4v_dev_mondo`, `sun4v_res_mondo`, `sun4v_nonres_mondo`, queue head/tail ASI accesses, `cpu_mondo_counter`, `TRAP_LOAD_IRQ_WORK_PA`.
- Dependencies: per-CPU trap-block physical addresses, hypervisor queue layout, software interrupt registers, and C handlers `sun4v_resum_error()`, `sun4v_nonresum_error()`, overflow helpers.
- Integration role: drains hypervisor-fed queues, copies payloads into kernel buffers or IRQ-work storage, then triggers normal software interrupt processing.
- Risks/study: queue-full paths intentionally collapse head to tail and log overflow; device-mondo path handles negative IVEC values as encoded VIRQ cookies rather than table indexes.

## `sources/bpf-next/arch/sparc/kernel/sun4v_mcd.S`
- Purpose: tiny trap stub for sun4v “memory corruption detected precise” exceptions.
- Important symbols: `sun4v_mcd_detect_precise`, `sun4v_mem_corrupt_detect_precise`, `rtrap`.
- Dependencies: trap frame layout (`PTREGS_OFF`) and a C handler that consumes regs plus `%l4/%l5` state.
- Integration/risk/study: pure assembly-to-C bridge; behavior is entirely delegated to `sun4v_mem_corrupt_detect_precise()`.

## `sources/bpf-next/arch/sparc/kernel/sun4v_tlb_miss.S`
- Purpose: sun4v trap handlers for TLB misses, TSB misses, protection faults, access exceptions, unaligned faults, privileged actions, and trap-table patching.
- Important symbols: `sun4v_itlb_miss`, `sun4v_dtlb_miss`, `sun4v_dtlb_prot`, `sun4v_*acc*`, `sun4v_mna`, `sun4v_patch_tlb_handlers`, and macros `LOAD_*TLB_INFO`, `COMPUTE_TSB_PTR`.
- Dependencies: scratchpad fault-info block, hypervisor MMU trap API (`HV_MMU_MAP_ADDR_TRAP`), shared page-table-walk helpers (`tsb_miss_page_table_walk*`), and many C fault-report handlers.
- Integration role: fast-paths TSB hits directly into hypervisor MMU mappings, falls back to common page-table walks/fault handling, and runtime-patches generic trap-table slots to these sun4v-specific implementations.
- Risks/study: scratchpad and register conventions are extremely dense; error paths persist failing vaddr/ctx/pte/error globals before switching to TL1 reporting, which is useful when tracing fatal MMU faults.

## `sources/bpf-next/arch/sparc/kernel/sys32.S`
- Purpose: compat assembly shim for 32-bit `mmap2`, converting page-offset units before jumping to native `sys_mmap`.
- Important symbols: `sys32_mmap2`, `sys_mmap`, `sllx %o5, 12, %o5`.
- Dependencies: SPARC calling convention and the kernel’s expectation that `mmap2` offsets are 4 KiB based.
- Integration/risk/study: comment notes it uses `jmpl` rather than `call` to avoid return-stack side effects; this is ABI glue, not a full syscall implementation.

## `sources/bpf-next/arch/sparc/kernel/sys_sparc32.c`
- Purpose: 32-bit compat syscall adapters on sparc64, mainly for widened offsets, `stat64`, and signal-action translation.
- Important symbols: `COMPAT_SYSCALL_DEFINE*` wrappers, `cp_compat_stat64()`, `compat_sys_sparc_sigaction`, `compat_sys_rt_sigaction`.
- Dependencies: generic compat helpers (`compat_ptr`, `get_compat_sigset`, `put_compat_sigset`), VFS `kstat`, and native `ksys_*` helpers.
- Integration role: provides the compat entry points referenced by the generated syscall table for 32-bit tasks running on 64-bit kernels.
- Risks/study: ABI quirk is explicit in `sparc_sigaction`: negative `sig` values are expected and inverted before calling common handlers; `cp_compat_stat64()` hardcodes padding/field placement and is part of the userspace ABI.

## `sources/bpf-next/arch/sparc/kernel/sys_sparc_32.c`
- Purpose: native sparc32-specific syscall implementations and mmap/layout helpers with SPARC ABI quirks.
- Important symbols: `arch_get_unmapped_area()`, `sparc_mmap_check()`, `sys_sparc_pipe`, `sys_mmap2`, `sys_mmap`, `sys_sparc_remap_file_pages`, `sys_nis_syscall`, `sparc_breakpoint`, `sys_getdomainname`.
- Dependencies: VMA search/allocation helpers, hugepage alignment helpers, signal delivery, `current_pt_regs()`, and `uts_sem`.
- Integration role: supplies non-standard SPARC syscall behavior and architecture-specific address-space policy used by the MM subsystem.
- Risks/study: shared mappings must satisfy SHMLBA coloring unless hugepages are involved; `nis_syscall` intentionally rate-limits noisy logs for unimplemented legacy calls.

## `sources/bpf-next/arch/sparc/kernel/sys_sparc_64.c`
- Purpose: native sparc64 syscall/mmap ABI layer, including 32-bit-layout handling, SysV IPC multiplexing, timing syscalls with SPARC-specific `timex` packing, `utrap_install`, and trap-driven helpers.
- Important symbols: `invalid_64bit_range()`, `arch_get_unmapped_area[_topdown]()`, `get_fb_unmapped_area()`, `arch_pick_mmap_layout()`, `sys_sparc_ipc`, `sys_sparc64_personality`, `sys_64_munmap`, `sys_64_mremap`, `sys_utrap_install`, `sys_memory_ordering`, `sys_kern_features`.
- Dependencies: thread flags (`TIF_32BIT`), VA-hole constants, generic IPC/syscall helpers, context tracking for breakpoints, and per-thread `utraps` storage.
- Integration role: owns the 64-bit address-space policy and several SPARC-only syscalls referenced from `syscall.tbl`.
- Risks/study: VA exclusion logic is central to correctness on 64-bit tasks; `utrap_install` does copy-on-write-like duplication of the handler table when shared count `utraps[0] > 1`, so that array layout is ABI-internal but semantically important.

## `sources/bpf-next/arch/sparc/kernel/syscalls.S`
- Purpose: assembly syscall/trap glue for execve variants, sigreturn, fork/clone, exit, syscall dispatch, and return-path error/carry handling.
- Important symbols: `sys64_execve`, `sys32_execve`, `sys_rt_sigreturn`, `sys_vfork`, `sys_fork`, `sys_clone`, `ret_from_fork`, `sparc_exit[_group]`, `linux_sparc_syscall[32]`, `ret_sys_call`.
- Dependencies: generated syscall tables (`sys_call_table32/64`), thread-info flags (`TI_FLAGS`, `TI_SYS_NOERROR`, `TI_NEW_CHILD`), tracing hooks, and SPARC register-window semantics (`flushw`).
- Integration role: this is the architectural syscall fast path and return convention encoder, including SPARC’s carry-bit error reporting in `TSTATE`.
- Risks/study: dispatch/tracing split between native and compat paths is performance-sensitive; restart/error handling updates `%tpc/%tnpc` and carry bits manually, so this file is key when debugging syscall ABI regressions.

## `sources/bpf-next/arch/sparc/kernel/syscalls/Makefile`
- Purpose: generates SPARC syscall-number and syscall-table headers from `syscall.tbl`.
- Important symbols/config: outputs `arch/$(SRCARCH)/include/generated/uapi/asm/unistd_{32,64}.h` and `.../generated/asm/syscall_table_{32,64}.h` via `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`.
- Dependencies: Kbuild `if_changed`, `CONFIG_SHELL`, and the manifest `syscall.tbl`.
- Integration/risk/study: this is the build bridge between table data and both user ABI headers and assembly/C dispatch tables; any table edits rely on these generated artifacts.

## `sources/bpf-next/arch/sparc/kernel/syscalls/syscall.tbl`
- Purpose: declarative SPARC syscall-number map for common, 32-bit, and 64-bit ABIs.
- Important symbols/config: columns are `<nr> <abi> <name> <entry> <compat>`; notable SPARC-only entries include `memory_ordering`, `utrap_install`, `kern_features`, custom execve/exit glue, and many compat overrides.
- Dependencies: consumed by the generator scripts from the neighboring Makefile; referenced assembly/C entrypoints must exist with matching names.
- Integration role: canonical ABI source for syscall numbering, compat/native entry selection, and generated table/header contents.
- Risks/study: duplicated numbers across `32`/`64` ABIs are intentional; table mixes legacy SunOS/NIS placeholders with modern syscalls, so entrypoint mismatches here would be a user-visible ABI break.

## `sources/bpf-next/arch/sparc/kernel/sysfs.c`
- Purpose: sparc64 CPU/topology sysfs support, including per-CPU cache/clock attributes and optional hypervisor MMU statistics exposure.
- Important symbols: per-CPU `mmu_stats`, `SHOW_MMUSTAT_ULONG`, `mmu_stat_group`, `mmustat_enable`, `cpu_core_attrs`, `register_cpu_online()`, `topology_init()`.
- Dependencies: `cpu_data`, CPU hotplug state machine (`cpuhp_setup_state`), `work_on_cpu()`, and sun4v MMU stat hypervisor calls.
- Integration role: registers `/sys/devices/system/cpu/...` attributes and enables per-CPU hypervisor MMU accounting when supported.
- Risks/study: MMU-stat enable/disable is executed on the target CPU because the HV API is per-strand; hotplug cleanup exists only under `CONFIG_HOTPLUG_CPU`.

## `sources/bpf-next/arch/sparc/kernel/systbls.h`
- Purpose: internal declarations for SPARC syscall entrypoints and compat adapters used across C and assembly glue.
- Important symbols: prototypes for `sys_getpagesize`, `sys_sparc_pipe`, `sys_nis_syscall`, `sparc_breakpoint`, compat `stat64`/pread/pwrite/fallocate wrappers, and sparc64-only syscalls such as `sys_utrap_install` and `sys_memory_ordering`.
- Dependencies: `CONFIG_SPARC32/64`, compat types, and `asm/utrap.h`.
- Integration/risk/study: header binds together generated syscall-table entries, C implementations, and assembly call sites; naming mismatches here would surface as link failures or wrong entry bindings.

## `sources/bpf-next/arch/sparc/kernel/systbls_32.S`
- Purpose: materializes the native 32-bit syscall table from generated header data.
- Important symbols: `sys_call_table`, inclusion of `<asm/syscall_table_32.h>`, `__SYSCALL` macro expansion to `.long`.
- Dependencies: generated `syscall_table_32.h` from the syscall build rules.
- Integration/risk/study: simple but ABI-critical; the macro intentionally ignores compat variants because this file is already the native 32-bit table.

## `sources/bpf-next/arch/sparc/kernel/systbls_64.S`
- Purpose: materializes sparc64 native syscall table and, when `CONFIG_COMPAT` is enabled, the compat 32-bit dispatch table.
- Important symbols: `sys_call_table32`, `sys_call_table64`, alias `sys_call_table`, inclusion of `<asm/syscall_table_{32,64}.h>`.
- Dependencies: generated headers and `CONFIG_COMPAT`.
- Integration/risk/study: `__SYSCALL_WITH_COMPAT` maps to compat entrypoints for `sys_call_table32` and native entrypoints for `sys_call_table64`; this is the assembly endpoint of the table-generation pipeline.

## `sources/bpf-next/arch/sparc/kernel/termios.c`
- Purpose: converts between kernel `ktermios` and user-visible legacy `termio`, `termios`, and `termios2` layouts for SPARC.
- Important symbols: `_VMIN`, `_VTIME`, `kernel_termios_to_user_termio()`, `user_termios_to_kernel_termios()`, `kernel_termios_to_user_termios()`, `_1` legacy variants.
- Dependencies: `linux/termios_internal.h`, usercopy helpers, and the canonical `ICANON`/`VMIN`/`VTIME` semantics.
- Integration role: architecture-specific ABI marshalling for tty ioctls touching historical terminal structures.
- Risks/study: non-canonical mode remaps `c_cc[4:5]` from `VEOF/VEOL` to `VMIN/VTIME`; this is pure userspace ABI compatibility logic.

## `sources/bpf-next/arch/sparc/kernel/time_32.c`
- Purpose: 32-bit SPARC clocksource/clockevent and RTC bring-up for SBUS/PCI-era machines.
- Important symbols: `timer_interrupt()`, global `timer_ce` / per-CPU `sparc32_clockevent`, `timer_cs`, `register_percpu_ce()`, `clock_probe()`, `time_init()`, `sparc32_late_time_init()`.
- Dependencies: `sparc_config` callbacks/feature flags, SBUS timer registers, platform RTC registration (`m48t59`), and generic clocksource/clockevent infrastructure.
- Integration role: chooses PCI vs SBUS timer init, exposes a periodic global timer clockevent and optional per-CPU profile timers, and registers RTC backing devices from OF.
- Risks/study: `timer_cs` relies on `timer_cs_internal_counter` plus hardware offset under a seqlock; SMP behavior depends on backend-populated `sparc_config.features` such as `FEAT_L14_ONESHOT`.

## `sources/bpf-next/arch/sparc/kernel/time_64.c`
- Purpose: sparc64 timer, clockevent, clocksource, delay, RTC, and cpufreq-adjusted tick infrastructure.
- Important symbols: `tick_operations`/`stick_operations`/`hbtick_operations`, `setup_sparc64_timer()`, `timer_interrupt()`, `clocksource_tick`, `sched_clock()`, `time_init_early()`, `time_init()`, RTC platform drivers.
- Dependencies: privileged `%tick/%stick` or Hummingbird MMIO timer access, hypervisor vs non-hypervisor `tlb_type`, PROM clock-frequency discovery, clockevents/clocksource core, and optional CPUFreq notifier.
- Integration role: selects the timer backend at boot, patches `get_tick` users, registers the system clocksource/clockevent, and wires various RTC device models from OF/platform code.
- Risks/study: backend selection materially changes privilege/IRQ behavior and VDSO clock mode; cpufreq updates mutate `cpu_data(cpu).clock_tick` using a per-CPU reference table rather than reprobing firmware.

## `sources/bpf-next/arch/sparc/kernel/trampoline_32.S`
- Purpose: AP boot trampolines for sun4m, sun4d, and LEON 32-bit SPARC SMP systems.
- Important symbols: `sun4m_cpu_startup`, `sun4d_cpu_startup`, `leon_smp_cpu_startup`, `smp_callin`, `cpu_panic`, `smp_penguin_ctable`.
- Dependencies: trap bases, `current_set[]`, thread-info stack layout, SRMMU setup helper `poke_srmmu`, and PROM- or hardware-provided CPU ID sources.
- Integration role: early AP code sets PSR/WIM/TBR, establishes temporary stack/current pointer, initializes MMU/cache state, then jumps into C SMP bring-up.
- Risks/study: code runs before normal kernel invariants exist; CPU ID derivation differs by platform (trapbase slot, bootbus register, LEON ASR17), so debugging AP boot requires matching the correct path.

## `sources/bpf-next/arch/sparc/kernel/trampoline_64.S`
- Purpose: sparc64 secondary CPU startup trampoline, including TLB locking, temporary trap-table takeover, hypervisor/PROM differences, and handoff to `smp_callin`.
- Important symbols: `sparc64_cpu_startup`, `spitfire/cheetah/niagara_*_startup`, `niagara_lock_tlb`, `after_lock_tlb`, `prom_entry_lock`, `tramp_stack`.
- Dependencies: chipset detection macros, PROM `call-method` TLB loaders or sun4v hypervisor mapping traps, trap-block setup helpers, per-CPU thread-info pointers, and `smp_callin`.
- Integration role: brings an AP from firmware state to fully kernel-owned execution with locked kernel mappings, initialized contexts, trap tables, and proper `%g4/%g5/%g6` semantics.
- Risks/study: this is one of the most fragile boot paths in the subset; it mixes firmware calls, live trap-table patching, temporary stacks, and architecture-dependent context register programming.

## `sources/bpf-next/arch/sparc/kernel/traps_32.c`
- Purpose: 32-bit SPARC synchronous/asynchronous trap handling in C, including fatal trap diagnostics, illegal/privileged instruction faults, FPU traps, watchpoints, divide-by-zero, and trap init.
- Important symbols: `die_if_kernel()`, `do_hw_interrupt()`, `do_illegal_instruction()`, `do_memaccess_unaligned()`, `do_fpd_trap()`, `do_fpe_trap()`, `handle_*`, `trap_init()`.
- Dependencies: SPARC `pt_regs`/`reg_window32`, signal helpers, optional `do_mathemu()`, FPU save/load helpers, and `current_thread_info()` offsets checked against assembly constants.
- Integration role: converts low-level trap entries into Linux signals or kernel death paths and validates `thread_info` layout assumptions used by assembly code.
- Risks/study: FPU ownership diverges between SMP and non-SMP builds (`last_task_used_math` vs `TIF_USEDFPU`); `trap_init()`’s offset assertions are a hard coupling point between C structures and assembly ABI.
