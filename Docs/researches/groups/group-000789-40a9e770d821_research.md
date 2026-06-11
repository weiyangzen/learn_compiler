## `sources/bpf-next/arch/mips/kernel/signal.c`
- Purpose: core MIPS signal delivery/return path for the native ABI, including sigframe layout, register save/restore, FP/MSA context handling, syscall restart rewriting, and resume-to-userspace dispatch.
- Important symbols: `struct sigframe`, `struct rt_sigframe`, `protected_save_fp_context()`, `protected_restore_fp_context()`, `setup_sigcontext()`, `restore_sigcontext()`, `get_sigframe()`, `handle_signal()`, `do_signal()`, `do_notify_resume()`, global `struct mips_abi mips_abi`, and `signal_setup()` selecting `save_fp_context`/`restore_fp_context`.
- Configuration-sensitive behavior: `CONFIG_MIPS_FP_SUPPORT` gates FP save/restore; `CONFIG_CPU_HAS_MSA` adds extensible `uc_extcontext` save/restore with `MSA_EXTCONTEXT_MAGIC`; `CONFIG_TRAD_SIGNALS` enables legacy `sigaction`, `sigsuspend`, `sigreturn`; `CONFIG_SMP` changes FP context function selection; `CONFIG_EVA` forces kernel-side FP copying paths.
- Dependencies/integration: relies on `signal-common.h`, `struct mips_abi`, VDSO offsets (`vdso_image`), FPU/MSA helpers, restart error conventions (`ERESTART*`), `rseq_signal_deliver()`, altstack helpers, and low-level exit path via inline jump to `syscall_exit`.
- Risks: user-memory touching loops retry after probing sigcontext fields, so malformed user frames can still terminate with `SIGSEGV`; extended-context parsing must respect `magic/size` exactly; FP ownership/preemption logic is delicate around live hardware state; frame size and alignment differ with cache-line and ABI rules.
- Study notes: this is the anchor file for signal semantics across MIPS ABIs; the other signal files mainly adapt frame layout and compat types around these helpers.

## `sources/bpf-next/arch/mips/kernel/signal32.c`
- Purpose: compat wrappers for 32-bit signal syscalls on kernels where the main native path is not plain o32.
- Important symbols: `sys32_sigsuspend()` forwarding to `compat_sys_rt_sigsuspend`, and `SYSCALL_DEFINE3(32_sigaction, ...)` translating `compat_sigaction` to/from `k_sigaction`.
- Dependencies/integration: uses `compat_sigset_t`, `compat_sigaction`, `do_sigaction()`, and compat user-access helpers; shares signal semantics with the common/native signal code rather than implementing frame setup itself.
- Risks: handler pointer conversion goes through signed 32-bit `s32 handler` then to `void __user *`; correctness depends on ABI expectations for sign extension and userspace layout.
- Study notes: this file is narrow in scope; it only adapts old-style syscall arguments and masks, not delivery/return mechanics.

## `sources/bpf-next/arch/mips/kernel/signal_n32.c`
- Purpose: n32-specific realtime signal frame definition, setup, and sigreturn for the MIPS n32 ABI.
- Important symbols: `struct ucontextn32`, `struct rt_sigframe_n32`, `sysn32_rt_sigreturn()`, `setup_rt_frame_n32()`, and `struct mips_abi mips_abi_n32`.
- Configuration/ABI details: defines its own restart syscall number `__NR_N32_restart_syscall`; uses `compat_stack_t`, `compat_sigset_t`, and `compat_siginfo` even though register state uses native `struct sigcontext`.
- Dependencies/integration: reuses common helpers from `signal.c` such as `get_sigframe()`, `setup_sigcontext()`, `restore_sigcontext()`, and VDSO metadata via `vdso_image_n32`.
- Risks: mixed-width ABI is easy to misread; `uc_link` is stored as `s32`, sigmask uses conversion helpers, and return path still trusts user-controlled frame memory after `access_ok`.
- Study notes: compare with `signal_o32.c` to see the split between “compat frame + native sigcontext” versus “compat frame + compat sigcontext”.

## `sources/bpf-next/arch/mips/kernel/signal_o32.c`
- Purpose: o32 compatibility signal implementation, including legacy and realtime frame layouts, setup, and sigreturn on 64-bit kernels.
- Important symbols: `struct sigframe32`, `struct ucontext32`, `struct rt_sigframe32`, `setup_sigcontext32()`, `restore_sigcontext32()`, `setup_frame_32()`, `setup_rt_frame_32()`, `sys32_sigreturn()`, `sys32_rt_sigreturn()`, and `struct mips_abi mips_abi_32`.
- ABI details: uses `struct sigcontext32` offsets in `mips_abi_32` so common FP save/restore helpers land on the correct 32-bit fields; custom restart syscall number is `__NR_O32_restart_syscall`.
- Dependencies/integration: bridges o32 user layout to common signal machinery through `protected_save_fp_context()`, `protected_restore_fp_context()`, `get_sigframe()`, compat sigset converters, compat altstack helpers, and `vdso_image_o32`.
- Risks: frame layout and register width truncation are correctness-critical; DSP register save/restore ordering must match userspace `sigcontext32`; old-style and RT paths coexist, increasing maintenance surface.
- Study notes: this is the fullest compat signal implementation; it mirrors native `signal.c` closely but swaps in compat frame and sigcontext types.

## `sources/bpf-next/arch/mips/kernel/smp-bmips.c`
- Purpose: SMP bring-up, IPI delivery, CPU hotplug, reset-vector relocation, and CPU-specific setup for Broadcom BMIPS cores.
- Important symbols: `bmips_smp_setup()`, `bmips_prepare_cpus()`, `bmips_boot_secondary()`, `bmips_init_secondary()`, `bmips_smp_finish()`, BMIPS43xx/5000 IPI helpers, `play_dead()`, `bmips_ebase_setup()`, `bmips_cpu_setup()`, and exported `plat_smp_ops` instances `bmips43xx_smp_ops`/`bmips5000_smp_ops`.
- Configuration/platform split: `CONFIG_SMP` encloses most boot/IPI logic; `CONFIG_HOTPLUG_CPU` adds offlining and warm restart; CPU model switches (`CPU_BMIPS4350`, `4380`, `5000`, etc.) select register programming and IPI semantics.
- Dependencies/integration: plugs into generic MIPS SMP core through `plat_smp_ops`; depends heavily on BMIPS CP0/GCR registers, boot vectors in assembly, hazard helpers, cache/TLB flush routines, and `board_ebase_setup`.
- Risks: hardware sequencing is sensitive: reset vector writes, CBR/GCR register ordering, hotplug WAIT-loop wakeup, and race-prone 43xx IPIs guarded by `ipi_lock`; incorrect CPU type assumptions can hang boot.
- Study notes: this file mixes architectural SMP policy with SoC-specific reset/interrupt plumbing; the reset-vector relocation half is also relevant on some UP systems.

## `sources/bpf-next/arch/mips/kernel/smp-cps.c`
- Purpose: SMP implementation for MIPS Coherent Processing System (CPS), covering topology discovery, cluster/core/VPE boot, vector allocation, coherency setup, and hotplug/kexec shutdown.
- Important symbols: `mips_cps_build_core_entry()`, `allocate_cps_vecs()`, `setup_cps_vecs()`, `cps_smp_setup()`, `cps_prepare_cpus()`, `boot_core()`, `cps_boot_secondary()`, `cps_init_secondary()`, `cps_cleanup_dead_cpu()`, `register_cps_smp_ops()`, and static `cps_smp_ops`.
- Configuration/platform behavior: depends on presence of CM/GIC/CPC; `CONFIG_HOTPLUG_CPU` and `CONFIG_KEXEC_CORE` enable shutdown paths; `CONFIG_MIPS_MT_FPAFF` updates FPU-affinity masks; 64-bit reset-base support is probed dynamically.
- Dependencies/integration: uses CM/CPC/GCR accessors, UASM-generated BEV vectors, memblock allocation, `mips_cps_cluster_bootcfg` state, generic MIPS SMP IPI helpers, PM power-gating helpers, and Linux CPU hotplug synchronization.
- Risks: large state machine with cross-cluster power-up, coherency domains, VP selection, and async remote boot; cleanup path contains many race mitigations because re-online and sibling shutdown can overlap; resource allocation failure degrades SMP by marking CPUs absent.
- Study notes: this is the most complex MIPS SMP backend here; read it as three layers: topology discovery, reset-vector/bootstrap generation, then per-core/VPE lifecycle management.

## `sources/bpf-next/arch/mips/kernel/smp-mt.c`
- Purpose: SMP backend for classic MIPS MT/SMVP systems, mapping TCs to VPEs and booting secondaries via MT control registers.
- Important symbols: `smvp_copy_vpe_config()`, `smvp_vpe_init()`, `smvp_tc_init()`, `vsmp_smp_setup()`, `vsmp_boot_secondary()`, `vsmp_init_secondary()`, `vsmp_smp_finish()`, and exported `vsmp_smp_ops`.
- Configuration behavior: only meaningful when `cpu_has_mipsmt`; `CONFIG_MIPS_MT_FPAFF` populates the mask of CPUs with usable FP resources.
- Dependencies/integration: uses MT register accessors (`settc`, `dvpe`, `evpe`, VPE/TC config registers), generic MIPS SMP hooks, `smp_bootstrap`, and task stack/thread-info placement for SP/GP handoff.
- Risks: assumes near 1:1 TC=>VPE startup and manipulates privileged MT configuration state directly; ordering around `MVPCONTROL_VPC`, `TCSTATUS`, and `VPECONF0_VPA` is hardware-sensitive.
- Study notes: compared to CPS, this is a much more direct “configure hardware threads then release them” backend.

## `sources/bpf-next/arch/mips/kernel/smp-up.c`
- Purpose: fallback `plat_smp_ops` implementation for uniprocessor systems.
- Important symbols: `up_send_ipi_single()`, `up_send_ipi_mask()` both `panic()`, no-op setup/finish functions, `up_boot_secondary()` returning 0, and exported `up_smp_ops`.
- Dependencies/integration: satisfies the same `plat_smp_ops` interface consumed by generic `smp.c`, allowing common code to compile without real SMP support.
- Risks: any accidental IPI use on UP becomes an intentional panic; hotplug hooks return `-ENOSYS`/`BUG()`.
- Study notes: mainly structural glue; useful as the minimal contract for `plat_smp_ops`.

## `sources/bpf-next/arch/mips/kernel/smp.c`
- Purpose: architecture-generic MIPS SMP core: CPU maps, sibling/core masks, IPI allocation/sending, secondary CPU startup synchronization, TLB shootdowns, and broadcast timer helpers.
- Important symbols: `__cpu_number_map`, `__cpu_logical_map`, `cpu_sibling_map`, `cpu_core_map`, `cpu_foreign_map`, `register_smp_ops()`, `start_secondary()`, `smp_prepare_cpus()`, `__cpu_up()`, `flush_tlb_*()` family, `mips_smp_ipi_allocate()/free()`, and global `mp_ops`.
- Configuration behavior: `CONFIG_GENERIC_IRQ_IPI` adds domain-based IPI allocation and per-CPU handlers; `CONFIG_HOTPLUG_PARALLEL` changes bring-up synchronization; `CONFIG_HOTPLUG_CORE_SYNC_DEAD` and `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST` add cleanup/broadcast helpers.
- Dependencies/integration: central bridge between Linux generic SMP/cpuhotplug code and platform backends (`plat_smp_ops` from BMIPS/CPS/MT/UP); TLB invalidation paths integrate with MMID/ginv support, htw control, and local flush primitives.
- Risks: correctness depends on coherent maintenance of sibling/core/foreign masks during hotplug; TLB shootdown logic branches on MMID, `mm_users`, and executable mappings; IPI domain discovery has partial-DT fallback and will `BUG()` on inconsistent SMP setups.
- Study notes: this is the architectural control plane; platform files mostly provide boot/IPI mechanics beneath this API.

## `sources/bpf-next/arch/mips/kernel/spinlock_test.c`
- Purpose: debugfs microbenchmark measuring raw spinlock performance in single-thread and two-thread contention scenarios.
- Important symbols: `ss_get()`, `multi_other()`, `multi_get()`, `DEFINE_DEBUGFS_ATTRIBUTE(fops_ss/fops_multi)`, `struct spin_multi_state`, and `spinlock_test()` registering `spin_single` and `spin_multi`.
- Dependencies/integration: depends on `debugfs`, kthreads, `ktime_get()`, raw spinlocks, and `mips_debugfs_dir`.
- Risks: synchronization is intentionally crude and busy-waits on atomics with no scheduling/yielding; `debugfs_create_file_unsafe()` exposes test entry points without extra serialization; benchmark results are sensitive to CPU topology and preemption noise.
- Study notes: diagnostic only; not part of core locking behavior.

## `sources/bpf-next/arch/mips/kernel/spram.c`
- Purpose: probe and program instruction/data SPRAM tags on supported MIPS cores, then report configured physical address windows.
- Important symbols: `bis_c0_errctl()`, `{i,d}spram_{store,load}_tag()`, `probe_spram()`, and public `spram_config()`.
- Configuration/platform behavior: only certain CPU types enter `spram_config()`; probe logic assumes the 24K/34K/74K-style tag format documented by the local macros.
- Dependencies/integration: uses CP0 tag/errctl registers, cache ops, hazards (`ehb()`), and direct CKSEG1 memory tests for DSPRAM.
- Risks: probing rewrites SPRAM tag state and assumes Malta-specific base addresses; the tag interpretation is explicitly not universal (“4KS interpreted tags differently”), so unsupported cores could misbehave.
- Study notes: this is hardware bring-up code rather than a generic memory subsystem feature; the embedded write/read self-test for DSPRAM is notable.

## `sources/bpf-next/arch/mips/kernel/stacktrace.c`
- Purpose: save kernel stack traces for current or arbitrary tasks using either raw stack scanning or MIPS unwind helpers.
- Important symbols: `save_raw_context_stack()`, `save_context_stack()`, `save_stack_trace()`, and `save_stack_trace_tsk()`.
- Configuration behavior: with `CONFIG_KALLSYMS`, unwind-based tracing uses `unwind_stack()` and respects `raw_show_trace`; otherwise it falls back to raw stack scanning for kernel text addresses.
- Dependencies/integration: relies on task stack layout (`task_stack_page`, `THREAD_SIZE`), scheduler symbol filtering via `in_sched_functions()`, and `prepare_frametrace()` for current task snapshots.
- Risks: raw scan mode may include false positives from values that merely look like kernel text addresses; non-current task tracing depends on saved `reg29/reg31` thread state.
- Study notes: pairs conceptually with the richer register/backtrace dumping in `traps.c`, but this file is the reusable stacktrace API surface.

## `sources/bpf-next/arch/mips/kernel/sync-r4k.c`
- Purpose: synchronize per-CPU Count registers during secondary CPU bring-up by measuring and compensating counter “warps”.
- Important symbols: `check_counter_warp()`, `check_counter_sync_source()`, `synchronise_count_slave()`, global atomics `start_count/stop_count/test_runs`, and shared `sync_lock`.
- Dependencies/integration: uses CP0 Count/Compare, `mips_hpt_frequency`, SMP function calls, watchdog touching, and is invoked from the generic secondary startup path in `smp.c`.
- Risks: assumes a two-CPU handshake (`cpus = 2`) for each test, with retries limited by `NR_LOOPS`; writes directly to Count to compensate skew; random backward warps are treated as terminal failure.
- Study notes: this is calibration/diagnostic logic for hardware timer coherence, not general timekeeping.

## `sources/bpf-next/arch/mips/kernel/syscall.c`
- Purpose: MIPS-specific syscall helpers and wrappers, notably unusual `pipe`, MIPS `mmap` variants, thread-local storage setup, and `sysmips` operations.
- Important symbols: `sysm_pipe()`, `SYSCALL_DEFINE6(mips_mmap)`, `SYSCALL_DEFINE6(mips_mmap2)`, `SYSCALL_DEFINE1(set_thread_area)`, `mips_atomic_set()`, `SYSCALL_DEFINE3(sysmips)`, and `SYSCALL_DEFINE3(cachectl)`.
- ABI/ISA details: `pipe` returns fds in registers `$v0/$v1`; `mips_mmap{,2}` validate page alignment differently; `mips_atomic_set()` contains LL/SC inline assembly, WAR-specific variants, and a software fallback using global `ll_bit/ll_task`.
- Dependencies/integration: tied to syscall exit conventions (`syscall_exit` jump), CP0 userlocal support, `current_pt_regs()`, thread flags for `MIPS_FIXADE`, and syscall table entries generated from the `.tbl` files.
- Risks: `mips_atomic_set()` bypasses normal C return flow and manually edits syscall result registers; user address alignment/access checks are narrow; software LL/SC emulation depends on scheduler clearing `ll_bit`.
- Study notes: this file explains several non-generic syscall table entries in the MIPS syscall manifests, especially `sysm_pipe`, `sys_mips_mmap`, `__sys_sysmips`, and `sys_set_thread_area`.

## `sources/bpf-next/arch/mips/kernel/syscalls/Makefile`
- Purpose: generate MIPS syscall UAPI and internal header files from ABI-specific syscall tables.
- Important symbols/configuration: `uapi`/`kapi` output dirs, generator scripts `syscallhdr.sh`, local `syscallnr.sh`, `syscalltbl.sh`, per-target prefixes `sysnr_pfx_unistd_nr_*`, and targets for `unistd_*.h`, `unistd_nr_*.h`, and `syscall_table_*.h`.
- Dependencies/integration: consumes `syscall_{n32,n64,o32}.tbl`; output feeds generated asm/uapi headers under `arch/$(SRCARCH)/include/generated/...`.
- Risks: uses `$(shell mkdir -p ...)` at parse time; correctness of generated syscall-count headers depends on table sorting/filtering and on `sysnr_abis_*` provided by Kbuild context.
- Study notes: this is the build glue for the syscall manifest files below.

## `sources/bpf-next/arch/mips/kernel/syscalls/syscall_n32.tbl`
- Purpose: authoritative syscall number map for the n32 ABI, including entry-point selection and compat redirection where needed.
- Important contents: five-column format `<nr> <abi> <name> <entry> <compat entry>`; mixes native handlers (`sys_*`, `__sys_*`) with many `compat_sys_*` shims for n32 structure/time layouts.
- Integration role: consumed by the syscall header/table generators; ties user-visible syscall numbers to symbols in core kernel and MIPS arch code such as `sysm_pipe`, `sysn32_rt_sigreturn`, `__sys_sysmips`, `sys_set_thread_area`.
- Risks: numbering includes reserved gaps and sync points with generic numbering; mistakes here would silently misbind ABI entry vectors. Time64 migrations are visible in high-number entries and older time32 handlers remain present.
- Study notes: n32 is “mixed width”: many syscalls use compat entry points even though this is not the o32 table.

## `sources/bpf-next/arch/mips/kernel/syscalls/syscall_n64.tbl`
- Purpose: authoritative syscall number map for the native n64 ABI.
- Important contents: four-column format `<nr> <abi> <name> <entry point>`; overwhelmingly routes straight to native `sys_*` handlers, with MIPS-specific entries such as `sysm_pipe`, `sys_rt_sigreturn`, and `__sys_sysmips`.
- Integration role: generator input for n64 headers and tables; defines the ABI contract exposed to userspace and dispatch tables used by arch syscall entry code.
- Risks: reserved ranges are used to stay aligned with other architectures; a few entries use special ABI labels like `common` (`set_mempolicy_home_node`), so consumers must interpret table format correctly.
- Study notes: compared with n32/o32, this table is the cleanest view of the native MIPS syscall surface.

## `sources/bpf-next/arch/mips/kernel/syscalls/syscall_o32.tbl`
- Purpose: authoritative syscall map for the o32 ABI, including legacy entry points, compat handlers, and architecture-specific slots.
- Important contents: five-column format with both native and compat entry points; includes classic o32-only calls (`syscall`, `sigreturn`, `socketcall`, old IPC numbering) plus newer time64 additions.
- Integration role: drives generated o32 syscall headers/tables and explains why many MIPS syscall handlers have o32-specific wrapper names like `sys32_sigreturn`, `sys_32_sigaction`, `sys_32_pread`, etc.
- Risks: this is the densest table, mixing obsolete placeholders, reserved numbers, compat fallbacks, and arch-specific IPC/syscall blocks at 393-402. It is easy to break ABI compatibility by renumbering or mislabeling compat entries.
- Study notes: if researching MIPS ABI history, this table is the most informative because it preserves old conventions alongside modern additions.

## `sources/bpf-next/arch/mips/kernel/syscalls/syscallnr.sh`
- Purpose: generate a header containing only `__NR_<PREFIX>_Linux_syscalls`, ie the total syscall count for a filtered ABI set.
- Important symbols/logic: parses input args `in/out/abis/prefix`, derives a file guard from output name, filters table lines with `grep -E`, sorts numerically, walks the final syscall number to compute `nxt=nr+1`, and writes a small C header.
- Dependencies/integration: invoked by the Makefile’s `cmd_sysnr`; depends on table format consistency and shell tools (`grep`, `sort`, `basename`, `sed`, `tr`).
- Risks: assumes sorted numeric syscall numbering with no nonterminal holes relevant to counting; only the highest matching number matters, not the actual number of assigned syscalls.
- Study notes: despite its name, it does not emit per-syscall macros, only the count macro.

## `sources/bpf-next/arch/mips/kernel/sysrq.c`
- Purpose: register a MIPS SysRq action to dump TLB state across CPUs.
- Important symbols: `sysrq_tlbdump_single()`, SMP workqueue wrapper `sysrq_tlbdump_othercpus()`, `sysrq_handle_tlbdump()`, `sysrq_tlbdump_op`, and init hook `mips_sysrq_init()`.
- Dependencies/integration: uses `dump_tlb_regs()`, `dump_tlb_all()`, `smp_call_function()`, `schedule_work()`, and `register_sysrq_key('x', ...)`.
- Risks: output serialization relies on `show_lock`; on SMP the initiating CPU dumps locally and schedules a work item to request dumps from others asynchronously, so output timing is not strictly atomic system-wide.
- Study notes: small but useful debug hook for TLB diagnostics.

## `sources/bpf-next/arch/mips/kernel/time.c`
- Purpose: common MIPS time initialization plus CPU-frequency notifier logic to rescale delay calibration values.
- Important symbols: per-CPU/global LPJ reference storage, `cpufreq_callback()`, `cpufreq_notifier`, exported `rtc_lock`, `perf_irq`, `mips_hpt_frequency`, `cpu_has_mfc0_count_bug()`, and `time_init()`.
- Configuration behavior: `CONFIG_CPU_FREQ` adds the notifier path; `time_init()` chooses whether the R4K Count register is safe as a clocksource based on `mips_clockevent_init()` and a CPU-specific count-read erratum check.
- Dependencies/integration: sits between platform `plat_time_init()`, clockevent/clocksource setup, cpufreq transitions, and exported timing symbols used elsewhere.
- Risks: LPJ scaling assumes frequency-change notifications are correct and that old frequency is stable as a reference; the count-register bug heuristic is CPU-type based and deliberately conservative.
- Study notes: `mips_hpt_frequency` is central to timer and counter-sync code elsewhere in this manifest.

## `sources/bpf-next/arch/mips/kernel/topology.c`
- Purpose: register per-CPU topology devices for all present CPUs.
- Important symbols: `DEFINE_PER_CPU(struct cpu, cpu_devices)`, `topology_init()`, and `subsys_initcall(topology_init)`.
- Dependencies/integration: iterates `for_each_present_cpu`, sets `cpu.hotpluggable`, and calls generic `register_cpu()`.
- Risks: minimal; failures are logged but not fatal.
- Study notes: thin wrapper around generic CPU device registration, with the convention that CPU0 is not hotpluggable.

## `sources/bpf-next/arch/mips/kernel/traps.c`
- Purpose: main MIPS exception/trap subsystem, covering vector installation, register dumps, reserved-instruction emulation, FPU/MSA fault handling, bus/cache/parity errors, watchpoints, NMI/EJTAG, and per-CPU trap setup.
- Important symbols: reporting helpers (`show_*`, `die()`, `show_registers()`), emulators (`simulate_llsc`, `simulate_rdhwr_*`, `simulate_sync`, `simulate_fp`, `simulate_loongson3_cpucfg`), handlers (`do_be`, `do_ri`, `do_cpu`, `do_fpe`, `do_msa`, `do_bp`, `do_tr`, `do_watch`, `do_mcheck`, `do_reserved`), vector installers (`set_except_vector`, `set_vi_handler`, `set_handler`, `trap_init`, `per_cpu_trap_init`), and board hooks like `board_be_init`, `board_ebase_setup`.
- Configuration/platform behavior: extensive gating by FP/MSA support, microMIPS, VEIC/VINT/DIVEC, Loongson emulation, parity options, CPU PM restore, and ISA revision features. `trap_init()` assembles the runtime exception table based on available CPU features.
- Dependencies/integration: sits at the center of low-level exception entry assembly, MM/TLB setup, notifier chains (`cu2_chain`, `nmi_chain`), perf emulation-fault accounting, FPU emulator, SMP/CPU IDs, and board-specific vector/custom-error handlers.
- Risks: highest-complexity file in this set. It mixes architectural emulation, fatal exception policy, vector memory patching, and hardware errata workarounds. Small mistakes can crash before console or scheduler are reliable. Several paths intentionally jump between user/kernel fault models and must restore EPC/RA carefully.
- Study notes: read in layers: diagnostics/reporting, instruction emulation, individual exception handlers, then boot-time vector setup. It is the key file for understanding how MIPS Linux turns raw exception causes into signals, emulation, or panics.
