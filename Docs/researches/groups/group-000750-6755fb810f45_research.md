## `sources/bpf-next/arch/loongarch/kernel/signal.c`
- Implements LoongArch signal delivery/return: builds `rt_sigframe`, saves/restores GPR state plus optional FP/LSX/LASX/LBT extended contexts, and handles syscall restart semantics in `arch_do_signal_or_restart()`.
- Key structures are `extctx_layout` and `_ctx_layout`, which describe stacked optional context blocks tagged by `sctx_info.magic/size`; `setup_extcontext()` decides which blocks exist based on `SC_USED_FP`, CPU features, and thread “context live” state.
- Important save/restore paths are `protected_save_*_context()` / `protected_restore_*_context()`, which serialize against lazy ownership with `lock_fpu_owner()` / `lock_lbt_owner()`, use hardware save/restore helpers when current task owns the unit, and fall back to copying `current->thread.*`.
- `parse_extcontext()` is ABI-relevant: it walks user-provided extension records by magic/size, rejects short or unknown records with `-EINVAL`, and drives `restore_sigcontext()` feature restoration order (`LASX` before `LSX` before plain `FPU`, plus optional `LBT`).
- Risks/study notes: error paths are subtle because `err` is OR-aggregated across many `__get_user/__put_user` calls; `fcsr_pending()` can convert a restored FP state into a forced `SIGFPE`; and context ordering/size/alignment here is part of the user-visible signal frame ABI.

## `sources/bpf-next/arch/loongarch/kernel/smp.c`
- Provides LoongArch SMP bring-up, IPI transport, CPU topology masks, hotplug hooks, and TLB shootdown helpers.
- Core globals are CPU logical/physical maps, `cpu_sibling_map`, `cpu_llc_shared_map`, `cpu_core_map`, `cpu_foreign_map`, plus per-CPU `cpu_state`; `calculate_cpu_foreign_map()` picks one representative sibling per core to reduce broadcast traffic.
- IPI plumbing is hardware-specific: `csr_mail_send()` uses mailbox IOCSR registers, `ipi_write_action()` sends IPI actions, `loongson_ipi_interrupt()` decodes `SMP_RESCHEDULE`, `SMP_CALL_FUNCTION`, `SMP_IRQ_WORK`, and `SMP_CLEAR_VECTOR`.
- Boot flow spans `loongson_smp_setup()`, `loongson_prepare_cpus()`, `loongson_boot_secondary()`, `start_secondary()`, and `__cpu_up()`; topology masks are finalized as secondaries come online.
- Risks/study notes: `cpu_starting` / `cpu_running` completions are global rather than per-CPU, so ordering assumptions matter; hotplug clears sibling/LLC state and spins in `idle_play_dead()` waiting for mailbox wakeup; TLB flush routines optimize the single-mm-user case by clearing remote `cpu_context()` state instead of broadcasting.

## `sources/bpf-next/arch/loongarch/kernel/stacktrace.c`
- Exposes kernel and user stack walking entry points for the architecture.
- `arch_stack_walk()` seeds an unwind from either live registers or synthesized `dummyregs`; `arch_stack_walk_reliable()` is stricter and returns `-EINVAL` on null/invalid addresses, consumer rejection, or unwind engine errors.
- User backtraces are frame-pointer based: `arch_stack_walk_user()` follows `regs->regs[22]`, and `copy_stack_frame()` safely copies a `struct stack_frame` from user memory with `pagefault_disable()` and monotonic-FP validation.
- Dependencies are the generic stacktrace API plus arch unwind helpers from `<asm/unwind.h>` and saved register accessors like `thread_saved_fp()` / `thread_saved_ra()`.
- Study note: reliability depends on the selected unwind backend; user walking does not decode instructions, it only trusts frame chain layout and alignment.

## `sources/bpf-next/arch/loongarch/kernel/switch.S`
- Assembly context switch routine `__switch_to()` saves/restores kernel non-scratch state between tasks.
- It stores current `PRMD`, scheduler return metadata (`THREAD_SCHED_RA`, `THREAD_SCHED_CFA`), saves callee-preserved CPU state via `cpu_save_nonscratch`, then restores the next task with `cpu_restore_nonscratch`.
- On non-SMP stack protector builds it refreshes `__stack_chk_guard` from the next task’s canary slot.
- It also recomputes the saved stack pointer using `_THREAD_SIZE` and `set_saved_sp`, then restores the next task’s `THREAD_CSRPRMD`.
- ABI relevance: offsets from `asm-offsets.h` and `TASK_STRUCT_OFFSET` must stay synchronized with C thread/task layout.

## `sources/bpf-next/arch/loongarch/kernel/syscall.c`
- Defines LoongArch syscall entry handling and the architecture syscall table.
- `SYSCALL_DEFINE6(mmap)` and `mmap2` validate offset alignment and translate to `ksys_mmap_pgoff()` with different shift conventions.
- `sys_call_table[]` is populated from `asm/syscall_table_32.h` or `_64.h`; `do_syscall()` reads syscall number from `regs->regs[11]`, records restart state in `regs->regs[0]`, advances `csr_era`, saves original `a0`, and dispatches through a nospec-bounded table lookup.
- Entry/exit integration uses `syscall_enter_from_user_mode()`, `add_random_kstack_offset()`, and `syscall_exit_to_user_mode()`.
- Study note: LoongArch uses `regs->regs[4]` as both argument/return register and as temporary error default `-ENOSYS`; signal restart code in `signal.c` relies on the restart flag convention here.

## `sources/bpf-next/arch/loongarch/kernel/sysrq.c`
- Registers a LoongArch-specific SysRq action to dump TLB state.
- `sysrq_handle_tlbdump()` runs `sysrq_tlbdump_single()` locally and, under `CONFIG_SMP`, schedules work that calls `smp_call_function()` to dump on other CPUs.
- A global `show_lock` serializes multi-CPU log output around `dump_tlb_regs()` and `dump_tlb_all()`.
- Integration is through `register_sysrq_key('x', &sysrq_tlbdump_op)` in `arch_initcall`.
- Risk: workqueue-based remote dumping is asynchronous relative to the local CPU’s output, so cross-CPU ordering is best-effort.

## `sources/bpf-next/arch/loongarch/kernel/time.c`
- Implements the constant counter clocksource and per-CPU clockevent device backed by LoongArch timer CSRs.
- `constant_clockevent_init()` wires a per-CPU `clock_event_device`, requests the timer IRQ once, registers CPU hotplug start/dying callbacks, syncs counters, and computes `lpj_fine`.
- State transitions (`constant_set_state_oneshot/periodic/shutdown`) update `LOONGARCH_CSR_TCFG` under `state_lock`; `constant_timer_interrupt()` clears `CSR_TINTCLR_TI` and calls the per-CPU event handler.
- `constant_clocksource_init()` registers a 64-bit continuous clocksource and `sched_clock`; `time_init()` picks `const_clock_freq`, initializes offset synchronization via `CNTC`, and calls `pv_time_init()`.
- Risks/study notes: `timer_irq_installed` is a plain static flag, so initialization ordering assumes serialized bring-up; `init_offset`/`sync_counter()` are central to cross-CPU counter alignment.

## `sources/bpf-next/arch/loongarch/kernel/topology.c`
- Minimal topology helper file: currently only exposes hotplug eligibility.
- Under `CONFIG_HOTPLUG_CPU`, `arch_cpu_is_hotpluggable(int cpu)` returns `!io_master(cpu)`.
- Dependency is `io_master()` from LoongArch boot/topology support.
- Integration role is policy: CPUs marked I/O masters are protected from generic CPU hotplug.
- Study note: no topology discovery logic lives here; it is separated into SMP setup and firmware parsing elsewhere.

## `sources/bpf-next/arch/loongarch/kernel/traps.c`
- Central exception/interrupt handling implementation for native LoongArch, including trap dispatch tables, register dumps, lazy FP/SIMD/LBT enable, vector setup, and exception-specific signal translation.
- `exception_table[]` maps hardware exception codes to handlers like `handle_tlb_load`, `handle_sys`, `handle_bp`, `handle_lsx`, etc.; `trap_init()` copies handlers into the exception vector area via `set_handler()`.
- Diagnostics are extensive: `show_stacktrace()`, `show_code()`, `__show_regs()`, and CSR pretty-printers decode `CRMD`, `PRMD`, `EUEN`, `ECFG`, `ESTAT`; `die()` coordinates notifier, oops, kexec, panic, and task death paths.
- Fault handlers implement architecture semantics: `do_ale()` optionally emulates unaligned access, `do_bp()` routes kgdb/kprobe/uprobe breakpoints and BUG traps, `do_bce()` synthesizes bounds info from decoded instructions, `do_fpe()` converts FCSR causes to `SIGFPE`, `do_fpu/do_lsx/do_lasx/do_lbt()` lazily claim auxiliary state.
- Risks/study notes: many handlers temporarily enable local IRQs depending on prior privilege state; correctness depends on matching CSR/exception encoding macros, unwind support, and helper routines like `fixup_exception()`, `emulate_load_store_insn()`, and `own_fpu_inatomic()`.

## `sources/bpf-next/arch/loongarch/kernel/unaligned.c`
- Emulates unaligned load/store instructions in software for both GPR and FPR accesses.
- `read_fpr()` / `write_fpr()` are large switch-based register shims that move scalar FP register contents to/from GPRs using inline assembly, with 32-bit and 64-bit variants.
- `emulate_load_store_insn()` decodes LoongArch instruction formats (`reg2i12`, `reg2i14`, `reg3`) to determine width, sign extension, FP-vs-GPR destination, and load/store direction; it then uses `unaligned_read()` / `unaligned_write()`.
- Successful emulation updates the destination register or FPR state, increments optional debugfs counters, and advances `regs` with `compute_return_era()`.
- Risks/study notes: only a subset of opcodes is handled; unsupported patterns fall through to `SIGBUS`; FP register access depends on whether the task currently owns the FPU versus only having thread-saved state.

## `sources/bpf-next/arch/loongarch/kernel/unwind.c`
- Provides the generic “guess” unwinder primitive `default_next_frame()`.
- It linearly scans words on the current stack segment, treating any kernel text address as a potential return PC after passing through `unwind_graph_addr()` for ftrace graph adjustments.
- If a stack segment ends, it jumps to `info->next_sp` and repeats while `get_stack_info()` can classify the next segment.
- Dependencies are minimal: `struct unwind_state`, stack metadata, and `__kernel_text_address()`.
- Study note: this is heuristic rather than reliable; it is used directly by the guess backend and as fallback by the prologue unwinder.

## `sources/bpf-next/arch/loongarch/kernel/unwind_guess.c`
- Wraps the generic guess unwinder as a selectable arch unwind backend.
- `unwind_start()` seeds state via `__unwind_start()` and skips one frame if the starting PC is not kernel text.
- `unwind_next_frame()` is just `default_next_frame()`, and `unwind_get_return_address()` delegates to `__unwind_get_return_address()`.
- Integration is via exported symbols used by stacktrace/trap code.
- Study note: this backend makes no attempt at reliability beyond “scan for plausible kernel PCs”.

## `sources/bpf-next/arch/loongarch/kernel/unwind_orc.c`
- Full ORC unwinder backend for LoongArch, including vmlinux/module lookup, lookup-table acceleration, fallback handling for generated code, and frame reconstruction logic.
- Key pieces are `orc_find()`, `__orc_find()`, module/ftrace special cases, `unwind_init()` table validation plus `orc_lookup[]` precomputation, and `unwind_next_frame()` which interprets `struct orc_entry` fields (`sp_reg`, `fp_reg`, `ra_reg`, `type`).
- `bt_address()` remaps return PCs from per-CPU exception handler copies or vector slots back to canonical function text, which is important for meaningful backtraces through exception stubs.
- Module support sorts `.orc_unwind_ip`/`.orc_unwind` pairs together in `unwind_module_init()` so binary search works after load.
- Risks/study notes: if no ORC entry exists, it falls back to a fake frame-pointer rule and marks the unwind unreliable; stack bounds checking is explicit via `stack_access_ok()`; lookup corruption disables the unwinder early.

## `sources/bpf-next/arch/loongarch/kernel/unwind_prologue.c`
- Alternative unwinder that reconstructs frames by scanning function prologues instead of using ORC metadata.
- `unwind_by_prologue()` looks for stack allocation instructions and `$ra` saves between function start and current PC, then derives prior `pc`/`sp`; leaf/no-frame cases are handled specially for the first frame.
- `fix_exception()` and `fix_ftrace()` detect exception vector hint sites and ftrace entry peculiarities, letting `unwind_state_fixup()` reset state when a trap frame boundary is reached.
- `next_frame()` also understands IRQ stack transitions using `struct pt_regs` at `info->next_sp`.
- Risks/study notes: correctness depends on recognizable compiler-generated prologues and symbol size/offset data from `kallsyms_lookup_size_offset()`; non-text starting PCs force fallback to the guess unwinder.

## `sources/bpf-next/arch/loongarch/kernel/uprobes.c`
- LoongArch uprobe/uretprobe backend: instruction validation, XOL setup, single-step/simulation hooks, and return-address hijacking.
- `arch_uprobe_analyze_insn()` rejects misaligned addresses and unsupported instructions, chooses between simulation (`ixol[0]=nop`, `simulate=true`) and direct execute-out-of-line, and always appends `UPROBE_XOLBP_INSN`.
- `arch_uprobe_pre_xol()` / `post_xol()` / `abort_xol()` save and restore `current->thread.trap_nr` around XOL execution and redirect `regs->csr_era`.
- `arch_uprobe_skip_sstep()` uses `arch_simulate_insn()` when the original instruction must be simulated instead of executed out-of-line.
- Study note: trap-number sentinel `UPROBE_TRAP_NR` is part of control flow; `arch_uprobe_xol_was_trapped()` returns false only when the sentinel survives.

## `sources/bpf-next/arch/loongarch/kernel/vdso.c`
- Sets up LoongArch VDSO mapping metadata and installs VVAR/VDSO pages into new processes.
- `vdso_info` records the embedded image range, special mapping callbacks, and `offset_sigreturn`; `vdso_mremap()` keeps `mm->context.vdso` in sync after remap.
- `init_vdso()` validates alignment, fills per-CPU `vdso_k_arch_data->pdata[cpu].node`, computes image size, and builds the `pages[]` array from PFNs covering `vdso_start..vdso_end`.
- `arch_setup_additional_pages()` allocates a randomized high mapping window, installs VVAR first with `vdso_install_vvar_mapping()`, then the executable `[vdso]` code mapping via `_install_special_mapping()`.
- ABI/study note: `mm->context.vdso` is later used by signal delivery to locate `sigreturn` trampoline code.

## `sources/bpf-next/arch/loongarch/kernel/vmlinux.lds.S`
- Linker script for the LoongArch kernel image, including PE/COFF alignment for EFI, section layout, relocation tables, and ORC unwind table placement.
- Important configuration branches: `CONFIG_32BIT` changes `PHYSADDR_MASK`; `CONFIG_SMP` adds `PERCPU_SECTION`; `CONFIG_RELR`, `CONFIG_RELOCATABLE`, and `CONFIG_EFI_STUB` add specialized sections/symbols.
- The script places text/init/data/BSS with large `PECOFF_SEGMENT_ALIGN`, defines `_text/_stext/_etext`, init boundaries, and emits `.altinstructions`, `.rela.dyn`, `.relr.dyn`, `.la_abs`, `ORC_UNWIND_TABLE`, and debug sections.
- `BSS_FIRST_SECTIONS` forces `.bss..swapper_pg_dir` to the start of `.bss` for 64K alignment, which is architecture/MMU relevant.
- Study note: unwind, relocation, EFI, and page-table assumptions all depend on exact section ordering here.

## `sources/bpf-next/arch/loongarch/kvm/Kconfig`
- Defines LoongArch KVM availability and dependencies.
- `config KVM` requires `AS_HAS_LVZ_EXTENSION && 64BIT` and selects generic KVM capabilities such as IRQ routing, IRQ chip, MSI, dirty-log helpers, MMIO, and optional guest perf events.
- Integration role is build gating: no LoongArch KVM code is enabled without hardware virtualization support and 64-bit mode.
- Study note: feature selection implies the implementation relies heavily on generic KVM core infrastructure rather than being fully standalone.

## `sources/bpf-next/arch/loongarch/kvm/Makefile`
- Builds the LoongArch KVM module/object set.
- `obj-$(CONFIG_KVM) += kvm.o` defines the aggregate target; `obj-y += switch.o` always builds the assembly world-switch object for the directory.
- `kvm-y` lists main functional units: exit handling, interrupt/MMU/timer/TLB/vCPU/vm code, three interrupt-controller devices, and irqfd glue.
- `CFLAGS_exit.o += $(call cc-disable-warning, override-init)` suppresses a specific compiler warning for `exit.c`.
- Study note: build composition shows interrupt-controller emulation is a first-class part of the in-kernel KVM implementation.

## `sources/bpf-next/arch/loongarch/kvm/exit.c`
- Main guest-exit emulation logic: CPUCFG/CSR/IOCSR emulation, idle/hypercall handling, MMIO emulation, exception dispatch, and lazy auxiliary unit loading requests.
- Key decode paths are `kvm_trap_handle_gspr()` for privileged instruction exits, `kvm_emu_mmio_read/write()` for data faults that become MMIO, and `kvm_handle_fault()` which indexes `kvm_fault_tables[]` by exception code.
- IOCSR emulation bridges to `KVM_IOCSR_BUS`; MMIO emulation bridges to `KVM_MMIO_BUS`; both can complete in-kernel or return `KVM_EXIT_LOONGARCH_IOCSR` / `KVM_EXIT_MMIO` to userspace.
- Hypercall support distinguishes in-kernel service calls, user service exits (`KVM_EXIT_HYPERCALL`), PV IPI, PV steal-time notify, and SW debug exits.
- Risks/study notes: PC update/rollback is delicate; some handlers decrement `pc` or rely on `update_pc()` ordering; unsupported cases often inject `EXCCODE_INE`; CSR support depends on `get_gcsr_flag()` classification from `main.c`.

## `sources/bpf-next/arch/loongarch/kvm/intc/dmsintc.c`
- Implements a KVM device for LoongArch DMSINTC/MSI message interrupt routing.
- `dmsintc_inject_irq()` drains per-vCPU `vector_map[]` atomics into guest hardware CSR ISR registers (`ISR0..ISR3`); `dmsintc_deliver_msi_to_vcpu()` maps MSI vectors to `INT_AVEC`.
- `dmsintc_set_irq()` decodes target CPU and vector from the MSI message address using `AVEC_*` shifts/masks and forwards to the target vCPU.
- Device attributes in `kvm_dmsintc_ctrl_access()` configure message base/size once and derive `cpu_mask` from the base address bit layout.
- Risk: `vector[]` locals are not initialized before conditional assignment in `dmsintc_inject_irq()`, so any zero `old` path leaves an uninitialized element later tested; that is a concrete correctness issue visible here.

## `sources/bpf-next/arch/loongarch/kvm/intc/eiointc.c`
- Emulates the LoongArch EIOINTC external interrupt controller as IOCSR-mapped KVM devices, with both normal and virtual-extension register spaces.
- Core state update helpers are `eiointc_set_sw_coreisr()`, `eiointc_update_irq()`, and `eiointc_update_sw_coremap()`, which translate IRQ status plus guest-programmed core/IP routing into per-vCPU pending host interrupts (`INT_HWI0 + ipnum`).
- `kvm_eiointc_read/write()` expose hardware register ranges like `NODETYPE`, `IPMAP`, `ENABLE`, `COREISR`, `COREMAP`; `kvm_eiointc_virt_read/write()` expose virtual extension feature/config registers.
- KVM device attrs support controller init/load-finished and raw register state migration via `KVM_DEV_LOONGARCH_EXTIOI_*` groups.
- Risks/study notes: encoding modes (`EIOINTC_ENABLE_INT_ENCODE`, `CPU_ENCODE`) change how `ipmap/coremap` bytes are interpreted; many updates happen under one spinlock and may reroute live interrupts.

## `sources/bpf-next/arch/loongarch/kvm/intc/ipi.c`
- Emulates the LoongArch IOCSR-based IPI/mailbox block for guests.
- State lives in `vcpu->arch.ipi_state` with `status`, `en`, `set`, `clear`, and mailbox buffers; `ipi_set()` / `ipi_clear()` update state and inject/deassert `LARCH_INT_IPI`.
- `mail_send()`, `any_send()`, and `send_ipi_data()` implement the different guest-visible send mechanisms, including byte-mask semantics in bits 27..30.
- `kvm_ipi_read/write()` back a KVM IOCSR device; device attrs allow direct register get/set for migration or userspace control.
- Risks/study notes: register accesses assume 4- or 8-byte payloads; the code logs but largely tolerates malformed offsets/lengths; mailbox and status operations are only spinlock-protected per target vCPU.

## `sources/bpf-next/arch/loongarch/kvm/intc/pch_pic.c`
- Emulates the Loongson PCH PIC and routes legacy line interrupts or MSI-expanded vectors onward to EIOINTC/DMSINTC.
- Interrupt state is tracked with `irr`, `isr`, `mask`, `edge`, `polarity`, `htmsi_en`, `route_entry[]`, and `htmsi_vector[]`; `pch_pic_update_irq()` decides when a line becomes active and forwards to `eiointc_set_irq()`.
- `pch_msi_set_irq()` chooses DMSINTC delivery when the platform exposes message interrupts and the MSI address falls in the configured DMSINTC window; otherwise it forwards MSI data as an EIOINTC vector.
- `kvm_pch_pic_read/write()` expose MMIO register behavior; attrs support initialization and direct register migration access.
- Study note: only a subset of hardware behavior is modeled; comments explicitly say auto control and route-entry handling are mostly fixed/defaulted.

## `sources/bpf-next/arch/loongarch/kvm/interrupt.c`
- Handles delivery and clearing of guest interrupts/exceptions from KVM-maintained pending bitmaps into guest-visible CSRs.
- `priority_to_irq[]` maps internal priority indices to guest CSR interrupt bits; `kvm_irq_deliver()` / `kvm_irq_clear()` update `ESTAT` or `GINTC`, with special handling for timer inversion and message interrupts.
- `kvm_deliver_intr()` drains `irq_clear` then `irq_pending`; `kvm_pending_timer()` is a simple bitmap test.
- `_kvm_deliver_exception()` writes `BADV`, `BADI`, `PRMD`, `CRMD`, `ERA`, `ESTAT`, and computes vector offset from `EENTRY` plus `ECFG.VS`.
- Study note: comments clarify that only a small exception subset is software-injected; most guest exceptions are expected to arise directly in guest mode hardware execution.

## `sources/bpf-next/arch/loongarch/kvm/irqfd.c`
- Connects generic KVM irq routing / irqfd infrastructure to LoongArch in-kernel interrupt controllers.
- `kvm_set_pic_irq()` maps IRQCHIP routes directly to `pch_pic_set_irq()`, while `kvm_set_msi()` forwards MSI routes through `pch_msi_set_irq()`.
- `kvm_set_routing_entry()` populates per-route callbacks and validates pin ranges; `kvm_arch_set_irq_inatomic()` mirrors the same behavior for atomic injection paths.
- `kvm_arch_intc_initialized()` delegates to generic `kvm_arch_irqchip_in_kernel()`.
- Study note: this file is intentionally thin glue; actual routing semantics live in `pch_pic.c` and related controller emulators.

## `sources/bpf-next/arch/loongarch/kvm/main.c`
- Global LoongArch KVM initialization: guest CSR classification, per-CPU VMCS/context allocation, virtualization enable/disable, VPID management, and device registration.
- `gcsr_flag[]` distinguishes hardware-backed vs software-emulated guest CSRs; `kvm_init_gcsr_flag()` explicitly enumerates both sets, including optional message-interrupt CSRs.
- `kvm_check_vpid()` and `kvm_update_vpid()` manage per-CPU guest TLB tag reuse and trigger global TLB flush on wrap; they also clear guest `LLBCTL` state when mappings may have changed.
- `kvm_arch_enable_virtualization_cpu()` programs `GCFG/GSTAT/GINTC/GTLBC` root controls, enables TGID use, flushes guest TLBs, and invalidates cached `last_vcpu` across suspend/resume.
- Risks/study notes: initialization registers multiple device types in sequence and returns early on error without visible rollback for already-registered earlier device ops; CSR classification here directly controls behavior in exit emulation.

## `sources/bpf-next/arch/loongarch/kvm/mmu.c`
- Implements the guest-physical-to-host-physical shadow MMU: page-table allocation/walking, dirty/young tracking, range invalidation, hugepage decisions, and GPA fault handling.
- Core walkers are `kvm_ptw_top/dir/leaf()` driven by `kvm_ptw_ctx`; operations include `kvm_mkold_pte`, `kvm_mkclean_pte`, and `kvm_flush_pte`. `kvm_populate_gpa()` creates intermediate tables from the MMU cache.
- `kvm_map_page_fast()` handles the fast path for existing mappings by only updating young/dirty bits; `kvm_map_page()` is the slow path that faults in host PFNs, decides hugepage eligibility, possibly splits huge mappings, and installs new PTEs.
- Memory-region hooks (`kvm_arch_prepare_memory_region()`, `commit_memory_region()`, `flush_shadow_*()`) integrate with KVM memslot management and dirty logging.
- Risks/study notes: hugepage use is constrained both by host mapping level and GPA/HVA alignment; correctness around `mmu_invalidate_seq`/`mmu_invalidate_retry_gfn()` is central to avoiding races with host MMU invalidations; TLB flush requests are deferred via vCPU requests in some cases.

## `sources/bpf-next/arch/loongarch/kvm/switch.S`
- Assembly world-switch implementation between host root mode and guest mode, plus auxiliary save/restore helpers for FP/LSX/LASX.
- `kvm_enter_guest` saves selected host GPRs into a synthetic `pt_regs` area, records host stack/thread/per-CPU state into `kvm_vcpu_arch`, stores the active `kvm_vcpu` in scratch CSR, and executes `kvm_switch_to_guest`.
- `kvm_exc_entry` is the guest-exit vector: it saves guest GPRs, snapshots guest-visible exception CSRs (`ESTAT/ERA/BADV/BADI`), restores host exception context and root page tables, calls the C exit handler, and either resumes host or re-enters guest.
- `kvm_switch_to_guest` programs `ECFG.VS`, `EENTRY`, guest `ERA`, guest page-table base, TGID state in `GTLBC`, sets `PRMD.PIE`, sets `GSTAT.PVM`, restores guest GPRs, and finishes with `ertn`.
- ABI/study notes: layout constants like `KVM_ARCH_*`, `PT_*`, and saved-register subsets must match C structures exactly; exception handling assumes the world-switch code sits in an address range safe without guest TLB translation.

## `sources/bpf-next/arch/loongarch/kvm/timer.c`
- Emulates/saves/restores the guest timer, switching between hardware timer use while running and an `hrtimer` while blocked in host context.
- `kvm_init_timer()` sets the guest timer frequency scale and zeroes guest `TVAL`; `kvm_swtimer_wakeup()` queues `INT_TI` and wakes a blocked vCPU.
- `kvm_save_timer()` snapshots `TCFG`, `TVAL`, and `ESTAT`; `_kvm_save_timer()` converts remaining guest ticks into an absolute `ktime_t expire` and arms a pinned hard hrtimer when the vCPU blocks.
- `kvm_restore_timer()` writes guest timer CSRs back, handles one-shot-expired vs periodic-expired cases carefully, and may inject/clear timer IRQ state to avoid spurious interrupts.
- Risks/study notes: timer semantics are architecture-specific and subtle around expired one-shot timers (`TVAL > TCFG`), blocked-vCPU cancellation, and the interaction between software timer wakeups and direct hardware CSR restoration.

## `sources/bpf-next/arch/loongarch/kvm/tlb.c`
- Very small TLB maintenance helper file for KVM root-mode guest mappings.
- `kvm_flush_tlb_all()` invalidates all guest-tagged TLB entries with interrupts disabled using `invtlb_all(INVTLB_ALLGID, ...)`.
- `kvm_flush_tlb_gpa()` invalidates the TLB entry for a GPA using current guest ID from `GSTAT`; it asserts IRQs are disabled and masks the GPA to page-pair granularity.
- Integration role is low-level support for MMU fault handling, VPID recycling, and request-driven flushes from other KVM code.
- Study note: `gpa &= (PAGE_MASK << 1)` shows the hardware invalidation granularity is larger than a single page.
