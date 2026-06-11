## `sources/bpf-next/arch/sparc/kernel/process.c`
- Purpose: syscall front-end wrappers for `fork`, `vfork`, `clone`, and `clone3` on SPARC, translating register ABI into `kernel_clone_args`.
- Important symbols: `sparc_fork()`, `sparc_vfork()`, `sparc_clone()`, `sparc_clone3()`, `synchronize_user_stack()`, `kernel_clone()`, `sys_clone3()`.
- Key behavior: `fork`/`vfork` always reuse the parent frame pointer stack; `clone` decodes flags from `UREG_I0`, TLS from `UREG_I3`, and conditionally takes a user-supplied child stack from `UREG_I1`.
- Dependencies/integration: tightly coupled to SPARC register conventions (`UREG_*`), `copy_thread()` semantics, and `CONFIG_COMPAT` pointer translation for 32-bit tasks.
- Risks/study notes: all three classic clone paths restore `UREG_I1` on restartable error because `copy_thread()` may clobber `%o1`; `pidfd` and `parent_tid` both come from `UREG_I2`, so ABI interpretation matters.

## `sources/bpf-next/arch/sparc/kernel/process_32.c`
- Purpose: SPARC32 process/thread lifecycle, low-level restart/power functions, register dumps, stack walking, FPU state cleanup, and thread creation.
- Important symbols: `sparc_idle`, `pm_power_off`, `scons_pwroff`, `arch_cpu_idle()`, `machine_halt()`, `machine_restart()`, `machine_power_off()`, `show_regs()`, `show_stack()`, `exit_thread()`, `flush_thread()`, `copy_thread()`, `__get_wchan()`.
- Thread creation: `copy_thread()` builds the child trap frame at the top of the kernel stack, supports kernel threads via `args->fn`, clones user stack frames with `clone_stackframe()`, and implements SunOS-style fork/clone return conventions except for `clone3()`.
- Dependencies/integration: depends on PROM reset/power APIs, AUXIO power register access, `thread_info`, `pt_regs`, SPARC PSR/WIM handling, and `ret_from_fork`/`ret_from_kernel_thread`.
- Risks/study notes: FPU save rules diverge for `CONFIG_SMP`; child start state forces interrupts disabled (`PSR_PIL`) to avoid scheduler lock races; user-supplied stack cloning can fail with `-EFAULT`; stack traces are bounded and heuristic.

## `sources/bpf-next/arch/sparc/kernel/process_64.c`
- Purpose: SPARC64 equivalents for idle handling, register dumps, cross-CPU backtraces/PMU snapshots, user window synchronization, signal-time window faulting, thread creation, and task duplication.
- Important symbols: `arch_cpu_idle()`, `arch_cpu_idle_dead()`, `show_regs()`, `arch_trigger_cpumask_backtrace()`, `pmu_snapshot_all_cpus()`, `synchronize_user_stack()`, `fault_in_user_windows()`, `copy_thread()`, `arch_dup_task_struct()`, `__get_wchan()`.
- Key behavior: hypervisor idle path manually toggles `PSTATE_IE` and uses `sun4v_cpu_yield()`; `copy_thread()` handles 32-bit and 64-bit stacks, supports kernel threads, preserves `utraps`, and switches clone3 to regular Linux child return semantics.
- Dependencies/integration: tied to sun4u/sun4v CPU modes, `thread_info` window buffers, FPU save state, PMU `pcr_ops`, sysrq registration, and `kstack_valid()`.
- Risks/study notes: user window flush/copy paths can raise `SIGBUS`/`SIGSEGV`; ADI-related `TIF_MCDPER` is propagated lazily in `arch_dup_task_struct()`; global register/PMU snapshot logic polls without strong synchronization and is diagnostic rather than precise.

## `sources/bpf-next/arch/sparc/kernel/prom.h`
- Purpose: tiny shared header for PROM/device-tree support.
- Important symbols: `of_console_init()`, `prom_early_allocated`.
- Dependencies/integration: included by PROM construction and IRQ translation code.
- Risks/study notes: no policy here; it is purely a declaration point for common PROM state.

## `sources/bpf-next/arch/sparc/kernel/prom_32.c`
- Purpose: SPARC32 Open Firmware helpers for early allocation, device-node path component construction, and console discovery.
- Important symbols: `prom_early_alloc()`, `build_path_component()`, `of_console_init()`, path helpers for `sbus`, `pci`, `ebus`, `ambapp`, and platform-default naming.
- Key behavior: derives Open Firmware-style `name@...` path segments from `reg`/`interrupts` properties; console init handles `PROM_V0`, `PROM_V2`, and `PROM_V3` separately and exports `of_console_device`, `of_console_path`, and `of_console_options`.
- Dependencies/integration: uses memblock, `romvec`/PROM callbacks, `of_*` tree walkers, and SPARC PROM globals such as `prom_vers`, `prom_lock`, and `restore_current()`.
- Risks/study notes: many paths hard-stop with `prom_halt()` on malformed firmware data; fixed local/path buffer sizes are assumed sufficient; `of_fill_in_cpu_data()` and `irq_trans_init()` are stubs here.

## `sources/bpf-next/arch/sparc/kernel/prom_64.c`
- Purpose: SPARC64 PROM/device-tree support with richer path naming and CPU-node interrogation/population.
- Important symbols: `prom_early_alloc()`, `build_path_component()`, `arch_find_n_match_cpu_physical_id()`, `of_find_node_by_cpuid()`, `of_populate_present_mask()`, `of_fill_in_cpu_data()`, `of_console_init()`.
- Key behavior: path naming varies by bus and platform (`sun4u`, `sun4v`, `upa`, `virtual-devices`, `usb`, `i2c`, `firewire`); CPU iteration populates `cpu_data()` cache/tick/core/proc fields from OF properties.
- Dependencies/integration: depends on `tlb_type`, `cpu_data`, OF property conventions (`reg`, `portid`, `upa-portid`, `cpuid`), and SMP CPU mask helpers.
- Risks/study notes: hypervisor systems bypass some CPU population flows; missing CPU identity properties are fatal in some paths and warnings in others; the `i2c` path helper explicitly notes its address encoding is incomplete.

## `sources/bpf-next/arch/sparc/kernel/prom_common.c`
- Purpose: common PROM/Open Firmware glue shared by 32-bit and 64-bit SPARC.
- Important symbols: exported globals `of_console_device`, `of_console_path`, `of_console_options`; helpers `of_getintprop_default()`, `of_set_property()`, `of_find_in_proplist()`, `prom_build_devicetree()`.
- Key behavior: wraps SPARC PROM property enumeration quirks in `prom_common_nextprop()`, builds the PDT device tree with `of_pdt_build_devicetree()`, and initializes the console immediately after tree creation.
- Dependencies/integration: bridges Linux OF/PDT infrastructure with firmware callbacks like `prom_nextprop`, `prom_getproperty`, and `prom_getchild`.
- Risks/study notes: `of_set_property()` only updates an existing property and leaves a `procfs` update TODO; SPARC32 vs SPARC64 `prom_nextprop()` semantics differ, hence the explicit quirk handler.

## `sources/bpf-next/arch/sparc/kernel/prom_irqtrans.c`
- Purpose: firmware interrupt-specifier translation for multiple SPARC host bridges and virtual interrupt domains.
- Important symbols: controller-specific builders/init functions such as `psycho_irq_build()`, `sabre_irq_build()`, `schizo_irq_build()`, `pci_sun4v_irq_build()`, `fire_irq_build()`, `sbus_of_build_irq()`, `central_build_irq()`, `sun4v_vdev_irq_build()`, and dispatcher `irq_trans_init()`.
- Key behavior: converts device-tree `ino`/`reg` data into `imap`/`iclr` register addresses for `build_irq()`, and installs controller-specific pre-handlers where DMA ordering requires it (`sabre_wsync_handler()`, `tomatillo_wsync_handler()`).
- Dependencies/integration: depends on OF `model`/`compatible`/`reg` properties, platform devices, `sun4v_build_irq()`, `irq_install_pre_handler()`, and controller register layouts.
- Risks/study notes: register offsets and `reg[]` index use are highly hardware-specific; some invalid mappings halt the machine; SYSIO/SBUS mapping tables duplicate logic also found in `sbus.c`, so drift is a maintenance risk.

## `sources/bpf-next/arch/sparc/kernel/psycho_common.c`
- Purpose: shared PCI/IOMMU/streaming-buffer support for Psycho-derived host bridges.
- Important symbols: `psycho_check_stc_error()`, `psycho_check_iommu_error()`, `psycho_pcierr_intr()`, `psycho_iommu_init()`, `psycho_pbm_init_common()`.
- Key behavior: reads and clears streaming-buffer diagnostic state, records IOMMU tag/data error entries, decodes PCI AFSR/AFAR faults, initializes IOMMU register addresses and TSB base, and fills common `pci_pbm_info` fields.
- Dependencies/integration: tied to `pci_pbm_info`, `iommu`, `strbuf`, UPA MMIO helpers, `iommu_table_init()`, and PCI error-scanning helpers.
- Risks/study notes: diagnostic-mode probing is explicitly dangerous because dirty streaming-buffer lines can be invalidated; error handling is largely forensic after potential corruption; `psycho_iommu_init()` only accepts 64K/128K TSB sizing from this visible code.

## `sources/bpf-next/arch/sparc/kernel/psycho_common.h`
- Purpose: shared declarations/macros for Psycho-family PCI controller code.
- Important symbols: `PSYCHO_CONFIG_BASE`, `PSYCHO_CONFIG_ENCODE`, `psycho_pci_config_mkaddr()`, `enum psycho_error_type`, and function prototypes.
- Dependencies/integration: consumed by PCI host-bridge code that needs SPARC Psycho config-space encoding and common error/IOMMU helpers.
- Risks/study notes: the config-space layout comment is ABI-relevant; callers must pass correct bus/devfn/register fields or generate invalid MMIO addresses.

## `sources/bpf-next/arch/sparc/kernel/ptrace_32.c`
- Purpose: SPARC32 ptrace and ELF regset implementation.
- Important symbols: `regwindow32_get()/set()`, `genregs32_get()/set()`, `fpregs32_get()/set()`, `arch_ptrace()`, `syscall_trace()`, plus `sparc32_regsets` and legacy `ptrace32_regsets`.
- Key behavior: exposes general and FP register sets, includes the current register window contents in user-visible register dumps, and supports legacy `PTRACE_GETREGS`, `GETFPREGS`, `READTEXT`, and `WRITEDATA` flows.
- Dependencies/integration: depends on `flush_user_windows()`, `access_process_vm()`, user-regset helpers, and task `thread.kregs`.
- Risks/study notes: writable PSR bits are intentionally limited to `PSR_ICC|PSR_SYSCALL`; several FPU save/clear hooks are compiled out with `#if 0`, so correctness depends on surrounding context-switch behavior; legacy ptrace read/write converts partial copies into `-EIO`.

## `sources/bpf-next/arch/sparc/kernel/ptrace_64.c`
- Purpose: SPARC64 ptrace support, including compat 32-bit regsets and syscall trace hooks.
- Important symbols: `flush_ptrace_access()`, `regwindow64_get()/set()`, 64-bit and compat `genregs*`/`fpregs*` handlers, `compat_arch_ptrace()`, `arch_ptrace()`, `syscall_trace_enter()`, `syscall_trace_leave()`, `regs_query_register_offset()`, `regs_get_kernel_stack_nth()`.
- Key behavior: handles D-cache/I-cache coherence after ptrace memory access on non-hypervisor systems, exports both native and compat register views, and wires ptrace tracing into seccomp, audit, and tracepoint entry/exit paths.
- Dependencies/integration: depends on TLB type, FPU/window save helpers, `trace/events/syscalls`, audit/seccomp, `task_user_regset_view()`, and kernel stack pointer helpers.
- Risks/study notes: compat paths manually read/write 32-bit register windows and are easy to break; cache flush logic is microarchitecture-sensitive (`spitfire`, aliasing); only selected `tstate` bits are writable through regsets.

## `sources/bpf-next/arch/sparc/kernel/reboot.c`
- Purpose: reboot, halt, and poweroff implementation for the non-32-bit path shown here.
- Important symbols: `scons_pwroff`, exported `pm_power_off`, `machine_power_off()`, `machine_halt()`, `machine_restart()`.
- Dependencies/integration: uses PROM reboot/halt APIs and `of_console_device` type to gate poweroff on serial-console systems.
- Risks/study notes: poweroff is intentionally suppressed for serial-console boxes unless `scons_pwroff` is enabled; `machine_restart()` sanitizes `reboot_command` by trimming a newline before issuing firmware resets.

## `sources/bpf-next/arch/sparc/kernel/rtrap_32.S`
- Purpose: SPARC32 low-level trap return path for user and kernel returns.
- Important symbols: `ret_trap_entry`, `ret_trap_kernel`, `ret_trap_continue`, `ret_trap_pull_one_window`, `ret_trap_unaligned_pc`, `srmmu_rett_stackchk`, and runtime patch labels `rtrap_*patch*`.
- Key behavior: tests for reschedule and signal/resume work, calls `do_notify_resume`, drains buffered windows with `try_to_clear_window_buffer`, restores user windows from stack when needed, and validates PC/NPC alignment before `rett`.
- Dependencies/integration: tightly coupled to `thread_info` flags, PSR/WIM register semantics, trap-frame layout, MMU ASIs, and helper routines like `schedule`, `window_ret_fault`, and `do_memaccess_unaligned`.
- Risks/study notes: correctness depends on exact WIM rotation and patch-time instruction replacement for window count/CPU model; user-stack validation is minimal and escalates to fault handlers; this is highly ABI- and microarchitecture-sensitive assembly.

## `sources/bpf-next/arch/sparc/kernel/rtrap_64.S`
- Purpose: SPARC V9 return-from-trap path covering user resumes, kernel resumes, NMI/IRQ cases, preemption, signal delivery, window restoration, and deferred FPU restore.
- Important symbols: `__handle_preemption`, `__handle_user_windows`, `__handle_signal`, `rtrap`, `rtrap_irq`, `rtrap_nmi`, `rt_continue`, `user_rtt_restore`, `kern_rtt`, plus patch sections `.sun4v_*`, `.sun_m7_*`, `.fast_win_ctrl_*`.
- Key behavior: holds interrupts off while checking `_TIF_USER_WORK_MASK`, calls `schedule`/`do_notify_resume`/`fault_in_user_windows`, restores globals and ins, switches back to user MMU context, and performs kernel/user window fill and FPU-depth unwind logic before `retry`.
- Dependencies/integration: depends on `PSTATE`, `PIL`, `TSTATE`, sun4v patching, context-tracking choice of `schedule_user`, deferred FPU save stacks in `thread_info`, and MMU ASI access.
- Risks/study notes: extremely stateful assembly with patchable instruction sequences for platform variants; manual interrupt-state transitions and window-control register use are fragile; the deferred FPU restore path assumes the `TI_FPDEPTH` stack is consistent.

## `sources/bpf-next/arch/sparc/kernel/sbus.c`
- Purpose: UltraSPARC SBUS controller support including SYSIO IOMMU/streaming-buffer setup, interrupt mapping, SBUS64 enabling, and hardware error handlers.
- Important symbols: `sbus_set_sbus64()`, `sbus_build_irq()`, `sysio_ue_handler()`, `sysio_ce_handler()`, `sysio_sbus_error_handler()`, `sysio_register_error_handlers()`, `sbus_iommu_init()`, `sbus_init()`.
- Key behavior: programs SYSIO IOMMU and streaming buffer registers, allocates `iommu`/`strbuf` objects into `dev.archdata`, translates SBUS INOs into Linux IRQs, and registers ECC/SBUS fault interrupts.
- Dependencies/integration: depends on OF `reg`/`portid`, UPA MMIO, IOMMU common code, `request_irq()`, platform devices, and Starfire-specific hooks.
- Risks/study notes: initialization is fail-fast with `prom_halt()` on many errors; controller register offsets are hardcoded; error handlers mostly diagnose and continue rather than recover; interrupt translation tables overlap conceptually with `prom_irqtrans.c`.

## `sources/bpf-next/arch/sparc/kernel/setup.c`
- Purpose: common sysctl registration for SPARC kernel controls.
- Important symbols: `sparc_sysctl_table`, `init_sparc_sysctls()`.
- Key behavior: exposes `kernel/reboot-cmd`, `kernel/stop-a`, `kernel/scons-poweroff`, and `kernel/tsb-ratio` (`CONFIG_SPARC64` only).
- Dependencies/integration: backed by globals from setup/reboot code such as `reboot_command`, `stop_a_enabled`, `scons_pwroff`, and `sysctl_tsb_ratio`.
- Risks/study notes: these sysctls directly mutate low-level boot/reboot behavior, so they are operational rather than purely informational.

## `sources/bpf-next/arch/sparc/kernel/setup_32.c`
- Purpose: SPARC32 early boot, command-line parsing, runtime code patching, architecture setup, and topology registration.
- Important symbols: `prom_sync_me()`, `prom_early_console`, `boot_flags_init()`, `per_cpu_patch()`, `leon_patch()`, `sparc32_start_kernel()`, `setup_arch()`, `sun_do_break()`, `topology_init()`.
- Key behavior: detects CPU model from PROM strings, optionally patches instructions for `sun4d`/`leon`, parses `-d/-h/-p` and `mem=`, installs a PROM sync hook, initializes MMU and paging, and registers CPUs for `/proc/cpuinfo` consistency.
- Dependencies/integration: tied to PROM bootargs, trap table symbols, MMU setup, IDPROM, memory bank discovery, KADB hooks, and CPU patch tables emitted elsewhere.
- Risks/study notes: runtime self-modifying code is central here; `prom_sync_me()` is marked broken; boot parsing is manual and permissive; much of the logic assumes legacy firmware/device globals rather than modern discovery abstractions.

## `sources/bpf-next/arch/sparc/kernel/setup_64.c`
- Purpose: SPARC64 early boot, runtime patching, hardware capability derivation, IRQ stack allocation, and initial architecture setup.
- Important symbols: `boot_flags_init()`, `per_cpu_patch()`, `sun4v_patch_*()`, `sun_m7_patch_2insn_range()`, `popc_patch()`, `pause_patch()`, `start_early_boot()`, `sparc64_elf_hwcap`, `init_sparc64_elf_hwcap()`, `alloc_irqstack_bootmem()`, `setup_arch()`.
- Key behavior: patches instruction sequences per CPU/hypervisor family, initializes sun4v hypervisor API support, derives userspace HWCAP bits from chip tables or machine description, reports capabilities, and allocates per-CPU hardirq/softirq stacks after CPU discovery.
- Dependencies/integration: depends on patch-section symbols, `tlb_type`, `sun4v_chip_type`, MDESC access, memblock, early console, and trap/IRQ initialization.
- Risks/study notes: heavy reliance on self-modifying code with explicit `flush`/`wmb`; HWCAP logic mixes firmware-provided `hwcap-list` with hardcoded fallbacks; the `-P` boot switch forcibly enables UltraSPARC-III P-cache and taints the kernel.

## `sources/bpf-next/arch/sparc/kernel/signal32.c`
- Purpose: compat 32-bit signal delivery/return on SPARC64.
- Important symbols: `signal_frame32`, `rt_signal_frame32`, `do_sigreturn32()`, `do_rt_sigreturn32()`, `setup_frame32()`, `setup_rt_frame32()`, `do_signal32()`, `do_sys32_sigstack()`, `flush_signal_insns()`.
- Key behavior: builds/restores 32-bit signal frames, preserves v8plus upper register halves via `siginfo_extra_v8plus_t`, optionally saves FPU and register-window state, emits in-frame syscall trampolines, and restarts interrupted syscalls using SPARC carry-bit conventions.
- Dependencies/integration: depends on compat signal/user-context ABIs, `save_fpu_state()`/`restore_fpu_state()`, register-window helpers, page-table walking for instruction-cache flush, and generic signal core (`get_signal()`, `signal_setup_done()`).
- Risks/study notes: user-frame ABI is delicate and includes magic-checked v8plus extensions; `flush_signal_insns()` disables interrupts and walks current page tables directly; invalid frames or restore failures deliberately convert into `SIGSEGV`.

## `sources/bpf-next/arch/sparc/kernel/signal_32.c`
- Purpose: native SPARC32 signal delivery, return, resume notification, and old `sigstack` syscall support.
- Important symbols: `signal_frame`, `rt_signal_frame`, `do_sigreturn()`, `do_rt_sigreturn()`, `setup_frame()`, `setup_rt_frame()`, `do_signal()`, `do_notify_resume()`, `do_sys_sigstack()`.
- Key behavior: saves current register/FPU/window state into signal frames, places a userspace trap trampoline if no restorer is supplied, restarts interrupted syscalls by stashing `orig_i0` in `%g6`, and processes `_TIF_SIGPENDING`/`_TIF_NOTIFY_*` on resume.
- Dependencies/integration: depends on `flush_sig_insns()`, `used_math()`, thread window buffers, signal core helpers, and resume-user-mode work.
- Risks/study notes: supports both legacy and rt signal frame ABIs; restart logic is constrained by glibc assumptions about preserved globals; invalid setup sometimes escalates to `SIGILL`-exit rather than simple failure.

## `sources/bpf-next/arch/sparc/kernel/signal_64.c`
- Purpose: native SPARC64 signal handling plus `getcontext()`/`setcontext()` support.
- Important symbols: `sparc64_set_context()`, `sparc64_get_context()`, `rt_signal_frame`, `do_rt_sigreturn()`, `setup_rt_frame()`, `do_signal()`, `do_notify_resume()`.
- Key behavior: reads/writes `ucontext` general/FPU state, only permits selected `tstate` bits to change, builds/restores rt signal frames on the biased 64-bit stack, optionally delegates to `do_signal32()` for compat tasks, and performs resume work around `user_exit()/user_enter()`.
- Dependencies/integration: depends on `uctx` layout, exception context tracking, FPU/window helpers, compat signal path, and uprobe/resume-user-mode infrastructure.
- Risks/study notes: `set_context`/`get_context` directly touch user register-window memory at `STACK_BIAS + %sp`; only rt signal frames are implemented in the visible native path; frame/address validation is minimal beyond alignment and subsequent copy faults.

## `sources/bpf-next/arch/sparc/kernel/sigutil.h`
- Purpose: shared declarations for signal-time FPU and register-window save/restore helpers.
- Important symbols: `save_fpu_state()`, `restore_fpu_state()`, `save_rwin_state()`, `restore_rwin_state()`.
- Dependencies/integration: used by both 32-bit and compat signal code.
- Risks/study notes: ABI is centered on `__siginfo_fpu_t` and `__siginfo_rwin_t`, so layout changes must stay synchronized with userspace-visible signal frame code.

## `sources/bpf-next/arch/sparc/kernel/sigutil_32.c`
- Purpose: SPARC32 implementations of signal helper routines for FPU and register-window state preservation.
- Important symbols: `save_fpu_state()`, `restore_fpu_state()`, `save_rwin_state()`, `restore_rwin_state()`.
- Key behavior: forces an FPU save if needed, copies FP register/queue state into signal buffers, restores saved window buffers into `thread_info`, then calls `synchronize_user_stack()` to push them back to user memory.
- Dependencies/integration: depends on `fpsave`, `PSR_EF`, `TIF_USEDFPU` or `last_task_used_math`, `thread_info` window buffers, and the signal frame helper types.
- Risks/study notes: alignment and `access_ok()` checks are strict; `restore_rwin_state()` accepts up to `NSWINS` buffered windows then fails if stack synchronization leaves residual windows; correctness differs between SMP and non-SMP FPU ownership models.
