## `sources/bpf-next/arch/mips/kernel/perf_event_mipsxx.c`
Purpose: MIPS PMU driver backing `perf_event` for multiple CPU families (24K/34K/74K/proAptiv/P5600/I6x00/Loongson/Octeon/BMIPS5000), including counter allocation, event encoding, IRQ handling, and PMU registration.

Important symbols/configuration: `struct mips_pmu mipspmu`, per-CPU `cpu_hw_events`, `mips_perf_event`, `mipspmu_event_init/add/del/start/stop/read`, `mipsxx_pmu_map_raw_event`, many CPU-specific general/cache event maps, `init_hw_perf_events()` via `early_initcall`. Behavior is heavily gated by `CONFIG_MIPS_MT_SMP`, `CONFIG_MIPS_PERF_SHARED_TC_COUNTERS`, `CONFIG_CPU_BMIPS5000`, CPU type, and Loongson PMU subtype detection.

Dependencies/integration: Tied to CP0 perf counter/control accessors, Linux perf core (`struct pmu`, `perf_event_update_userpage`, overflow delivery), SMP/VPE topology helpers, timer-shared IRQ fallback via `perf_irq`, and platform IRQ definitions.

Risks: Raw-event handling uses global mutable `raw_event` guarded by `raw_event_mutex`; counter allocation is greedy and can fail for compatible-but-constrained mixed events; shared-TC counter locking/pausing is subtle; Loongson type-specific bit layouts and 48-bit counter special cases are easy regression points; IRQ sharing with timer path is delicate.

Study notes: Track the lifecycle `event_init -> __hw_perf_event_init -> add -> start -> IRQ overflow -> stop/del`. The core abstraction is `hwc->event_base` encoding range/counter mask/event id, then CPU-specific maps/raw decoders feed that encoding.

## `sources/bpf-next/arch/mips/kernel/perf_regs.c`
Purpose: Exposes MIPS register sampling support for perf user/kernel register capture.

Important symbols/configuration: `perf_reg_abi`, `perf_reg_validate`, `perf_reg_value`, `perf_get_regs_user`. `CONFIG_32BIT` vs 64-bit decides ABI selection, with `TIF_32BIT_REGS` used on 64-bit kernels.

Dependencies/integration: Uses `struct pt_regs`, perf register enum constants (`PERF_REG_MIPS_*`), and current task register frame via `task_pt_regs(current)`.

Risks: Only a subset of GPRs plus PC is exposed; invalid indices only warn and return 0. Sign-extension is intentional for 32-bit values returned as `u64`.

Study notes: Small file, but ABI distinction matters for mixed 32/64-bit user processes.

## `sources/bpf-next/arch/mips/kernel/pm-cps.c`
Purpose: Implements CPS non-coherent idle / clock-gated / power-gated state entry for MIPS CPS systems, including runtime generation of entry code with `uasm`.

Important symbols/configuration: `cps_pm_enter_state`, `cps_gen_entry_code`, `cps_gen_cache_routine`, `cps_gen_flush_fsb`, per-CPU `nc_asm_enter`, `ready_count`, `pm_barrier`, `cps_cpu_state`, and `state_support`. `arch_initcall(cps_pm_init)` sets supported states.

Dependencies/integration: Depends on CM/CPC presence, CPS SMP boot config tables, non-coherent mappings (`kmap_noncoherent`), `cpu_coherent_mask`, CPU PM restore entry, and `uasm` instruction emission helpers. Uses cpuhotplug to generate per-core entry stubs when CPUs come online.

Risks: Generated assembly is stateful and architecture-revision-sensitive; coupled VPE coordination is barrier-heavy and failure-prone; power-gated path hard-hangs on unexpected return; cache/FSB workaround logic is CPU-revision specific.

Study notes: The central design choice is generating non-coherent transition code at runtime so no compiler-emitted stray memory accesses can break the coherence transition window.

## `sources/bpf-next/arch/mips/kernel/pm.c`
Purpose: CPU PM notifier that preserves/restores generic CPU execution state across power transitions.

Important symbols/configuration: `mips_cpu_save`, `mips_cpu_restore`, `mips_pm_notifier`, global `mips_static_suspend_state`, `arch_initcall(mips_pm_init)`.

Dependencies/integration: Hooks Linux `cpu_pm` notifier chain; touches FPU, DSP, ASID, UserLocal, and watch registers.

Risks: Restore path assumes current thread/mm state is valid after PM transition; missing restore of any arch state here would affect all low-power flows that rely on generic CPU PM.

Study notes: This is the generic per-CPU context side; `pm-cps.c` handles deeper CPS platform sequencing.

## `sources/bpf-next/arch/mips/kernel/probes-common.h`
Purpose: Shared helpers for instruction-decoding logic used by MIPS probe facilities.

Important symbols/configuration: Declaration of `__insn_is_compact_branch`, inline `__insn_has_delay_slot()` with opcode/function decoding. Includes Octeon-specific alternate encodings under `CONFIG_CPU_CAVIUM_OCTEON`.

Dependencies/integration: Uses `union mips_instruction` layouts from `asm/inst.h`; likely consumed by kprobes/uprobes logic elsewhere.

Risks: Instruction decode tables are architecture-encoding sensitive; compact-branch handling is split between declaration and this inline helper, so callers need both concepts straight.

Study notes: Delay-slot classification is explicit and opcode-driven; good reference when understanding probe safety on classic MIPS control flow.

## `sources/bpf-next/arch/mips/kernel/proc.c`
Purpose: Implements `/proc/cpuinfo` output for MIPS and a notifier chain for platform-specific extensions.

Important symbols/configuration: `show_cpuinfo`, `cpuinfo_op`, `register_proc_cpuinfo_notifier`, `proc_cpuinfo_notifier_call_chain`, globals `vced_count/vcei_count`.

Dependencies/integration: Reads from `cpu_data[]`, many `cpu_has_*` feature flags, SMP online state, machine name/system type hooks, and raw notifier chain callbacks.

Risks: Output is feature-flag dense and manually formatted; notifier callbacks can append platform data without locking beyond boot-time assumptions. Formatting paths with dynamic `sprintf`/`seq_printf` are easy to disturb.

Study notes: Good map of exposed CPU capability bits and how `cpu_data` fields surface to user space.

## `sources/bpf-next/arch/mips/kernel/process.c`
Purpose: Core MIPS task/thread/process support: thread start/copy/exit, stack unwinding, wchan lookup, stack-top calculation, remote backtraces, and per-process FP mode control.

Important symbols/configuration: `start_thread`, `arch_dup_task_struct`, `copy_thread`, `get_frame_info`, `unwind_stack_by_address`, `__get_wchan`, `mips_stack_top`, `mips_set_process_fp_mode`, `mips_dump_regs32/64`. `frame_info_init` analyzes `schedule()` prologue at boot.

Dependencies/integration: Uses pt_regs/thread_struct layout, FPU/MSA/DSP save helpers, kallsyms, IRQ stacks, scheduler symbols, `work_on_cpu`, and thread flags such as `TIF_32BIT_FPREGS`, `TIF_HYBRID_FPREGS`, `TIF_MSA_CTX_LIVE`.

Risks: Prologue-analysis unwinder is heuristic and ISA/microMIPS sensitive; wrong frame parsing breaks backtraces and `wchan`. FP mode switching spans all threads in a process and relies on forced context switches for correctness.

Study notes: The unwinder logic (`is_sp_move_ins`, `is_ra_save_ins`, `get_frame_info`) is the densest part; it reverse-engineers prologues rather than using unwind metadata.

## `sources/bpf-next/arch/mips/kernel/prom.c`
Purpose: Minimal MIPS DT/prom glue for machine naming and OF platform population.

Important symbols/configuration: `mips_set_machine_name`, `mips_get_machine_name`, `__dt_setup_arch`, `__dt_register_buses`, weak `device_tree_init`. All OF logic is under `CONFIG_USE_OF`.

Dependencies/integration: Uses early flat DT scan, platform population, and `dump_stack_set_arch_desc` for crash/backtrace labeling.

Risks: `__dt_register_buses` panics if DT is missing or population fails; static machine-name buffer is fixed-size.

Study notes: Thin layer; main value is seeing where machine name and OF bus population enter the MIPS boot path.

## `sources/bpf-next/arch/mips/kernel/ptrace.c`
Purpose: Main MIPS ptrace/regset implementation for native tasks, including GPR/FPR/MSA/DSP access, watch registers, syscall trace hooks, and user regset views.

Important symbols/configuration: `ptrace_getregs/setregs`, watch register handlers, regset get/set helpers (`gpr32/64_*`, `fpr_*`, `msa_*`, `dsp32/64_*`), `task_user_regset_view`, `arch_ptrace`, `syscall_trace_enter/leave`, `regs_query_register_offset`. Feature-gated by `CONFIG_MIPS_FP_SUPPORT`, `CONFIG_CPU_HAS_MSA`, ABI config.

Dependencies/integration: Hooks generic ptrace/regset core, audit/seccomp/tracepoints, MIPS syscall decoding (`mips_syscall_update_nr`, indirect syscall detection), thread FPU/DSP/MSA state, and `pt_regs` layout.

Risks: Many ABI combinations (o32/n32/n64, 32-bit regs, hybrid FP) share codepaths; partial regset writes rely on size alignment assumptions; direct `PTRACE_PEEKUSR/POKEUSR` offsets are arch ABI surface and must remain stable.

Study notes: Separate “legacy ptrace requests” and modern regset flow mentally. The file is also the syscall tracing bridge between low-level syscall entry assembly and generic tracing/audit.

## `sources/bpf-next/arch/mips/kernel/ptrace32.c`
Purpose: Compat ptrace handler for 32-bit tracer / 64-bit kernel interactions.

Important symbols/configuration: `compat_arch_ptrace`, compat-specific `PTRACE_PEEKTEXT_3264`, `PTRACE_POKEDATA_3264`, `PTRACE_GET_THREAD_AREA_3264`.

Dependencies/integration: Reuses native helpers (`ptrace_getregs`, `ptrace_setregs`, FP/watch handlers) but converts pointer/address semantics for compat callers.

Risks: Mixed-width address passing is awkward and explicitly called out as problematic; direct use of user-provided pointers to 64-bit target addresses is easy to mishandle.

Study notes: Mostly a translation shim; compare with `arch_ptrace` to see which cases need width conversion versus simple reuse.

## `sources/bpf-next/arch/mips/kernel/r2300_fpu.S`
Purpose: R2300/MIPS I assembly routines for saving/restoring scalar FP state and moving FP signal context to/from user memory.

Important symbols/configuration: `_save_fp`, `_restore_fp`, `_save_fp_context`, `_restore_fp_context`, local `fault` target, `EX/EX2` exception-table macros.

Dependencies/integration: Uses `fpu_save_single/fpu_restore_single` macros and exception table fixups so user-memory faults during signal frame save/restore return `-EFAULT`.

Risks: Hard-float code paths and user-memory stores/loads are hand-written; exception-table coverage is essential. Only single-format save/restore here, unlike later cores.

Study notes: This is the older-core counterpart to `r4k_fpu.S`; compare exception-handling strategy and register width assumptions.

## `sources/bpf-next/arch/mips/kernel/r2300_switch.S`
Purpose: R2300-specific low-level context switch routine `resume`.

Important symbols/configuration: Saves current `CP0_STATUS`, callee-saved registers, `ra`; restores next task state; updates `kernelsp`; conditionally refreshes stack canary on non-SMP stack protector builds.

Dependencies/integration: Relies on `THREAD_*` offsets, `cpu_save_nonscratch/cpu_restore_nonscratch`, `kernelsp`, and scheduler calling convention.

Risks: Ordering of restoring `$28/$29` and kernel stack pointer is explicitly race-sensitive; CP0 status masking logic is fragile arch glue.

Study notes: Small but critical ABI/kernel-context boundary; compare with `r4k_switch.S` for broader ISA support.

## `sources/bpf-next/arch/mips/kernel/r4k-bugs64.c`
Purpose: Boot-time detection of known R4000/R4400 64-bit CPU errata and validation of configured workarounds.

Important symbols/configuration: `check_mult_sh`, `check_daddi`, `check_daddiu`, `do_daddi_ov`, `check_bugs64_early`, `check_bugs64`, global `daddiu_bug`. Panic strings differentiate missing workaround configs.

Dependencies/integration: Installs temporary exception handler for overflow test, uses inline asm crafted to trigger errata, and is called from setup/final CPU init.

Risks: Extremely CPU-revision- and instruction-layout-sensitive; false negatives/positives would either miss broken silicon or panic healthy systems. Local IRQ disabling is used to isolate tests.

Study notes: This file is a good example of self-testing errata mitigation rather than unconditional workaround enabling.

## `sources/bpf-next/arch/mips/kernel/r4k_fpu.S`
Purpose: R4k-and-later FP/MSA save/restore assembly, including signal-context transfer and per-vector-register helpers.

Important symbols/configuration: `_save_fp/_restore_fp`, `_save_msa/_restore_msa`, `_init_msa_upper`, `_save_fp_context/_restore_fp_context`, MSA word-register readers/writers, `_save_msa_all_upper/_restore_msa_all_upper`, `EX` exception macro. Behavior changes for `CONFIG_64BIT`, `CONFIG_CPU_MIPSR2/R5/R6`, `CONFIG_CPU_HAS_MSA`.

Dependencies/integration: Tied to FPU/MSA thread context format, signal handling, and architecture FR mode rules (odd FP register handling differs when FR=0).

Risks: Mixed FR/32-bit/64-bit handling is subtle; exception-table coverage around user accesses is required; MSA upper-half save/restore depends on endian and word width.

Study notes: The split between even-register always-save and conditional odd-register save is key for understanding MIPS FP ABI modes.

## `sources/bpf-next/arch/mips/kernel/r4k_switch.S`
Purpose: R4k-style low-level context switch routine `resume`.

Important symbols/configuration: Similar to R2300 version but uses `LONG_*`/`PTR_*` macros, `set_saved_sp`, and wider ISA-friendly helpers.

Dependencies/integration: Scheduler, `thread_info`, CP0 status management, stack canary refresh, saved kernel SP machinery.

Risks: Same ordering sensitivity as the R2300 version; macro-expanded width handling must remain consistent across 32/64-bit builds.

Study notes: This is the commoner switch path; compare with `r2300_switch.S` to see how the architecture layer abstracts register size and saved SP handling.

## `sources/bpf-next/arch/mips/kernel/relocate.c`
Purpose: Boot-time kernel relocation/KASLR implementation, including REL relocation application, exception table relocation, FDT movement, and panic-time relocation reporting.

Important symbols/configuration: `relocate_kernel`, `do_relocations`, `reloc_handler`, `apply_r_mips_*_rel`, `determine_relocation_address`, `__kaslr_offset`, weak platform hooks `plat_post_relocation`, `plat_fdt_relocated`, `plat_get_fdt`. `CONFIG_RANDOMIZE_BASE` enables random offset selection.

Dependencies/integration: Consumes a post-link relocation table (`_relocation_start/_end`), exception table symbols, FDT scanning, memblock-reserved built image layout, panic notifier chain, and architecture cache sync (`synci` loop).

Risks: Only specific relocation types are handled; `R_MIPS_26` overflow/alignment is error-prone; relocating FDT versus built-in/appended/bootloader DTBs is subtle; inline LLVM `$gp` workaround highlights compiler sensitivity.

Study notes: The relocation flow is copy kernel -> patch relocations -> sync I-cache -> relocate ex_table -> copy `.bss` state -> switch current thread pointer -> jump new `start_kernel`.

## `sources/bpf-next/arch/mips/kernel/relocate_kernel.S`
Purpose: Kexec relocation trampoline that copies pages to final destinations and jumps into the new kernel, with SMP secondary wait support.

Important symbols/configuration: `relocate_new_kernel`, `kexec_smp_wait`, exported data slots `kexec_args`, `secondary_kexec_args`, `kexec_start_address`, `kexec_indirection_page`, `kexec_flag`, `relocate_new_kernel_size`.

Dependencies/integration: Uses kexec page-list encoding bits (destination/indirection/done/source), page-size copy loop, and platform-specific sync/ICache flushing before final jump.

Risks: Runs in minimal environment; any corruption in indirection entries or relocation math bricks the handoff. SMP path depends on relocated `kexec_flag` address reconstruction via local PC-relative arithmetic.

Study notes: This is separate from boot-time KASLR relocation; it is the runtime kexec transition stub.

## `sources/bpf-next/arch/mips/kernel/reset.c`
Purpose: Generic machine restart/halt/poweroff flow for MIPS with machine-specific callback hooks and a final low-power hang loop.

Important symbols/configuration: `_machine_restart`, `_machine_halt`, `pm_power_off`, `machine_restart`, `machine_halt`, `machine_power_off`, internal `machine_hang`.

Dependencies/integration: SMP stop path, generic reboot/power-off helpers, CP0 status interrupt masking, optional `cpu_wait`, timer compare clearing.

Risks: Final hang loop assumes masking/disabled interrupts are sufficient; fallback paths may still briefly re-enable interrupts through `cpu_wait`. Platform callbacks can override behavior before generic fallback.

Study notes: `machine_hang()` is intentionally defensive and tries to stay in `wait` while suppressing timer wakeups.

## `sources/bpf-next/arch/mips/kernel/rtlx-mt.c`
Purpose: MIPS MT/APRP RTLX transport initialization and interrupt plumbing for communication with the service processor/AP side.

Important symbols/configuration: `rtlx_module_init/exit`, `rtlx_interrupt`, `rtlx_dispatch`, `_interrupt_sp`, `rtlx_irq_num`, character-device registration per channel.

Dependencies/integration: Requires `cpu_has_mipsmt`, reserved TCs (`aprp_cpu_index()`), device creation in `mt_class`, VPE notifications, vectored interrupts (`cpu_has_vint`), and shared RTLX channel waitqueues from `rtlx.c`.

Risks: Interrupt handler can run before full init; only vectored-interrupt CPUs are supported; cleanup on partial device creation failure is manual.

Study notes: This is the platform/interrupt half; shared-memory channel protocol and file ops live in `rtlx.c`.

## `sources/bpf-next/arch/mips/kernel/rtlx.c`
Purpose: Shared-memory RTLX channel protocol and character-device file operations for Linux <-> service-processor messaging.

Important symbols/configuration: global `rtlx`, `channel_wqs`, `rtlx_notify`, `aprp_hook`, channel operations `rtlx_open/release/read_poll/write_poll/read/write`, and `rtlx_fops`.

Dependencies/integration: Uses VPE shared pointer discovery (`vpe_get_shared`), MIPS MT interrupt kick via `_interrupt_sp`, wake queues, mutexes, and module init/exit via `rtlx_module_init/exit` supplied by `rtlx-mt.c`.

Risks: Ring-buffer correctness depends on paired memory barriers and “never fill completely” convention; open/init path has several blocking/wakeup races around SP startup/stopping; `rtlx` is global mutable shared state.

Study notes: Read/write paths are straightforward circular-buffer transfers; open path is the trickiest part because it lazily resolves and validates the shared RTLX structure.

## `sources/bpf-next/arch/mips/kernel/scall32-o32.S`
Purpose: 32-bit o32 syscall entry/dispatch path, including stack-argument fetch, tracing/seccomp entry handling, restart bookkeeping, and syscall table definition.

Important symbols/configuration: `handle_sys`, `sys_syscall`, `sys_call_table`, error/illegal/bad-stack paths. Uses `TI_SYSCALL`, `_TIF_WORK_SYSCALL_ENTRY`, `PT_*` saved-register frame fields.

Dependencies/integration: Couples low-level exception entry to C helpers `syscall_trace_enter`, `syscall_exit(_partial)`, seccomp, tracepoints, and the generated `<asm/syscall_table_o32.h>` table.

Risks: User stack argument copying is fault-prone and protected via exception-table entries; syscall restart/error signaling depends on precise `PT_R7/PT_R0/PT_R2` conventions; indirect `syscall(__NR_x)` handling is special-cased.

Study notes: Good reference for classic MIPS syscall ABI mechanics: first 4 args in regs, later args copied from user stack.

## `sources/bpf-next/arch/mips/kernel/scall64-n32.S`
Purpose: n32 compatibility syscall dispatch for 64-bit kernels, with fallback to n64 handling.

Important symbols/configuration: `handle_sysn32`, `sysn32_call_table`, `n32_syscall_trace_entry`, `not_n32_scall`.

Dependencies/integration: Shares entry frame format and tracing helpers with other syscall stubs; checks `__NR_N32_Linux` range and dispatches through `<asm/syscall_table_n32.h>`.

Risks: Correct chaining to `handle_sys64` when number is not n32 is essential; mixed-ABI builds depend on conditional save/entry prologue logic.

Study notes: Much simpler than o32 because n32 keeps more register-based argument passing and avoids user-stack argument copying.

## `sources/bpf-next/arch/mips/kernel/scall64-n64.S`
Purpose: Native 64-bit syscall entry/dispatch path for n64 ABI.

Important symbols/configuration: `handle_sys64`, `sys_call_table`, tracing branch `syscall_trace_entry`, illegal-syscall handling.

Dependencies/integration: Uses `__NR_64_Linux` numbering, generic tracing/seccomp/audit helpers, and the generated `<asm/syscall_table_n64.h>` table.

Risks: ABI correctness is concentrated in saved-register/result conventions and in coexistence with compat entry stubs when enabled.

Study notes: This is the cleanest syscall path in the set: all args already in 64-bit argument registers, direct indexed dispatch.

## `sources/bpf-next/arch/mips/kernel/scall64-o32.S`
Purpose: o32 compatibility syscall entry on 64-bit kernels, translating 32-bit userspace calling convention into 64-bit kernel calling convention and chaining to n32/n64 when needed.

Important symbols/configuration: `handle_sys`, `sys32_syscall`, `sys32_call_table`, `trace_a_syscall`, bad-stack and `not_o32_scall` fallthroughs.

Dependencies/integration: Uses sign-extension cleanup of 32-bit args, user-stack fetch for args 5-8, trace/seccomp helpers, and `<asm/syscall_table_o32.h>` populated with compat entries.

Risks: This is the hairiest syscall shim: mixed-width sign extension, ABI translation, indirect syscall handling, and fallback dispatch all interact. Exception-table-backed stack fetch is critical.

Study notes: Compare with `scall32-o32.S` to see the extra compatibility translation layer added by 64-bit kernels.

## `sources/bpf-next/arch/mips/kernel/segment.c`
Purpose: Debugfs view exposing MIPS segment configuration registers in human-readable form.

Important symbols/configuration: `build_segment_config`, `segments_show`, `DEFINE_SHOW_ATTRIBUTE(segments)`, `segments_info` via `device_initcall`.

Dependencies/integration: Reads `c0_segctl{0,1,2}`, uses `mips_debugfs_dir`, and only registers if `cpu_has_segments`.

Risks: Purely diagnostic, but the access-mode/physical/caching decoding logic is manual and tied to `MIPS_SEGCFG_*` bitfields.

Study notes: Handy reference for how segment config fields are interpreted into access mode, physical mapping, caching, and exception behavior.

## `sources/bpf-next/arch/mips/kernel/setup.c`
Purpose: Main MIPS architecture setup path: CPU probe/reporting, memory discovery/init, command line assembly, initrd/crashkernel handling, DT early setup, resource registration, and debugfs init.

Important symbols/configuration: `setup_arch`, `arch_mem_init`, `bootmem_init`, `bootcmdline_init`, `detect_memory_region`, `init_initrd/finalize_initrd`, `mips_parse_crashkernel`, `resource_init`, `setup_rng_seed`, global `cpu_data[]`, `arcs_cmdline`, `__kaslr_offset`, `kernelsp[]`, firmware args. Numerous early params: `rd_start`, `rd_size`, `mem`, `memmap`, `coherentio`, `nocoherentio`.

Dependencies/integration: Heavy ties to memblock, DT, firmware/env, initrd, crash dump, SMP setup, DMA/swiotlb, cache/page table init, debugfs, and bug-check routines.

Risks: Early boot ordering is sensitive: command line, memory maps, DT reservations, initrd sanitization, crashkernel reservation, and highmem limits all depend on sequencing. Some platform hooks (`plat_mem_setup`, `plat_swiotlb_setup`) are outside this file.

Study notes: Read in order from `setup_arch` downward; it is the central boot choreography file for MIPS.

## `sources/bpf-next/arch/mips/kernel/signal-common.h`
Purpose: Shared declarations/macros for MIPS signal-frame setup/restore and FP/MSA context transfers.

Important symbols/configuration: `get_sigframe`, `fpcsr_pending`, `_save_fp_context/_restore_fp_context`, `_save_msa_all_upper/_restore_msa_all_upper`, `setup_sigcontext`, `restore_sigcontext`, `lock_fpu_owner/unlock_fpu_owner`.

Dependencies/integration: Used by signal delivery/return code; coordinates with the assembly FP/MSA context routines in `r2300_fpu.S` and `r4k_fpu.S`.

Risks: Lock macros disable both preemption and page faults to preserve FPU ownership semantics; misuse would be easy in signal code.

Study notes: Thin but important contract header between C signal code and assembly context-move routines.
