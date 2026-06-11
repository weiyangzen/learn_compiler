## `sources/bpf-next/arch/x86/kernel/setup_percpu.c`
- Purpose: early x86 per-CPU area bring-up. Defines/export per-CPU CPU number and per-CPU base offset, allocates the first percpu chunk, populates offsets, and switches the boot CPU from early static data to real per-CPU storage.
- Important symbols/config: `cpu_number`, `this_cpu_off`, `__per_cpu_offset[]`; `PERCPU_FIRST_CHUNK_RESERVE` differs on `CONFIG_X86_64`; `pcpu_need_numa()` only on `CONFIG_X86_32`; allocator choice depends on `pcpu_chosen_fc`, `CONFIG_NUMA`, `CONFIG_X86_32/64`.
- Dependencies: generic percpu allocators (`pcpu_embed_first_chunk()`, `pcpu_page_first_chunk()`), early CPU/node topology (`early_cpu_to_node()`), APIC/NUMA early maps, GDT setup on 32-bit, page-table sync helpers.
- Integration role: foundational boot path for SMP, NUMA, APIC ID maps, node masks, and later per-CPU consumers; `switch_gdt_and_percpu_base()` is the point where boot CPU starts using final per-CPU state.
- Risks/study notes: allocation fallback/panic paths are critical; 32-bit NUMA chooses page allocator to avoid vmalloc sparsity; early per-CPU maps are explicitly nulled once copied, so later code must not depend on early arrays.

## `sources/bpf-next/arch/x86/kernel/sev_verify_cbit.S`
- Purpose: boot-time SEV validation of the reported C-bit position by checking encrypted memory across a temporary CR3 switch.
- Important symbols/config: only active under `CONFIG_AMD_MEM_ENCRYPT`; reads `sme_me_mask`, `sev_status`, writes `sev_check_data`, returns new page-table pointer in `%rax`.
- Dependencies: CR3/CR4 manipulation, `RDRAND`, global-page disable via `X86_CR4_PGE`, early boot identity of `sev_check_data`.
- Integration role: executes before switching to a new long-mode page table, acting as a hard gate against booting with incorrect memory-encryption metadata.
- Risks/study notes: on failure it intentionally destroys `%rsp` and halts forever to block progress/ROP; correctness depends on both page tables mapping the checked location consistently except for encryption semantics.

## `sources/bpf-next/arch/x86/kernel/shstk.c`
- Purpose: user shadow stack management for Intel CET, including enable/disable paths, signal-frame support, mapping syscall, clone/fork handling, and `arch_prctl`-style control.
- Important symbols/config: `ARCH_SHSTK_SHSTK`, `ARCH_SHSTK_WRSS`, `MSR_IA32_PL3_SSP`, `MSR_IA32_U_CET`, `SHSTK_DATA_BIT`, `SYSCALL_DEFINE3(map_shadow_stack)`, `shstk_prctl()`.
- Dependencies: CET CPU feature checks, FPU/MSR save-load discipline (`fpregs_lock_and_load()`), VMA shadow-stack support (`vm_mmap_shadow_stack()`), user access helpers like `write_user_shstk_64()`.
- Integration role: ties CET state into task lifetime (`reset_thread_features()`, `shstk_alloc_thread_stack()`, `shstk_free()`), signal delivery/return (`setup_signal_shadow_stack()`, `restore_signal_shadow_stack()`), and userspace memory mapping ABI.
- Risks/study notes: many paths assume strict SSP alignment and userspace address validity; `CLONE_VFORK` intentionally suppresses ownership/freeing; shadow-stack signal tokens use tagged data to prevent misinterpretation as return addresses; WRSS is gated on SHSTK being enabled.

## `sources/bpf-next/arch/x86/kernel/signal.c`
- Purpose: architecture-common x86 signal delivery/restart flow and signal-frame sizing, delegating actual frame layout to 32-bit/x32/64-bit helpers.
- Important symbols/config: `get_sigframe()`, `handle_signal()`, `arch_do_signal_or_restart()`, `max_frame_size`, `fpu_default_state_size`; dynamic altstack validation under `CONFIG_DYNAMIC_SIGFRAME`.
- Dependencies: FPU signal-state save/restore, PKRU handling, altstack helpers, restartable sequences (`rseq_signal_deliver()`), ABI selection flags (`SA_IA32_ABI`, `SA_X32_ABI`).
- Integration role: central dispatcher that computes stack placement, saves FP state, handles syscall restart semantics, and feeds `signal_32.c` / `signal_64.c`.
- Risks/study notes: altstack overflow intentionally returns bogus address to force SIGSEGV; PKRU is temporarily cleared so alternate stacks protected by pkeys remain writable; `max_frame_size` is a user-visible contract for stack sizing.

## `sources/bpf-next/arch/x86/kernel/signal_32.c`
- Purpose: 32-bit and IA32-compat signal frame setup/restore, including legacy `sigreturn` and `rt_sigreturn`, 32-bit sigcontext ABI marshaling, and compat `siginfo` ABI validation.
- Important symbols/config: `ia32_restore_sigcontext()`, `ia32_setup_frame()`, `ia32_setup_rt_frame()`, `SYSCALL32_DEFINE0(sigreturn)`, `SYSCALL32_DEFINE0(rt_sigreturn)`; `CONFIG_IA32_EMULATION` alters segment reload and compat types.
- Dependencies: compat user accessors, FPU restore/save helpers, VDSO return stubs, segment register helpers (`loadsegment`, `load_gs_index`), altstack compat helpers.
- Integration role: provides the 32-bit half of x86 signal ABI, called from common signal code when handling native x86_32 or 64-bit compat tasks.
- Risks/study notes: segment selector handling is ABI-sensitive and FRED-aware via `fixup_rpl()`; embedded return-code stubs are mostly historical but still exposed to debuggers; dense `static_assert`s protect siginfo size/alignment/offset ABI and flag any incompatible struct drift.

## `sources/bpf-next/arch/x86/kernel/signal_64.c`
- Purpose: 64-bit and x32 signal frame setup/restore, including SS fixups for old userspace/CRIU behavior and shadow-stack integration.
- Important symbols/config: `force_valid_ss()`, `restore_sigcontext()`, `x64_setup_rt_frame()`, `SYSCALL_DEFINE0(rt_sigreturn)`, x32-specific `x32_setup_rt_frame()` / `x32_rt_sigreturn()`; `frame_uc_flags()` sets `UC_FP_XSTATE`, `UC_SIGCONTEXT_SS`, `UC_STRICT_RESTORE_SS`.
- Dependencies: common signal frame placement, FPU restore/save, shadow-stack hooks, x32 compat siginfo conversion, segment loading for x32.
- Integration role: implements the native 64-bit signal ABI and x32 variant, including restorer handling and siginfo/ucontext population.
- Risks/study notes: x86-64 requires `SA_RESTORER`; shadow-stack setup/restore failure converts signal delivery/return into bad-frame behavior; SS restoration intentionally relaxes strictness for compatibility unless `UC_STRICT_RESTORE_SS` is set; ABI layout is guarded by `static_assert`s.

## `sources/bpf-next/arch/x86/kernel/smp.c`
- Purpose: core SMP runtime interrupt/reboot helpers and exported `smp_ops` implementation for stopping CPUs and servicing SMP IPIs.
- Important symbols/config: `native_stop_other_cpus()`, `sysvec_reboot`, `sysvec_reschedule_ipi`, `sysvec_call_function`, `sysvec_call_function_single`, global `smp_ops`; boot param `nonmi_ipi`.
- Dependencies: APIC IPI send/EOI, NMI registration, virtualization emergency shutdown, `cpus_stop_mask`, kexec helpers.
- Integration role: provides architecture hooks used by reboot/kexec/hotplug and generic SMP call-function/reschedule infrastructure.
- Risks/study notes: stop logic is intentionally best-effort and races with late-arriving NMIs; kexec path has special handling for offline CPUs in `mwait_play_dead()`; disabling local APIC happens only after stop attempts and local machine-check cleanup.

## `sources/bpf-next/arch/x86/kernel/smpboot.c`
- Purpose: AP bring-up, CPU topology construction, warm-reset vector management, scheduler topology definition, and CPU hotplug dead/online transitions.
- Important symbols/config: `start_secondary()`, `native_kick_ap()`, `do_boot_cpu()`, `set_cpu_sibling_map()`, `build_sched_topology()`, `native_smp_prepare_cpus()`, `native_play_dead()`; `cpu_init_udelay=` early param; large `CONFIG_HOTPLUG_CPU`, `CONFIG_NUMA`, `CONFIG_X86_64` split.
- Dependencies: APIC wakeup methods, real-mode trampoline, microcode load, CPUHP synchronization, NUMA SLIT/node topology, percpu cpumasks, cpuidle/mwait.
- Integration role: this is the main x86 SMP boot/hotplug orchestration layer bridging firmware/APIC reality with scheduler topology and generic CPU hotplug state machines.
- Risks/study notes: many paths are architecture- and vendor-specific; warm-reset vector bookkeeping must stay balanced; topology matching has subtle AMD/Intel SNC/COD logic; hot-unplug must preserve interrupt/vector correctness before APIC soft disable; `mwait_play_dead()` has explicit kexec escape logic.

## `sources/bpf-next/arch/x86/kernel/stacktrace.c`
- Purpose: kernel and user stack walking for x86, including a “reliable” kernel walk variant and simple user frame-pointer traversal.
- Important symbols/config: `arch_stack_walk()`, `arch_stack_walk_reliable()`, `arch_stack_walk_user()`, `copy_stack_frame()`.
- Dependencies: unwind API (`unwind_start()`, `unwind_next_frame()`), `pt_regs`, user access checks, frame-pointer based user ABI.
- Integration role: backend for generic stacktrace/debugging facilities and reliability-sensitive callers.
- Risks/study notes: reliable walking rejects user-mode terminal regs, kernel interrupt frames under frame pointers, unwind errors, and unknown/generated text; user walking is intentionally conservative and depends on userspace frame-pointer chaining.

## `sources/bpf-next/arch/x86/kernel/static_call.c`
- Purpose: x86 text patching backend for static calls, converting call sites and trampolines among `CALL`, `NOP`, `JMP`, `RET`, and conditional-branch forms.
- Important symbols/config: `arch_static_call_transform()`, `__static_call_transform()`, `__static_call_update_early()`, optional `__static_call_fixup()` under `CONFIG_MITIGATION_RETHUNK`; signature bytes `tramp_ud`, `xor5rax`, `warninsn`.
- Dependencies: text patching (`text_poke_early`, `smp_text_poke_single`), call thunk translation, rethunk policy, boot-time code generation helpers.
- Integration role: low-level implementation behind generic static-call infrastructure, with special instruction encodings for null returns and warning trampolines.
- Risks/study notes: validation is strict and BUGs on unexpected opcodes because corruption here is fatal; boot/module-init paths use early patching while runtime uses synchronized text poke; trampoline signature matching is binary-format-sensitive.

## `sources/bpf-next/arch/x86/kernel/step.c`
- Purpose: ptrace/debugger single-step and block-step control, including TF/BTF bookkeeping and instruction inspection for `popf`/`iret`-style TF changes.
- Important symbols/config: `convert_ip_to_linear()`, `is_setting_trap_flag()`, `enable_single_step()`, `set_task_blockstep()`, `user_enable_single_step()`, `user_disable_single_step()`.
- Dependencies: pt_regs flags, debugctl MSR access, LDT decoding when `CONFIG_MODIFY_LDT_SYSCALL`, remote memory read via `access_process_vm()`.
- Integration role: mediates debugger-facing stepping semantics across syscall boundaries and hardware debug state.
- Risks/study notes: logic must distinguish user-set TF from debugger-forced TF (`TIF_FORCED_TF`); block stepping is only safe when task cannot race running on another CPU; opcode scanning is heuristic and intentionally limited to TF-affecting cases.

## `sources/bpf-next/arch/x86/kernel/sys_ia32.c`
- Purpose: IA32/compat syscall wrappers on x86-64 for 32-bit argument layouts and structure translation.
- Important symbols/config: 64-bit offset wrappers (`ia32_truncate64`, `ia32_pread64`, etc.), compat stat translators (`cp_stat64()` and `ia32_*stat64`), `ia32_mmap`, `ia32_clone`; many are under `CONFIG_IA32_EMULATION`.
- Dependencies: generic `ksys_*` helpers, VFS stat APIs, compat syscall macros, user access helpers, `kernel_clone()`.
- Integration role: preserves 32-bit userspace ABI on x86-64 by widening split arguments and translating compat structs.
- Risks/study notes: endian assumption is explicit for split low/high argument packing; `cp_stat64()` is ABI-critical and manually writes every field; `ia32_mmap` validates page alignment of `offset`.

## `sources/bpf-next/arch/x86/kernel/sys_x86_64.c`
- Purpose: native x86-64 `mmap` syscall wrapper plus architecture-specific unmapped-area selection and address-alignment policy.
- Important symbols/config: `SYSCALL_DEFINE6(mmap)`, `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, `get_align_mask()`, `get_align_bits()`, boot param `align_va_addr=`.
- Dependencies: `va_align` policy state, hugepage helpers, 32-bit compat detection, `vm_unmapped_area()`, shadow-stack VM flags.
- Integration role: controls mmap placement policy for bottom-up/top-down allocation, MAP_32BIT, MAP_ABOVE4G, hugepage alignment, and shadow-stack guard-page gaps.
- Risks/study notes: alignment behavior is architecture-specific ASLR/per-boot-ASLR logic; `VM_SHADOW_STACK` gets a one-page guard gap; top-down path explicitly falls back to bottom-up on failure to reduce user-visible mmap breakage.

## `sources/bpf-next/arch/x86/kernel/tboot.c`
- Purpose: runtime support for Intel TXT/tboot measured launch, shutdown, sleep hooks, protected DMAR retrieval, and debugfs log exposure.
- Important symbols/config: `tboot_probe()`, `tboot_shutdown()`, `tboot_sleep()`, `tboot_get_dmar_table()`, late init hook `tboot_late_init()`; gated by `CONFIG_ACPI_SLEEP` and `CONFIG_DEBUG_FS` for some features.
- Dependencies: boot params `tboot_addr`, fixmap/ioremap, e820, custom page tables for tboot shutdown trampoline, ACPI FADT/FACS data, CPU hotplug state hook.
- Integration role: optional measured-launch bridge between normal kernel runtime and tboot-provided shutdown/sleep services, plus DMA-protected DMAR access.
- Risks/study notes: custom page-table creation is low-level and failure panics; shutdown path switches CR3 and should not return; TXT heap walking in `tboot_get_dmar_table()` relies on packed binary layout and leaves mapping live intentionally.

## `sources/bpf-next/arch/x86/kernel/time.c`
- Purpose: minimal x86 timer-init glue for legacy PIT/HPET paths, late TSC init, and VDSO clocksource sanity checks.
- Important symbols/config: `hpet_time_init()`, `time_init()`, `clocksource_arch_init()`, `profile_pc()`.
- Dependencies: IRQ 0 registration, HPET/PIT init helpers, `x86_init.irqs` mode selection, `tsc_init()`, WAITPKG delay optimization.
- Integration role: defers final timer setup to a late init stage where ioremap is available and validates whether a clocksource can back VDSO.
- Risks/study notes: VDSO support is disabled if a clocksource exposes anything other than a 64-bit mask; legacy timer IRQ is requested unconditionally because HPET legacy replacement also uses it.

## `sources/bpf-next/arch/x86/kernel/tls.c`
- Purpose: x86 TLS GDT slot management for `set_thread_area`/`get_thread_area` and regset export/import.
- Important symbols/config: `do_set_thread_area()`, `do_get_thread_area()`, `set_tls_desc()`, `tls_desc_okay()`, `regset_tls_*()`; uses `GDT_ENTRY_TLS_MIN/MAX`.
- Dependencies: descriptor helpers (`fill_ldt`, `desc_empty`, `get_desc_base/limit`), user_desc ABI, current-thread GDT reload, nospec array indexing.
- Integration role: implements legacy TLS ABI and ptrace/regset exposure for per-thread TLS descriptors.
- Risks/study notes: descriptor validation rejects 16-bit TLS, code segments, and non-present segments; special-case acceptance of “all zero” descriptors preserves historical userspace expectations; x86_64 must refresh live segment registers if the current selector was modified.

## `sources/bpf-next/arch/x86/kernel/tls.h`
- Purpose: private declarations for TLS regset callbacks used within x86 kernel code.
- Important symbols/config: `regset_tls_active`, `regset_tls_get`, `regset_tls_set`.
- Dependencies: `linux/regset.h`.
- Integration role: thin internal header that exposes TLS regset hooks without re-declaring implementation details.
- Risks/study notes: header guard is unusual in that only the `#ifndef` is shown here; visible content is minimal and ABI-neutral.

## `sources/bpf-next/arch/x86/kernel/trace.c`
- Purpose: OSNOISE tracer registration glue for x86/APIC interrupt tracepoints.
- Important symbols/config: `osnoise_arch_register()`, `osnoise_arch_unregister()`; only built for `CONFIG_OSNOISE_TRACER && CONFIG_X86_LOCAL_APIC`, with additional optional tracepoints under `CONFIG_SMP`, `CONFIG_IRQ_WORK`, thermal/MCE configs.
- Dependencies: irq-vector tracepoints from `asm/trace/irq_vectors.h`, osnoise tracing callbacks.
- Integration role: maps x86 interrupt entry/exit tracepoints into generic osnoise IRQ accounting.
- Risks/study notes: registration unwind is manual and order-sensitive; compile-time feature matrix changes which labels/unregister paths are valid, so maintenance errors here are easy.

## `sources/bpf-next/arch/x86/kernel/trace_clock.c`
- Purpose: exposes a raw x86 trace clock based directly on the ordered TSC.
- Important symbols/config: `trace_clock_x86_tsc()`.
- Dependencies: `rdtsc_ordered()`, trace clock API.
- Integration role: optional high-resolution tracing clock source for x86 that returns cycle counts rather than nanoseconds.
- Risks/study notes: callers must understand it is not time-normalized; ordering is provided by `rdtsc_ordered()` rather than plain `RDTSC`.

## `sources/bpf-next/arch/x86/kernel/traps.c`
- Purpose: main x86 trap/exception handling implementation covering #DE/#UD/#GP/#DB/#DF/#NM/#XF/#VE and related warning/BUG decoding paths.
- Important symbols/config: `decode_bug()`, `handle_bug()`, `do_trap*()`, `exc_general_protection`, `exc_invalid_op`, `exc_debug_*`, `math_error()`, `trap_init()`; many config-dependent paths for `CONFIG_X86_64`, `CONFIG_VMAP_STACK`, `CONFIG_AMD_MEM_ENCRYPT`, `CONFIG_INTEL_TDX_GUEST`, `CONFIG_X86_FRED`, `CONFIG_X86_ESPFIX64`.
- Dependencies: IDT/FRED entry macros, notifier chains, kprobes/kgdb/uprobes, FPU/xstate, SEV-ES VC init, VDSO/vsyscall/vm86 helpers, insn decoder, text patching/static call warning encodings.
- Integration role: central architecture exception dispatch and diagnostic layer, connecting low-level CPU faults to fixups, signals, warnings, oopses, and virtualization-specific recovery.
- Risks/study notes: this file is full of correctness-sensitive entry-context distinctions; `decode_bug()` is tightly coupled to binary instruction encodings from other subsystems; #GP/#DB/#DF paths contain compatibility and exploit-mitigation logic; TDX/SEV/FRED paths add additional entry assumptions that future entry-code changes must preserve.
