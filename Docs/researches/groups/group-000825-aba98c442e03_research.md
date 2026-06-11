## `sources/bpf-next/arch/powerpc/kernel/signal_32.c`
- Purpose: 32-bit PowerPC signal delivery/return path, including 32-bit tasks on PPC64 compat. Builds legacy `sigframe` and realtime `rt_sigframe`, saves/restores GPR/FPR/Altivec/VSX/SPE/TM state, and implements `sigreturn`, `rt_sigreturn`, `swapcontext`, and `debug_setcontext`.
- Important symbols/config: `struct sigframe`, `struct rt_sigframe`, `get_min_sigframe_size_32()`, `handle_signal32()`, `handle_rt_signal32()`, `restore_user_regs()`, `restore_tm_user_regs()`, `do_setcontext()`. Many paths are split by `CONFIG_PPC64`, `CONFIG_VSX`, `CONFIG_ALTIVEC`, `CONFIG_SPE`, `CONFIG_PPC_TRANSACTIONAL_MEM`.
- Dependencies: relies on `signal.h` helpers like `get_sigframe()`/`signal_fault()`, low-level register save helpers (`unsafe_copy_*`, `flush_*_to_thread`, `load_*_state`), VDSO trampoline symbols, and thread state fields in `current->thread`.
- Integration role: this is the architecture ABI boundary for user signal frames and ucontext on 32-bit PPC; syscall table entries in `syscall.tbl` route `sigreturn`, `rt_sigreturn`, `swapcontext`, and `debug_setcontext` here.
- Risks: user-controlled frame parsing is complex; partial-copy failure after register mutation can force SIGSEGV; TM restore forbids page-faulting accesses after TS bits are set; compat/ucontext size checks around VSX are ABI-sensitive.
- Study notes: track the two save/restore layers separately: plain signal state vs TM checkpoint/speculative state. The code uses `unsafe_*` uaccess windows heavily, so error labels are part of the control flow design.

## `sources/bpf-next/arch/powerpc/kernel/signal_64.c`
- Purpose: native 64-bit PPC signal delivery and `rt_sigreturn`, plus `swapcontext`, with support for Altivec/VSX and optional transactional memory.
- Important symbols/config: `struct rt_sigframe`, `unsafe_setup_sigcontext()`, `setup_tm_sigcontexts()`, `__unsafe_restore_sigcontext()`, `restore_tm_sigcontexts()`, `handle_rt_signal64()`, `setup_trampoline()`, `SYSCALL_DEFINE0(rt_sigreturn)`, `SYSCALL_DEFINE3(swapcontext)`. `UCONTEXTSIZEWITHOUTVSX` enforces older ucontext ABI compatibility.
- Dependencies: depends on `asm/sigcontext.h`, `asm/ucontext.h`, VDSO `sigtramp_rt64`, text/user-copy helpers, TM helpers (`tm_recheckpoint`, `tm_reclaim_current`), and function descriptor handling for ELFv1 vs ELFv2 signal handlers.
- Integration role: native 64-bit signal ABI implementation. It sets up user-visible `ucontext` and optional linked transactional `ucontext`, and restores task/thread register state on return.
- Risks: TM restore is particularly delicate because page faults after setting `MSR[TS]` are unsafe; handler entry setup differs by ABI (`is_elf2_task()` vs function descriptor), so wrong assumptions break userspace; signal frame layout must remain ABI-stable.
- Study notes: compare with `signal_32.c` to see the same concepts with different frame formats. `setup_trampoline()` is the fallback when no VDSO trampoline exists.

## `sources/bpf-next/arch/powerpc/kernel/smp-tbsync.c`
- Purpose: software synchronization of timebase registers across CPUs when firmware/platform does not guarantee them.
- Important symbols/config: shared `tbsync` struct, `smp_generic_take_timebase()`, `smp_generic_give_timebase()`, `start_contest()`, `enter_contest()`, `NUM_ITER`.
- Dependencies: `get_tb()`, `set_tb()`, IRQ disable/restore, barriers (`rmb/wmb/mb`), SMP secondary CPU bring-up hooks from `smp_ops`.
- Integration role: `smp.c` can call platform `give_timebase`/`take_timebase`; these generic helpers provide that mechanism via a handshake contest to estimate the correct write offset.
- Risks: tight busy-wait loops with interrupts off; correctness depends on memory ordering and hardware timebase behavior; no explicit allocation failure handling after `kzalloc_obj(*tbsync)`.
- Study notes: the “contest” measures whether the remote CPU is ahead/behind after `set_tb()`, then binary-searches the offset. This is low-level calibration code, not a runtime clock discipline.

## `sources/bpf-next/arch/powerpc/kernel/smp.c`
- Purpose: core PowerPC SMP implementation: CPU bring-up/offline, IPI delivery/demux, topology mask construction, NMI IPI flow, and scheduler topology export.
- Important symbols/config: `smp_ops`, `cpu_callin_map`, per-CPU masks (`cpu_sibling_map`, `cpu_l2_cache_map`, `cpu_core_map`, `cpu_coregroup_map`, `cpu_smallcore_map`), `__cpu_up()`, `start_secondary()`, `build_sched_topology()`, `smp_send_nmi_ipi()`, `parse_thread_groups()`. Heavy feature gating via `CONFIG_PPC64`, `CONFIG_HOTPLUG_CPU`, `CONFIG_NMI_IPI`, `CONFIG_PPC_SMP_MUXED_IPI`, `CONFIG_SCHED_SMT`.
- Dependencies: platform hooks in `smp_ops`, device tree CPU/cache/topology properties, PACA on PPC64, generic scheduler/IPI helpers, KVM/XICS special cases, and per-CPU NUMA/cache infrastructure.
- Integration role: central arch SMP glue between firmware/platform CPU control and Linux scheduler/interrupt/hotplug subsystems. Topology masks built here feed scheduler domains and sysfs-visible CPU relationships.
- Risks: many invariants are cross-file and runtime-sensitive: bring-up ordering, `cpu_callin_map` timeouts, hotplug state transitions, cache/coregroup topology correctness, and NMI IPI timeout recovery. Parsing `ibm,thread-groups` trusts property shape more than it validates bounds.
- Study notes: split reading into three areas: IPI handling, topology construction, and lifecycle (`smp_prepare_cpus`/`__cpu_up`/`start_secondary`/hotplug paths). Big-core support is encoded as “small core” thread-group masks layered on top of sibling masks.

## `sources/bpf-next/arch/powerpc/kernel/stacktrace.c`
- Purpose: arch stack walking and reliable-stack validation for PowerPC, plus cross-CPU NMI backtrace triggering on supported 64-bit systems.
- Important symbols/config: `arch_stack_walk()`, `arch_stack_walk_reliable()`, `arch_trigger_cpumask_backtrace()`, `handle_backtrace_ipi()`, `raise_backtrace_ipi()`.
- Dependencies: `validate_sp()`, task stack layout constants (`STACK_FRAME_*`), `ftrace_graph_ret_addr()`, `arch_rethook_trampoline`, PACA accessors, and `smp_send_safe_nmi_ipi()` when `CONFIG_PPC_BOOK3S_64 && CONFIG_NMI_IPI`.
- Integration role: provides the architecture implementation behind generic stacktrace/reporting code, and the reliable variant used where unwinder guarantees matter.
- Risks: “reliable” walking rejects exception frames, odd SP alignment, invalid backlinks, non-kernel text LRs, and rethook frames; if stack metadata conventions change, this code can silently misclassify traces.
- Study notes: the reliable walker is conservative by design. The NMI backtrace path falls back to inspecting `paca->saved_r1` if a CPU does not respond.

## `sources/bpf-next/arch/powerpc/kernel/static_call.c`
- Purpose: runtime patching backend for PowerPC `static_call`.
- Important symbols/config: `arch_static_call_transform()`, `PPC_SCT_RET0`, `PPC_SCT_DATA`, `__static_call_return0`, `patch_instruction()`, `patch_branch()`, `patch_ulong()`, `text_mutex`.
- Dependencies: PowerPC text patching primitives from `asm/text-patching.h`, branch-range checks (`is_offset_in_branch_range()`), and the generic static call tramp/site contract.
- Integration role: converts static-call sites/trampolines between nop/branch/blr/li-0 forms depending on whether the target is absent, `return0`, directly reachable, or requires an out-of-line trampoline.
- Risks: wrong branch reachability or patch sequence would corrupt executable text; failures are treated as fatal via `panic()`, reflecting how fundamental this mechanism is.
- Study notes: there are three transform cases: call site only, trampoline only, or both. Tail calls patch to plain branches/`blr`; non-tail calls patch linked branches or `li r3,0` for `return0`.

## `sources/bpf-next/arch/powerpc/kernel/suspend.c`
- Purpose: minimal suspend helper for marking “nosave” PFNs.
- Important symbols/config: `pfn_is_nosave()`, linker symbols `__nosave_begin`/`__nosave_end`.
- Dependencies: page/section macros (`__pa`, `PAGE_SHIFT`, `PAGE_ALIGN`).
- Integration role: power management code consults this to avoid saving pages in the `.nosave` section across suspend/hibernate.
- Risks: correctness is entirely tied to linker section placement.
- Study notes: simple but ABI-relevant to hibernation image composition.

## `sources/bpf-next/arch/powerpc/kernel/switch.S`
- Purpose: low-level task context switch routine for PPC32/PPC64, including optional branch-cache flushing, stream cancellation, PACA/current updates, and hash-SLB stack pinning.
- Important symbols/config: `_switch`, `do_switch_32`, `do_switch_64`, `flush_branch_caches`, `pin_stack_slb`, `STOP_STREAMS`, `FLUSH_COUNT_CACHE`. Controlled by `CONFIG_PPC_BOOK3S_64`, `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_STACKPROTECTOR`.
- Dependencies: stack/frame offsets from asm headers, PACA layout, MMU feature fixups, KUAP checks, and scheduler assumptions about switch ordering/barriers.
- Integration role: architecture core context switch implementation called by the scheduler. Saves callee-saved state to the outgoing kernel stack and restores it from the incoming one.
- Risks: extremely sensitive to calling convention, stack layout, PACA offsets, and MMU mode. The comments document SMP/MMIO ordering assumptions that must stay aligned with scheduler barriers.
- Study notes: PPC64 path does substantially more than PPC32: PACA current/canary setup, branch cache flushing, explicit stream stop, and optional stack SLB bolting.

## `sources/bpf-next/arch/powerpc/kernel/swsusp.c`
- Purpose: common hibernation save/restore helpers shared by 32- and 64-bit code.
- Important symbols/config: `save_processor_state()`, `restore_processor_state()`.
- Dependencies: `flush_all_to_thread()`, `hard_irq_disable()`, `switch_mmu_context()` on PPC32.
- Integration role: C-level wrapper around arch-specific suspend assembly; ensures special register/thread state is flushed before snapshotting and MMU context is re-established on PPC32 restore.
- Risks: intentionally minimal, so missing register classes must be handled elsewhere in arch-specific suspend assembly.
- Study notes: this file is the glue, not the full hibernation implementation.

## `sources/bpf-next/arch/powerpc/kernel/swsusp_32.S`
- Purpose: 32-bit Book3S hibernation suspend/resume assembly path.
- Important symbols/config: `swsusp_arch_suspend`, `swsusp_arch_resume`, `swsusp_save_area`, `turn_on_mmu`, save-area offsets `SL_*`.
- Dependencies: `swsusp_save`, restore page list symbols (`restore_pblist`, `pbe_*`), BAT/TB/MSR/SDR1 SPR access, cache/TLB management instructions.
- Integration role: captures enough CPU state to survive hibernation image creation, then during resume copies image pages back and reconstructs MMU/timebase/register state before returning to C.
- Risks: heavy assumptions about mapping identity, BAT coverage, and old/new kernel equivalence are documented in comments. Large blocks of BAT restore are compiled out with `#if 0`, so behavior depends on remaining MMU assumptions.
- Study notes: the resume path temporarily runs with translation effectively constrained, copies memory page-by-page, then re-enables MMU with restored state via `rfi`.

## `sources/bpf-next/arch/powerpc/kernel/swsusp_64.c`
- Purpose: tiny 64-bit post-copyback helper for hibernation restore.
- Important symbols/config: `do_after_copyback()`.
- Dependencies: `iommu_restore()`, watchdog touch, full memory barrier.
- Integration role: called from 64-bit assembly resume after the memory image has been copied back, to restore IOMMU state and avoid softlockup false positives.
- Risks: small but ordering-sensitive; the barrier implies later code depends on restored memory/IOMMU state being globally visible.
- Study notes: this exists so the assembly restore path can defer some complex platform work to C.

## `sources/bpf-next/arch/powerpc/kernel/swsusp_85xx.S`
- Purpose: BookE/FSL e500-style hibernation suspend/resume assembly.
- Important symbols/config: `swsusp_arch_suspend`, `swsusp_arch_resume`, save-area offsets `SL_*`, SPRG/TCR/TB save-restore.
- Dependencies: `swsusp_save`, `restore_pblist`, `flush_dcache_L1`, `flush_instruction_cache`, `_tlbil_all`, BookE timer/TLB SPRs.
- Integration role: architecture-specific hibernation path for 85xx-class systems with a different MMU/SPR model from classic Book3S.
- Risks: page copyback is simplistic and assumes the runtime environment is stable enough to execute with current mappings until TLB invalidation; restore correctness depends on exact SPR ordering.
- Study notes: compare with `swsusp_32.S`; this variant swaps SDR1/BAT handling for BookE TCR/SPRG/TLB flows.

## `sources/bpf-next/arch/powerpc/kernel/swsusp_asm64.S`
- Purpose: 64-bit hibernation suspend/resume assembly for both Book3S_64 and non-Book3S PPC64 variants.
- Important symbols/config: `swsusp_arch_suspend`, `swsusp_arch_resume`, `swsusp_save_area`, `SAVE_*`/`RESTORE_*` macros, offsets `SL_*`. Feature-gated handling for `CONFIG_PPC_BOOK3S_64`, firmware LPAR, and non-Book3S TCR/SPRG1.
- Dependencies: `swsusp_save`, `restore_pblist`, `do_after_copyback`, `slb_flush_and_restore_bolted`, cache flush/TLB ops, feature fixup macros.
- Integration role: preserves CPU execution state, restores memory image page-by-page, reconstitutes TB/MSR/SLB/TCR state, then returns into resumed kernel execution.
- Risks: assembly has to preserve enough state while executing partially on the old/restored image; PPC64 Book3S path mixes cache flush, TLB invalidation, and later SLB restoration, so ordering bugs would be catastrophic.
- Study notes: the split between assembly restore and C `do_after_copyback()` is deliberate. The same source supports multiple PPC64 MMU/firmware environments through feature sections.

## `sources/bpf-next/arch/powerpc/kernel/sys_ppc32.c`
- Purpose: implements 32-bit PowerPC syscall entry points whose 64-bit arguments are packed in PPC-specific register pair layouts.
- Important symbols/config: `ppc_pread64`, `ppc_pwrite64`, `ppc_readahead`, `ppc_truncate64`, `ppc_ftruncate64`, `ppc32_fadvise64`, `ppc_sync_file_range2`, and PPC32-only `ppc_fallocate`. `PPC32_SYSCALL_DEFINE*` maps to compat or native macros depending on build.
- Dependencies: generic `ksys_*` helpers plus `merge_64()` to reconstruct split high/low halves.
- Integration role: syscall table entries in `syscall.tbl` use these wrappers for ABI compatibility where generic compat wrappers cannot express PPC register pairing rules.
- Risks: the dummy `reg4`/`reg6` placeholders show ABI padding requirements; removing or reordering them would break userspace.
- Study notes: this file is specifically about calling convention quirks, not syscall semantics.

## `sources/bpf-next/arch/powerpc/kernel/syscall.c`
- Purpose: main PowerPC syscall exception handler from trap entry to dispatch.
- Important symbols/config: `system_call_exception()`. Handles KUAP/KUEP setup, context tracking, random kernel stack offset, TM abort-on-syscall semantics, syscall tracing, compat/native dispatch, and unsupported `scv` handling.
- Dependencies: trap/interrupt helpers, `sys_call_table`/`compat_sys_call_table`, thread flags, TM helpers, KUAP/PKEY SPR manipulation, and generic tracing/seccomp entry helpers.
- Integration role: central runtime dispatcher between low-level exception entry code and per-syscall handlers.
- Risks: security-critical state transitions happen here: user/kernel protection keys, irq state reconciliation, speculative barriers, and compat argument truncation. TM special-casing must stay aligned with return-path behavior.
- Study notes: read it as phases: reconcile entry state, sanitize/protect kernel, optionally trace/filter, then choose compat vs native call ABI.

## `sources/bpf-next/arch/powerpc/kernel/syscalls.c`
- Purpose: miscellaneous PowerPC-specific syscalls and wrappers with nonstandard ABI or arch behavior.
- Important symbols/config: `do_mmap2()`, `SYSCALL_DEFINE6(mmap2)`, compat `mmap2`, `SYSCALL_DEFINE6(mmap)`, `ppc64_personality`, `ppc_fadvise64_64`, `switch_endian`.
- Dependencies: `arch_validate_prot()`, `ksys_mmap_pgoff()`, `ksys_personality()`, current thread regs/flags.
- Integration role: supplements generic syscalls with PPC ABI rules such as page-shifted offsets for `mmap2`, Linux32 personality preservation on PPC64, and runtime endian switching.
- Risks: `switch_endian` toggles `MSR_LE` and forces `_TIF_RESTOREALL`; incorrect return-path handling would corrupt userspace state. `do_mmap2()` enforces alignment based on shift, which is ABI-visible.
- Study notes: `ppc64_personality` intentionally maps `PER_LINUX32` results back to a 64-bit visible `PER_LINUX` personality encoding for compat behavior.

## `sources/bpf-next/arch/powerpc/kernel/syscalls/Makefile`
- Purpose: generates architecture syscall number headers and syscall table include files from `syscall.tbl`.
- Important symbols/config: targets for `unistd_32.h`, `unistd_64.h`, `syscall_table_32.h`, `syscall_table_64.h`, `syscall_table_spu.h`; scripts `syscallhdr.sh` and `syscalltbl.sh`; ABI selectors like `common,nospu,32`.
- Dependencies: Kbuild `if_changed`, generated include directories under `arch/$(SRCARCH)/include/generated/{asm,uapi/asm}`, and the syscall metadata file.
- Integration role: build-time source of truth transformation from the declarative syscall table into headers consumed by `systbl.c` and userspace UAPI includes.
- Risks: ABI tags in rules must match `syscall.tbl`; generation happens via `$(shell mkdir -p ...)`, so build environment assumptions matter.
- Study notes: this file explains how one table feeds both kernel dispatch arrays and exported syscall-number headers.

## `sources/bpf-next/arch/powerpc/kernel/syscalls/syscall.tbl`
- Purpose: declarative syscall number/ABI mapping table for PowerPC.
- Important symbols/config: columns are `<number> <abi> <name> <entry point> <compat entry point>`. ABI tags include `common`, `nospu`, `spu`, `32`, `64`.
- Dependencies: consumed by `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`, then compiled via generated headers into `systbl.c` and exported unistd headers.
- Integration role: single source of truth for native/compat/SPU syscall numbering and handler selection, including PPC-specific entries like `sys_ppc_*`, `swapcontext`, `switch_endian`, and `sys_debug_setcontext`.
- Risks: renumbering or tag mistakes are ABI breaks. Some entries intentionally differ by ABI or are `sys_ni_syscall`; these distinctions matter for compat and legacy interfaces.
- Study notes: useful for tracing where a userspace number ends up. This table also shows which PPC oddities are architecture-private rather than generic Linux syscalls.

## `sources/bpf-next/arch/powerpc/kernel/sysfs.c`
- Purpose: creates PowerPC CPU sysfs attributes for topology, PMU/SPR controls, DSCR defaults, pseries idle PURR/SPURR, e500 power-management knobs, and CPU hotplug-visible files.
- Important symbols/config: macro-generated `show_*/store_*` SPR helpers, `ppc_enable_pmcs()`, `register_cpu_online()`, `unregister_cpu_online()`, `cpu_add_dev_attr[_group]()`, `topology_init()`, `dev_attr_physical_id`, DSCR handling, and optional `svm` root file. Many paths depend on `CONFIG_PPC64`, `CONFIG_PMU_SYSFS`, `CONFIG_PPC_E500`, `CONFIG_PPC_PSERIES`, `CONFIG_PPC_SVM`.
- Dependencies: per-CPU `struct cpu`, `smp_call_function_single()`, firmware and CPU feature checks, PACA DSCR state, PMU enable callback, cacheinfo hooks, cpuhp state registration.
- Integration role: userspace observability/control surface for many arch CPU features; hotplug online/offline callbacks add/remove per-CPU files dynamically.
- Risks: sysfs stores write SPRs on remote CPUs synchronously, so malformed values can directly perturb hardware state. Attribute exposure is highly feature-conditional; wrong gating could expose unsupported registers.
- Study notes: the macro layer is worth understanding first. DSCR handling is notable because it maintains both a global default and per-CPU PACA defaults, with inheritance interaction for current threads.

## `sources/bpf-next/arch/powerpc/kernel/systbl.c`
- Purpose: builds the actual syscall dispatch arrays from generated headers.
- Important symbols/config: `sys_call_table[]`, optional `compat_sys_call_table[]`, `__SYSCALL` macro coercion, `CONFIG_ARCH_HAS_SYSCALL_WRAPPER`, `CONFIG_COMPAT`.
- Dependencies: generated `<asm/syscall_table_32.h>` / `<asm/syscall_table_64.h>` from the Makefile and `syscall.tbl`, plus `syscall_fn` typedef from `asm/syscalls.h`.
- Integration role: this is the table consumed by `system_call_exception()` for native and compat dispatch.
- Risks: the non-wrapper path intentionally casts arbitrary handler signatures to a common type via `(void *)`; this relies on the surrounding calling convention being correct.
- Study notes: this file is tiny because almost all policy lives in the generated headers and the syscall exception dispatcher.

## `sources/bpf-next/arch/powerpc/kernel/tau_6xx.c`
- Purpose: thermal assist unit management for CPUs with TAU support, tracking a temperature window and adjusting thresholds over time.
- Important symbols/config: per-CPU `tau[]`, `set_thresholds()`, `TAUupdate()`, optional interrupt handler `TAUException`, `tau_timeout()`, workqueue loop `tau_work_func()`, `TAU_init()`, and exported readers `cpu_temp_both()`, `cpu_temp()`, `tau_interrupts()`. Tunables are compile-time constants like `step_size`, `window_expand`, `shrink_timer`, `min_window`.
- Dependencies: THRM SPRs, CPU feature/platform checks (`CPU_FTR_TAU`, `cur_cpu_spec->platform`), per-CPU execution via `on_each_cpu()`, ordered workqueue.
- Integration role: background thermal monitoring/threshold maintenance for older PPC parts, using either interrupts or polling-style workqueue updates.
- Risks: global behavior is heuristic; constants are hard-coded and comments explicitly call out TODOs/calibration gaps. The workqueue requeues itself forever once initialized.
- Study notes: the code does not report an actual calibrated temperature sensor reading; it manages an adaptive threshold window and exposes midpoint/window bounds.

## `sources/bpf-next/arch/powerpc/kernel/time.c`
- Purpose: central PowerPC timekeeping implementation: timebase clocksource, decrementer clockevents, delay loops, persistent clock glue, virtual CPU accounting, suspend IRQ handling, and frequency calibration.
- Important symbols/config: `clocksource_timebase`, `decrementer_clockevent`, per-CPU `decrementers_next_tb`, `timer_interrupt()`, `arch_irq_work_raise()`, `secondary_cpu_time_init()`, `time_init()`, `tb_to_ns()`, `sched_clock()`, `running_clock()`, `generic_calibrate_decr()`, `set_decrementer_max()`. Major feature splits include `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, `CONFIG_IRQ_WORK`, `CONFIG_KVM_BOOK3S_HV_POSSIBLE`, `CONFIG_SUSPEND`, `CONFIG_RTC_DRV_GENERIC`.
- Dependencies: `get_tb()/set_dec()`, platform callbacks in `ppc_md`, firmware/device-tree frequency properties, VDSO shared data, clocksource/clockevent core, RTC helpers, and SPLPAR/PURR/SPURR facilities.
- Integration role: this is the architecture time core used by scheduler clock, delays, timer interrupts, CPU accounting, and suspend/resume flows. Secondary CPU init in `smp.c` calls back here.
- Risks: many correctness assumptions are documented: synchronized timebases on SMP, active decrementer width detection, irq-work delivery via decrementer, and TB failure mode (`tb_invalid`). Miscalibration affects nearly every timing subsystem.
- Study notes: read it in layers: hardware frequency discovery, conversion math (`div128_by_32`, `tb_to_ns_scale`), interrupt delivery, then accounting. The decrementer logic doubles as both clockevent device and irq-work kick mechanism.
