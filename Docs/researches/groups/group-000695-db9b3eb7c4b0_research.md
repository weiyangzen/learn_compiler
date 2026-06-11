## `sources/bpf-next/arch/arm/kernel/hw_breakpoint.c`
- Purpose: ARM32 hardware breakpoint/watchpoint backend for perf/ptrace, including register discovery, installation/removal, exception handling, single-step emulation, and CPU/PM reinitialization.
- Important symbols/config: per-CPU slot arrays `bp_on_reg`/`wp_on_reg`; global capabilities `core_num_brps`, `core_num_wrps`, `debug_arch`, `has_ossr`, `max_watchpoint_len`; register access helpers `read_wb_reg()`/`write_wb_reg()`; parse/install path `hw_breakpoint_arch_parse()`, `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`.
- Dependencies: perf (`struct perf_event`, `perf_bp_event`), ARM debug CP14 access macros, undef/fault hooks, CPU hotplug/PM, ptrace HW breakpoint consumers, CFI reporting when `CONFIG_CFI`.
- Integration role: exposes slot counts and max watchpoint size to generic HW-breakpoint code; routes debug exceptions to perf callbacks; reserves mismatch BRPs for watchpoint single-step; resets/reenables debug state on CPU online and CPU_PM exit.
- Risks: heavy architecture/version branching; pre-v7.1 watchpoints are intentionally limited to one usable slot; monitor mode or debug powerdown failure silently disables feature set; mismatch/single-step path is subtle and privilege-sensitive.
- Study notes: watchpoint attribution uses a distance heuristic, not exact decode, on some CPUs; initialization blacklists Scorpion and aggressively clears vector catch/debug registers to avoid stale debug state.

## `sources/bpf-next/arch/arm/kernel/hyp-stub.S`
- Purpose: installs a minimal EL2/HYP stub on ARMv7 virtualization-capable systems so the kernel can later use HVC-based services and stable vector handling.
- Important symbols/config: `__boot_cpu_mode`, `__hyp_stub_install`, `__hyp_stub_install_secondary`, `__hyp_stub_do_trap`, `__hyp_set_vectors`, `__hyp_soft_restart`, `__hyp_stub_vectors`; `ZIMAGE`, `CONFIG_ARM_ARCH_TIMER`, `CONFIG_ARM_GIC_V3`.
- Dependencies: boot code in `head.S`, HYP CP15 registers (`HVBAR`, `HCR`, `HSCTLR`, `HDCR`, timer/GIC sysregs), boot-mode macros from `asm/virt.h`.
- Integration role: records primary CPU boot mode, verifies secondaries match, programs HYP vectors/traps, exposes tiny HVC ABI for vector replacement and soft restart.
- Risks: must run with MMU/D-cache off and is intentionally non-ABI; mixed boot modes cause global disablement via `BOOT_CPU_MODE_MISMATCH`; firmware may force off GIC SRE or limit timer access.
- Study notes: the code preserves primary boot mode in `.data` rather than `.bss` so early boot zeroing does not erase it.

## `sources/bpf-next/arch/arm/kernel/insn.c`
- Purpose: generates ARM or Thumb-2 direct branch opcodes at runtime for text patching users.
- Important symbols/config: `__arm_gen_branch_thumb2()`, `__arm_gen_branch_arm()`, exported selector `__arm_gen_branch()`; `CONFIG_THUMB2_KERNEL` chooses encoding.
- Dependencies: opcode composition helpers in `asm/opcodes.h`, WARN infrastructure.
- Integration role: shared branch-encoding primitive for jump labels, patching, and any runtime code rewriting that needs PC-relative branches.
- Risks: strict range checks; wrong `pc` bias handling would misbranch; Thumb-2 range differs from ARM.
- Study notes: Thumb-2 path encodes `S/J1/J2/I1/I2` bits manually, while ARM path uses the classic 24-bit shifted branch immediate.

## `sources/bpf-next/arch/arm/kernel/io.c`
- Purpose: provides generic ARM MMIO helpers for atomic read-modify-write and bytewise memcpy/memset over I/O memory.
- Important symbols/config: `atomic_io_modify_relaxed()`, `atomic_io_modify()`, `_memcpy_fromio()`, `_memcpy_toio()`, `_memset_io()`, global raw spinlock `__io_lock`.
- Dependencies: relaxed/ordered MMIO accessors from `linux/io.h`, raw spinlocks, exported symbol plumbing.
- Integration role: cross-subsystem fallback for safely updating shared device registers and implementing generic I/O memory operations.
- Risks: lock is global and coarse-grained; memcpy/memset helpers are explicitly unoptimized byte loops; relaxed variant gives no write completion ordering beyond lock serialization.
- Study notes: the atomic modify helpers mask/set only requested bits and differ only in final write accessor ordering.

## `sources/bpf-next/arch/arm/kernel/irq.c`
- Purpose: core ARM IRQ setup and top-level IRQ dispatch glue.
- Important symbols/config: optional IRQ stacks via `CONFIG_IRQSTACKS`; dispatcher `handle_IRQ()`; arch init `init_IRQ()`; `arch_show_interrupts()`; sparse IRQ probe hook `arch_probe_nr_irqs()`.
- Dependencies: machine descriptor callbacks, OF irqchip init, L2 cache init paths, softirq stack helpers.
- Integration role: initializes interrupt controller path, optional per-CPU IRQ stacks, L2 cache controller wiring, and provides `/proc/interrupts` arch-specific lines.
- Risks: falls back between DT and machine-desc paths; invalid IRQ numbers are tolerated and acknowledged via `ack_bad_irq()`.
- Study notes: `handle_IRQ()` only handles already-decoded IRQ numbers; first-level demuxers are expected to call it after their own decode.

## `sources/bpf-next/arch/arm/kernel/isa.c`
- Purpose: records ISA memory/port translation parameters and publishes them through sysctl for legacy ISA emulation/userspace access.
- Important symbols/config: `register_isa_ports()`, globals `isa_membase`, `isa_portbase`, `isa_portshift`, sysctl table under `"bus/isa"`.
- Dependencies: sysctl registration and generic I/O definitions.
- Integration role: machine code can call `register_isa_ports()` during init to expose ISA mapping characteristics to userspace tooling.
- Risks: read-only sysctls only reflect values set once; no unregister path shown.
- Study notes: this file is tiny but ABI-facing because glibc-style ISA access emulation depends on these values.

## `sources/bpf-next/arch/arm/kernel/iwmmxt.S`
- Purpose: assembly implementation of lazy iWMMXt/Concan context switching, save/restore, signal-copy support, and ownership tracking.
- Important symbols/config: `iwmmxt_undef_handler`, `iwmmxt_task_enable`, `iwmmxt_task_disable`, `iwmmxt_task_copy`, `iwmmxt_task_restore`, `iwmmxt_task_switch`, `iwmmxt_task_release`, global owner pointer `concan_owner`.
- Dependencies: thread-info layout offsets, undefined-instruction trap path, macros from `iwmmxt.h`, kernel `memcpy`.
- Integration role: enables coprocessor access on first use, lazily spills previous owner state, and supports ptrace/signal save areas via thread-local backing storage.
- Risks: hand-written CP15/coproc sequencing, interrupt masking, and owner bookkeeping are fragile; direct save/load code assumes exact offsets and alignment.
- Study notes: ownership is by save-area address, not task pointer; undefined instruction entry backs up PC by 4 so faulting instruction can be retried.

## `sources/bpf-next/arch/arm/kernel/iwmmxt.h`
- Purpose: assembler macro header encoding iWMMXt load/store and control-register instructions.
- Important symbols/config: register-number `.set` aliases, macros `wldrd`, `wldrw`, `wstrd`, `wstrw`; clang-only `tmrc`/`tmcr` shims and `wCon`.
- Dependencies: GNU assembler `.inst` support and compiler-conditional assembly.
- Integration role: isolates opaque opcode encodings so `iwmmxt.S` can use readable pseudo-instructions.
- Risks: raw opcode emission is ABI-sensitive and easy to break if register numbering or assembler expectations change.
- Study notes: clang path exists because integrated assembler handling differs for coprocessor/control syntax.

## `sources/bpf-next/arch/arm/kernel/jump_label.c`
- Purpose: ARM implementation of static key/jump label instruction transformation.
- Important symbols/config: `__arch_jump_label_transform()`, public `arch_jump_label_transform()`.
- Dependencies: generic jump-label metadata, branch/nop generation from `asm/insn.h`, text patching APIs.
- Integration role: rewrites a site to either a branch to `entry->target` or a NOP, using early or runtime patching paths.
- Risks: correctness depends on branch reachability and patch-text synchronization guarantees.
- Study notes: the `is_static` split chooses between early boot patching (`__patch_text_early`) and stopped-machine runtime patching (`patch_text`).

## `sources/bpf-next/arch/arm/kernel/kgdb.c`
- Purpose: ARM KGDB backend covering register layout, breakpoint trap hooks, exception handoff, and software breakpoint patching.
- Important symbols/config: `dbg_reg_def[]`, `dbg_get_reg()`, `dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_handle_exception()`, undef hooks for breakpoint opcodes, `arch_kgdb_ops.gdb_bpt_instr`.
- Dependencies: die notifier chain, undef-instruction hooks, text patching, `pt_regs` layout.
- Integration role: lets KGDB inspect/edit regs, trap into debugger on KGDB opcodes, and plant/remove software breakpoints in stopped kernels.
- Risks: compiled breakpoints need PC advance tracking via `compiled_break`; patching assumes `BREAK_INSTR_SIZE == sizeof(int)`.
- Study notes: FPA registers are exposed as zero/unimplemented placeholders in the GDB register map.

## `sources/bpf-next/arch/arm/kernel/machine_kexec.c`
- Purpose: ARM kexec/crash-kexec machine transition support.
- Important symbols/config: `machine_kexec_prepare()`, `machine_crash_shutdown()`, `machine_kexec()`, crash-stop helper `crash_smp_send_stop()`, relocation metadata population via `struct kexec_relocate_data`.
- Dependencies: memblock/idmap validation, OF DT magic detection, SMP stop machinery, relocation stub `relocate_new_kernel`.
- Integration role: validates target segments, stops other CPUs for crash paths, copies relocation code into control page, and jumps through `soft_restart()`.
- Risks: requires reliable CPU hotplug support on SMP; BUG_ON if more than one CPU remains online at handoff; DTB detection is heuristic by header magic in segment buffers.
- Study notes: `kernel_r2` defaults to ATAGS offset relative to zImage start but is overridden if a segment contains a DTB.

## `sources/bpf-next/arch/arm/kernel/module-plts.c`
- Purpose: module loader support for ARM Procedure Linkage Table entries when branch relocations exceed architectural range.
- Important symbols/config: `PLT_ENT_LDR`, `fixed_plts[]`, `get_module_plt()`, relocation sort helpers `cmp_rel()`/`duplicate_rel()`, section sizing in `module_frob_arch_sections()`, `in_module_plt()`.
- Dependencies: module ELF section metadata, ARM/Thumb opcode helpers, optional dynamic ftrace fixed entries.
- Integration role: pre-sizes `.plt`/`.init.plt`, preallocates fixed ftrace PLTs, deduplicates common relocation targets, and returns PLT stub addresses during relocation.
- Risks: section sizing depends on relocation sorting and duplicate detection heuristics; range problems around `.ARM.exidx` are handled specially only under certain configs.
- Study notes: duplicate elimination only assumes sorted relocations and zero-addend encodings, so non-zero-addend duplicates may still be emitted.

## `sources/bpf-next/arch/arm/kernel/module.c`
- Purpose: ARM module loader relocation/finalization backend.
- Important symbols/config: `module_init_section()`/`module_exit_section()`, core relocator `apply_relocate()`, section lookup `find_mod_section()`, `module_finalize()`, unwind cleanup helpers.
- Dependencies: ELF32 relocations/symbols, module PLT support, ARM/Thumb opcode translation helpers, optional group relocations, unwind table registration, PV/SMP alternative fixups.
- Integration role: applies architecture-specific relocations into module text/data, routes out-of-range calls through module PLTs, installs unwind tables, patches `.pv_table` and `.alt.smp.init`.
- Risks: many relocation cases are hand-decoded; unsupported interworking is rejected; range failures return `-ENOEXEC`; Thumb and ARM encodings are maintained separately.
- Study notes: group relocation support implements psABI partitioning logic to reconstruct large PC-relative displacements without literal pools.

## `sources/bpf-next/arch/arm/kernel/opcodes.c`
- Purpose: evaluates ARM condition codes against PSR flags.
- Important symbols/config: `cc_map[]`, exported `arm_check_condition()`, special handling of unconditional/NV space.
- Dependencies: opcode/PSR bit layout from `asm/opcodes.h`.
- Integration role: utility for instruction emulation/decoding paths that need to know whether a conditional opcode would execute.
- Risks: callers must distinguish “pass” from “unconditional”; using the wrong predicate can mis-handle NV/unconditional space.
- Study notes: lookup is table-driven over NZCV nibble rather than branch-heavy comparisons.

## `sources/bpf-next/arch/arm/kernel/patch.c`
- Purpose: runtime instruction patching for kernel/module text with MMU-aware remapping and I-cache maintenance.
- Important symbols/config: `patch_map()`/`patch_unmap()`, `__patch_text_real()`, stopped-machine wrapper `patch_text()`, local `struct patch`.
- Dependencies: fixmap mappings, strict RWX configs, Thumb/ARM opcode conversion helpers, `stop_machine_cpuslocked()`.
- Integration role: lowest-level text modification path used by jump labels, kgdb, alternatives, and other runtime patchers.
- Risks: Thumb-2 halfword placement and cross-page patching are subtle; MMU/no-MMU paths differ; correct cache/TLB maintenance is critical.
- Study notes: runtime patching uses a stop-machine rendezvous, while early/direct patching helpers can bypass that when the machine is already stopped.

## `sources/bpf-next/arch/arm/kernel/perf_callchain.c`
- Purpose: collects user and kernel callchains for perf sampling.
- Important symbols/config: packed `struct frame_tail`, `user_backtrace()`, `perf_callchain_user()`, `callchain_trace()`, `perf_callchain_kernel()`.
- Dependencies: `pt_regs`, user access helpers, ARM stack unwinder via `walk_stackframe()`.
- Integration role: user path walks frame-pointer-linked user stacks; kernel path delegates to arch stackframe walker and stores PCs in perf callchain buffers.
- Risks: user unwinding assumes valid frame pointers and aligned/progressing frames; kernel/user coverage is limited to available unwind metadata/frame chains.
- Study notes: user path stores current `ARM_pc` first, then reads frame tails using `__copy_from_user_inatomic()` with pagefaults disabled.

## `sources/bpf-next/arch/arm/kernel/perf_regs.c`
- Purpose: exposes ARM register sampling metadata for perf.
- Important symbols/config: `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()`, `REG_RESERVED`.
- Dependencies: `struct pt_regs`, perf register ABI enums.
- Integration role: validates requested register masks and tells perf how to read register slots and tag the sample ABI.
- Risks: ABI is fixed to 32-bit; invalid indices only WARN and return zero.
- Study notes: `perf_get_regs_user()` ignores the passed-in `regs` and points at `task_pt_regs(current)`.

## `sources/bpf-next/arch/arm/kernel/phys2virt.S`
- Purpose: boot/module-time patcher for position-variable phys<->virt conversion sequences and global offset variables.
- Important symbols/config: `__fixup_pv_table`, `__fixup_a_pv_table`, exported data `__pv_phys_pfn_offset`, `__pv_offset`, Thumb2 and ARM patch loops, `CONFIG_ARM_LPAE`.
- Dependencies: head.S boot state (`r8 = phys_offset`), patch tables bracketed by `__pv_table_begin`/`__pv_table_end`, endian helpers.
- Integration role: computes `PHYS_OFFSET - PAGE_OFFSET`, stores it globally, and rewrites instruction immediates in pre-emitted stub sequences so later phys/virt helpers are constant-folded in-place.
- Risks: hard requirement that offset is 2 MiB aligned; separate Thumb/ARM/LPAE encoding logic is intricate; failure loops forever in early boot.
- Study notes: this is self-patching code that edits instruction streams rather than maintaining a runtime arithmetic helper.

## `sources/bpf-next/arch/arm/kernel/process.c`
- Purpose: central ARM process/thread/idle/register-display support plus sigpage/vDSO mapping setup.
- Important symbols/config: idle hooks `arch_cpu_idle*`, register dumpers `__show_regs()`/`show_regs()`, thread lifecycle `exit_thread()`, `flush_thread()`, `copy_thread()`, wait-channel lookup `__get_wchan()`, sigpage install path `arch_setup_additional_pages()`.
- Dependencies: TLS, HW breakpoints, thread notifier chain, VDSO install, gate-vma support, task stack/unwind helpers.
- Integration role: initializes child kernel/user context on fork, clears debug/FP/TLS state on exec-like transitions, exposes vectors page naming, and maps signal return page plus VDSO into user mm.
- Risks: `copy_thread()` must preserve ABI/TLS semantics for both user threads and kernel threads; register dumps expose raw memory pointed to by r0-r12 via `mem_dump_obj()`.
- Study notes: gate VMA only exists with `CONFIG_KUSER_HELPERS`; sigpage address gets randomized relative to user stack.

## `sources/bpf-next/arch/arm/kernel/psci_smp.c`
- Purpose: PSCI-backed SMP and CPU hotplug operations for ARM.
- Important symbols/config: `psci_boot_secondary()`, `psci_cpu_disable()`, `psci_cpu_die()`, `psci_cpu_kill()`, `psci_smp_available()`, exported `psci_smp_ops`.
- Dependencies: `psci_ops`, logical-to-hardware CPU mapping, optional XIP address fixup, PSCI affinity/state constants.
- Integration role: provides `smp_operations` implementation selected by `setup.c` when firmware exposes PSCI.
- Risks: hotplug kill polling is best-effort and may warn after retries; Trusted OS residency blocks `CPU_OFF`; `cpu_on` absence makes SMP unavailable.
- Study notes: secondary boot entry address is either `virt_to_idmap(&secondary_startup)` or an XIP-adjusted physical address.

## `sources/bpf-next/arch/arm/kernel/ptrace.c`
- Purpose: ARM ptrace implementation, including register access, software break hooks, VFP/iWMMXt/HW-breakpoint regsets, and syscall-trace integration.
- Important symbols/config: register offset tables/query helpers, `ptrace_read_user()`/`ptrace_write_user()`, break hooks for ARM/Thumb/Thumb2 undefined opcodes, HW breakpoint translation helpers, regset handlers (`gpr_get/set`, `vfp_get/set`), `arch_ptrace()`, syscall trace entry/exit.
- Dependencies: regset core, perf HW breakpoints, undef hooks, ptrace/seccomp/audit/tracepoints, VFP/iWMMXt helpers.
- Integration role: exposes legacy `PTRACE_*` requests and ELF regsets, maps ptrace HBP virtual numbering onto perf events, and reports syscall stop events to tracers.
- Risks: many ABI surfaces coexist; user register writes are accepted only if `valid_user_regs()` passes; HBP address/control split and virtual numbering are non-obvious.
- Study notes: negative HBP numbers denote watchpoints, positive denote breakpoints, and register number `0` returns packed resource info instead of a real register.

## `sources/bpf-next/arch/arm/kernel/reboot.c`
- Purpose: generic ARM restart/halt/poweroff and soft-restart machinery.
- Important symbols/config: `pm_power_off`, temporary `soft_restart_stack`, internal `__soft_restart()`, `_soft_restart()`, `soft_restart()`, `machine_shutdown()`, `machine_halt()`, `machine_power_off()`, `machine_restart()`.
- Dependencies: idmap/reboot MMU helpers, cache flush, CPU reset entry, SMP stop/shutdown helpers, outer cache disable.
- Integration role: used by kexec and generic reboot flows to stop secondaries, switch to identity mappings, and jump into low-level reset code.
- Risks: after stack switch current-task references are invalid; SMP restart requires platform HW restart to reset all CPUs together; infinite loops on failure are deliberate.
- Study notes: `_soft_restart()` optionally disables L2 only when the caller knows it is the last online CPU.

## `sources/bpf-next/arch/arm/kernel/reboot.h`
- Purpose: local header declaring stack-switch helper and soft-restart entry used across reboot/stacktrace paths.
- Important symbols/config: `call_with_stack()`, `_soft_restart()`.
- Dependencies: bool type and external implementations elsewhere in arch code.
- Integration role: shared declaration point for reset and specialized stack execution helpers.
- Risks: minimal header, but callers must understand stack-switch constraints.
- Study notes: `call_with_stack()` is also special-cased by the frame-pointer unwinder.

## `sources/bpf-next/arch/arm/kernel/relocate_kernel.S`
- Purpose: relocation stub copied into the kexec control page to move segments and jump to the new kernel.
- Important symbols/config: `relocate_new_kernel`, metadata block at `relocate_new_kernel_end`, exported `relocate_new_kernel_size`.
- Dependencies: `struct kexec_relocate_data` field offsets from `asm-offsets.h`, kexec indirection page encoding bits.
- Integration role: runs after `machine_kexec()` copies it into safe memory, walks source/destination/indirection markers, copies pages, and branches to the new kernel with `(r0=0, r1=mach_type, r2=atags/dtb)`.
- Risks: pure assembly page copier with marker-bit protocol; wrong metadata layout or cache state would be fatal.
- Study notes: crashdump mode skips relocation entirely when no indirection page is supplied.

## `sources/bpf-next/arch/arm/kernel/return_address.c`
- Purpose: implements `return_address(level)` for ARM by walking stack frames.
- Important symbols/config: `struct return_address_data`, callback `save_return_addr()`, exported `return_address()`.
- Dependencies: current stack frame builtins, arch stack unwinder, optional kretprobe-aware stackframe fields.
- Integration role: helper for tracing/debug paths that need caller return PCs without full stack dumps.
- Risks: depends on unwindability of the current stack; adds `+2` internal frame skip, so semantics are tied to current implementation layers.
- Study notes: starts from the current frame and explicitly seeds `frame.pc` with a local label rather than the builtin return PC.

## `sources/bpf-next/arch/arm/kernel/setup.c`
- Purpose: major ARM architecture setup path covering CPU identification, HWCAP discovery, memory/resource setup, DT/ATAGS machine selection, SMP/PSCI init, restart registration, and `/proc/cpuinfo`.
- Important symbols/config: globals like `processor_id`, `cacheid`, `elf_hwcap`, `machine_desc`; CPU setup helpers `setup_processor()`, `cacheid_init()`, `cpuid_init_hwcaps()`, `patch_aeabi_idiv()`; memory path `arm_add_memory()`, `early_mem()`, `request_standard_resources()`; main entry `setup_arch()`.
- Dependencies: broad cross-arch ARM infrastructure: proc tables, DT/ATAGS parsers, memblock, paging/KASAN, PSCI, Xen/EFI, restart handlers, SMP maps, unwind/PV fixups.
- Integration role: the central ARM bring-up file that binds machine descriptor selection to CPU/MMU/cache/SMP/reboot feature setup and exports visible machine/cpu info.
- Risks: many architecture/version/config branches; early boot ordering is critical; some failures intentionally halt forever (`lookup_processor()`, `dump_machine_table()`).
- Study notes: HWCAP exposure is corrected post-detection for CPU quirks; `setup_arch()` chooses PSCI SMP ops only if platform code did not already install SMP operations.

## `sources/bpf-next/arch/arm/kernel/signal.c`
- Purpose: ARM signal delivery/return implementation, including sigframe layout, optional iWMMXt/VFP context save/restore, restartable syscall fixups, and randomized signal-return trampoline page support.
- Important symbols/config: `sys_sigreturn()`, `sys_rt_sigreturn()`, `setup_sigframe()`, `setup_return()`, `handle_signal()`, `do_signal()`, `do_work_pending()`, `get_signal_page()`, `signal_return_offset`; `CONFIG_IWMMXT`, `CONFIG_VFP`, `CONFIG_ARM_THUMB`, FDPIC support.
- Dependencies: user access helpers, VFP/iWMMXt helpers, `sigreturn_codes`, restart-block logic, uprobe/rseq hooks, altstack helpers.
- Integration role: builds user sigframes, restores userspace register/context state, installs per-process sigpage/vDSO return stubs, and integrates signal handling into resume-to-user work.
- Risks: many ABI-sensitive layouts and mode bits; return trampoline placement and Thumb/ARM/FDPIC variants must stay synchronized with `sigreturn_codes.S`; bad user frames become `SIGSEGV`.
- Study notes: the file ends with many `static_assert`s locking in `siginfo_t` ABI offsets, showing this path is tightly layout-dependent.

## `sources/bpf-next/arch/arm/kernel/signal.h`
- Purpose: local signal-frame layout declarations shared by ARM signal code and assembler snippets.
- Important symbols/config: `struct sigframe`, `struct rt_sigframe`, `get_signal_page()`.
- Dependencies: `asm/ucontext.h` and generic `siginfo`.
- Integration role: defines the in-memory user stack objects used by `signal.c` and offset consumers in assembly.
- Risks: tiny header but ABI-critical; layout changes would ripple into `sigreturn_codes.S`.
- Study notes: `rt_sigframe` simply prefixes a `siginfo` to the legacy `sigframe`.

## `sources/bpf-next/arch/arm/kernel/sigreturn_codes.S`
- Purpose: read-only table of ARM/Thumb/FDPIC sigreturn trampoline instruction snippets copied into user-visible memory.
- Important symbols/config: `sigreturn_codes`, slot macros `arm_slot`, `thumb_slot`, `arm_fdpic_slot`, `thumb_fdpic_slot`; uses `__NR_sigreturn`/`__NR_rt_sigreturn`; `CONFIG_CPU_THUMBONLY`.
- Dependencies: offsets for retcode words from `asm-offsets.h`, syscall numbering, assembler mode switching.
- Integration role: `signal.c` copies fixed words from this table into either the sigpage or user stack and computes entry offsets from its exact layout.
- Risks: layout is extremely fragile; comments note `signal.c` assumes exact word positions and even requires padding after the last entry.
- Study notes: ARM and Thumb snippets are stored as data, not executed in place from this section.

## `sources/bpf-next/arch/arm/kernel/sleep.S`
- Purpose: low-level suspend/resume assembly saving CPU state, hashing MPIDRs to per-CPU save slots, and restoring MMU/stack state on resume.
- Important symbols/config: macro `compute_mpidr_hash`, `__cpu_suspend`, `cpu_suspend_abort`, `cpu_resume_mmu`, `cpu_resume`, `sleep_save_sp`; `CONFIG_VMAP_STACK`, `CONFIG_ARM_VIRT_EXT`, `CONFIG_MCPM`, `CONFIG_MMU`.
- Dependencies: processor sleep-state sizing, `__cpu_suspend_save()` in C, `cpu_do_resume`, overflow stack pointer, hyp stub installation, cache/MMU helpers.
- Integration role: the assembly half of CPU suspend: allocates save area, calls suspend finisher, and resumes via physical save-pointer array and identity-mapped code.
- Risks: save-area format must match C and resume loads exactly; suspend paths run with unusual stack/mapping constraints; alternate ARM/Thumb return sequences differ.
- Study notes: vmap-stack kernels temporarily switch to an overflow stack before suspend to avoid vmalloc-to-phys issues in MMU-off code.

## `sources/bpf-next/arch/arm/kernel/smccc-call.S`
- Purpose: AArch32 SMCCC call wrappers for SMC and HVC invocations.
- Important symbols/config: macro `SMCCC`, entries `__arm_smccc_smc` and `__arm_smccc_hvc`, Qualcomm quirk saveback handling via `ARM_SMCCC_QUIRK_QCOM_A6`.
- Dependencies: SMCCC argument/result ABI, opcode macros `__SMC`/`__HVC`, unwind annotations.
- Integration role: common assembly shim used by the C SMCCC API to pass r0-r7 arguments, preserve clobbers, optionally record quirk state, and store result registers to `struct arm_smccc_res`.
- Risks: stack argument offsets are hard-coded; quirk handling assumes specific structure layout.
- Study notes: results are written through a pointer loaded from the caller stack after restoring r4-r7.

## `sources/bpf-next/arch/arm/kernel/smp.c`
- Purpose: generic ARM SMP core: secondary bring-up, IPI setup/dispatch, CPU hotplug, per-CPU info setup, and SMP utility helpers.
- Important symbols/config: `secondary_data`, `smp_set_ops()`, `__cpu_up()`, `secondary_start_kernel()`, IPI enum/handlers, `set_smp_ipi_range()`, `smp_send_stop()`, CPU hotplug hooks, cpufreq notifier.
- Dependencies: platform `smp_operations`, per-CPU CPU-data/topology, IRQ subsystem, MMU/TLB/cache helpers, optional big.LITTLE proc-vtable cloning, NMI backtrace infra.
- Integration role: central architecture SMP runtime used after `setup.c` selects platform or PSCI ops; secondaries enter here and all architected IPI types are handled here.
- Risks: bring-up depends on cache-synchronized `secondary_data`; IPI numbering must fit secure-firmware constraints; CPU hotplug return path from `cpu_die()` is unusual and platform-sensitive.
- Study notes: `secondary_start_kernel()` switches away from the identity map before exclusive accesses, then makes the CPU online only after IPI setup and delay calibration.

## `sources/bpf-next/arch/arm/kernel/smp_scu.c`
- Purpose: support for ARM SCU-based coherency and CPU power-state control on multi-core ARMv7 platforms.
- Important symbols/config: `scu_get_core_count()`, `scu_enable()`, `scu_power_mode()`, `scu_cpu_power_enable()`, `scu_get_cpu_power_mode()`, SCU register offsets.
- Dependencies: SCU MMIO base, CPU ID checks for errata/standby semantics, logical-to-hardware CPU mapping.
- Integration role: platform SMP code can use this to determine core count, enable coherency, and manage per-CPU standby/power state around low-power operations.
- Risks: only CPUs 0-3 are supported by the local power-mode accessor; erratum handling is Cortex-A9 specific; coherency changes require caches already flushed.
- Study notes: `scu_enable()` flushes all caches after enabling so CPU0’s pre-SCU writes become visible to other CPUs.

## `sources/bpf-next/arch/arm/kernel/smp_tlb.c`
- Purpose: SMP-aware TLB and breakpoint flush broadcasting, including Cortex-A15 erratum 798181 workarounds.
- Important symbols/config: IPI helpers `ipi_flush_tlb_*`, public `flush_tlb_*()` and `flush_bp_all()`, erratum state via `erratum_a15_798181_handler` and `erratum_a15_798181_init()`.
- Dependencies: `on_each_cpu*` broadcast APIs, local TLB/BP flush helpers, uaccess enable/restore for user-range invalidations, CPU ID/revidr helpers.
- Integration role: routes MM/TLB maintenance either to local-only implementations or cross-CPU broadcasts depending on `tlb_ops_need_broadcast()`, then performs extra A15 workaround broadcasts as needed.
- Risks: erratum logic is complex and revision-specific; user-range flush IPIs temporarily enable uaccess; correctness depends on mm cpumasks.
- Study notes: the A15 workaround may require either full broadcast or partial local handling depending on MIDR/REVIDR ECO state.

## `sources/bpf-next/arch/arm/kernel/smp_twd.c`
- Purpose: per-CPU local timer (TWD) clockevent driver for supported ARM SMP platforms.
- Important symbols/config: `twd_base`, `twd_evt`, `twd_ppi`, `twd_timer_rate`, clockevent ops `twd_shutdown`, `twd_set_oneshot`, `twd_set_periodic`, `twd_set_next_event`, OF registration functions and `TIMER_OF_DECLARE` entries.
- Dependencies: percpu IRQs, clock framework, OF address/IRQ/clock helpers, CPU hotplug state registration.
- Integration role: exposes local timer PPIs as per-CPU clockevent devices, calibrates rate if not provided by clock framework, and updates frequency on CPU clock changes.
- Risks: calibration path depends on jiffies running; driver stores a single global `twd_base` and `twd_timer_rate`; timer availability and “always-on” behavior come from DT/clock wiring.
- Study notes: boot CPU setup may be deferred to `late_time_init` if calibration is needed.

## `sources/bpf-next/arch/arm/kernel/spectre.c`
- Purpose: sysfs reporting logic for Spectre v1/v2 mitigation state on ARM.
- Important symbols/config: `_unprivileged_ebpf_enabled()`, `spectre_v2_state`, `spectre_v2_methods`, `spectre_v2_update_state()`, `cpu_show_spectre_v1()`, `cpu_show_spectre_v2()`.
- Dependencies: BPF syscall config/sysctl state and spectre method enums from `asm/spectre.h`.
- Integration role: aggregates mitigation status/method across the system and formats user-visible strings for CPU vulnerability attributes.
- Risks: reporting downgrades v2 status to “Vulnerable” if unprivileged eBPF remains enabled even when a mitigation method exists.
- Study notes: v1 reporting is fixed text here; only v2 tracks dynamic state/method accumulation.

## `sources/bpf-next/arch/arm/kernel/stacktrace.c`
- Purpose: ARM stack walking and frame-pointer unwinding implementation, plus generic stack trace entry point.
- Important symbols/config: `unwind_frame()` under frame-pointer builds, `walk_stackframe()`, `arch_stack_walk()`, helper `frame_pointer_check()`, special handling for `call_with_stack`.
- Dependencies: entry-text detection, task stack helpers, optional kretprobe trampolines, `reboot.h` declaration for `call_with_stack`.
- Integration role: shared unwinder used by diagnostics, perf, `return_address()`, and generic stacktrace infrastructure.
- Risks: behavior differs between GCC-style and clang-style frame layouts; non-current task walking is refused on SMP without stronger guarantees; false-positive exception-frame detection is guarded but still delicate.
- Study notes: exception frames are represented by setting `ex_frame` and then pulling `ARM_pc` from a saved `pt_regs` on the next unwind step.

## `sources/bpf-next/arch/arm/kernel/suspend.c`
- Purpose: C-side CPU suspend/resume orchestration around the assembly suspend code.
- Important symbols/config: `cpu_suspend()`, `__cpu_suspend_save()`, early allocator `cpu_suspend_alloc_sp()`, external `cpu_resume_mmu`, `sleep_save_sp`; MMU and non-MMU variants.
- Dependencies: current `mm`, idmap page tables, graph tracer pause/unpause, `cpu_do_suspend()`/`cpu_do_resume()`, cache/outer-cache maintenance, MPIDR hash sizing.
- Integration role: wraps the suspend finisher call, ensures TTBR0/PAN prerequisites, restores MMU context after successful resume, and allocates the per-hash save-pointer stash used by assembly resume code.
- Risks: requires `idmap_pgd` under MMU; save-area cleaning to main memory is explicit because resume occurs with MMU off; suspend path interacts with tracing and PAN state.
- Study notes: `__cpu_suspend_save()` writes three header words first: physical idmap pgd, virtual SP, and physical resume function pointer, matching the assembly resume loader.
