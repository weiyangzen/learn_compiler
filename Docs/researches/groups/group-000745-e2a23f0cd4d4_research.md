## `sources/bpf-next/arch/csky/include/asm/pgtable.h`
Defines the C-SKY two-level MMU interface: PGD/PTE sizing, page-protection encodings, swap entry conversion, and low-level `pte_*`/`pmd_*` helpers. Key symbols are `PGDIR_SHIFT`, `USER_PTRS_PER_PGD`, `PAGE_*` protections, `_PAGE_BASE`, `set_pte`, `set_pmd`, `pte_modify`, `pgprot_noncached`, and `update_mmu_cache_range`; dependencies include ABI page-bit definitions plus cache/TLB sync hooks. Integration-wise this is the contract used by `mm/init.c`, `fault.c`, `tlb.c`, and ioremap code; the main risk is that software-emulated access/dirty/present semantics must stay consistent with hardware `VALID`/`DIRTY` bits or faults and permission checks will drift.

## `sources/bpf-next/arch/csky/include/asm/probes.h`
Declares probe instruction types and the architecture-private metadata used by kprobes/uprobes. `probe_opcode_t`, `probes_handler_t`, and `struct arch_probe_insn` capture the copied instruction, simulator callback, and restore address; `struct arch_specific_insn` wraps this for kprobes. It integrates directly with `kernel/probes/*`; study point is that C-SKY probes may simulate an instruction instead of single-stepping a copied slot.

## `sources/bpf-next/arch/csky/include/asm/processor.h`
Defines core task/thread CPU state and process-address-space limits. Important symbols are `TASK_SIZE`, `TASK_UNMAPPED_BASE`, `struct thread_struct`, `INIT_THREAD`, `start_thread`, `task_pt_regs`, and `current_stack_pointer`; it depends on ptrace/register ABI headers and optional FPU ABI. It underpins fork/exec/context-switch code in `process.c`, `entry.S`, and `switch_to.h`; risk is ABI-specific register conventions in `start_thread` and stack-frame layout coupling with assembly.

## `sources/bpf-next/arch/csky/include/asm/ptrace.h`
Provides in-kernel helpers over the UAPI `struct pt_regs`: user/kernel mode checks, syscall/trap inspection, register accessors, and stack/frame helpers. Key pieces are `PS_S`, `USR_BKPT`, `current_pt_regs()`, `trap_no`, `in_syscall`, `regs_return_value`, `regs_get_register`, and `MAX_REG_OFFSET` with ABI-v1/v2 split. It is consumed by traps, ptrace, signals, perf, and probes; the notable risk is tight dependence on the exact `pt_regs` layout and trap encoding in `sr`.

## `sources/bpf-next/arch/csky/include/asm/reg_ops.h`
Minimal inline assembly wrappers for control-register access via `mfcr` and `mtcr`. These macros are architectural primitives used throughout setup, MMU, SMP, PMU, and CPU-probing code. Risk is portability and compiler sensitivity: these are raw string-based asm helpers with only `"memory"` clobbers.

## `sources/bpf-next/arch/csky/include/asm/seccomp.h`
Binds generic seccomp to C-SKY by exporting `SECCOMP_ARCH_NATIVE`, syscall count, and native name. Dependency is `asm-generic/seccomp.h`; integration is syscall filtering/audit architecture tagging. Low risk, but correctness depends on `AUDIT_ARCH_CSKY` and `NR_syscalls` matching the syscall table.

## `sources/bpf-next/arch/csky/include/asm/sections.h`
Adds C-SKY-specific section/startup symbol declarations on top of generic sections. `_start`, `csky_start`, and `csky_start_secondary` connect linker output to boot assembly. Integration is boot flow across `head.S`, `setup.c`, and SMP bring-up.

## `sources/bpf-next/arch/csky/include/asm/shmparam.h`
Defines `SHMLBA` as `4 * PAGE_SIZE` and forces the architecture-specific shared-memory alignment rule. This affects SysV SHM attachment alignment in generic MM code. Risk is behavioral compatibility if userspace assumes a different low-boundary alignment.

## `sources/bpf-next/arch/csky/include/asm/smp.h`
Declares SMP bring-up/IPI interfaces and exposes `raw_smp_processor_id()` through `thread_info->cpu`. Functions like `setup_smp`, `setup_smp_ipi`, `arch_send_call_function_*`, and `set_send_ipi` are implemented in `kernel/smp.c`. This header is the arch SMP contract; correctness depends on `thread_info->cpu` being maintained accurately.

## `sources/bpf-next/arch/csky/include/asm/spinlock.h`
Selects queued spinlock/rwlock implementations and defines `smp_mb__after_spinlock()` as a full memory barrier. This simply binds the generic locking core to C-SKY barriers. Study note: ordering is intentionally strong here.

## `sources/bpf-next/arch/csky/include/asm/spinlock_types.h`
Imports generic queued spinlock and rwlock type definitions for C-SKY. There is no arch-private layout here; it is purely type plumbing for the locking subsystem.

## `sources/bpf-next/arch/csky/include/asm/stackprotector.h`
Implements boot-time canary initialization by writing both `current->stack_canary` and global `__stack_chk_guard`. It depends on generic `get_random_canary()` and must be inlined into non-returning early boot code. Risk is early-boot ordering: current task context must already exist.

## `sources/bpf-next/arch/csky/include/asm/string.h`
Thin wrapper around ABI string routines, exporting arch string interfaces to C code. It mainly depends on `abi/string.h`; integration is via generic kernel string selection and possible arch overrides in `arch/csky/lib/string.c`.

## `sources/bpf-next/arch/csky/include/asm/switch_to.h`
Defines FPU save/restore-on-switch and the `switch_to` macro around external assembly `__switch_to`. If `CONFIG_CPU_HAS_FPU` is set, `__switch_to_fpu` copies `thread.user_fp` through ABI helpers; otherwise it is empty. It integrates directly with scheduler context switching; risk is double-saving or stale FP state if ABI/user_fp layout changes.

## `sources/bpf-next/arch/csky/include/asm/syscall.h`
Implements the generic syscall inspection/mutation API for C-SKY pt_regs. Core helpers are `syscall_get_nr`, `syscall_set_nr`, rollback, error/return extraction, 6-argument load/store, and `syscall_get_arch`; dependencies are register ABI macros and audit constants. This feeds ptrace/seccomp/audit/tracepoints; risk is argument packing correctness, especially `orig_a0`.

## `sources/bpf-next/arch/csky/include/asm/syscalls.h`
Declares C-SKY-specific syscall entrypoints: `sys_cacheflush`, `sys_set_thread_area`, and ABI workaround `sys_csky_fadvise64_64`. Integration is the syscall table and generic prototypes. Study note: `fadvise64_64` exists to adapt ABIv1 argument alignment.

## `sources/bpf-next/arch/csky/include/asm/tcm.h`
Exposes tightly-coupled memory annotations (`__tcmdata`, `__tcmconst`, `__tcmfunc`, `__tcmlocalfunc`) plus alloc/free APIs. It depends on `CONFIG_HAVE_TCM` and is matched by linker script sections and `mm/tcm.c`. Risk is hard build failure if included without TCM support, which is intentional.

## `sources/bpf-next/arch/csky/include/asm/thread_info.h`
Defines `struct thread_info`, initialization, saved-register extraction, current-thread-info derivation from `sp`, and all thread-info flag bits. Important fields are `flags`, `preempt_count`, `tp_value`, `regs`, and `cpu`; important masks are `_TIF_WORK_MASK` and `_TIF_SYSCALL_WORK`. This is central to entry/exit, TLS, preemption, signal delivery, and SMP bookkeeping; risk is heavy assembly coupling to field offsets and bit assignments.

## `sources/bpf-next/arch/csky/include/asm/tlb.h`
Just includes cacheflush and generic TLB gather helpers for the architecture. It exists to bind MM teardown paths to the arch TLB/cache model.

## `sources/bpf-next/arch/csky/include/asm/tlbflush.h`
Declares all public TLB flush primitives: all/mm/page/range/kernel-range/one. Implementations live in `mm/tlb.c`; dependencies are generic MM structs. This header defines the interface used by page-table manipulation and highmem/fixmap paths.

## `sources/bpf-next/arch/csky/include/asm/traps.h`
Enumerates C-SKY exception vectors and declares trap handlers and resume/page-fault entrypoints. `VEC_*` constants, `vec_base[]`, `VEC_INIT`, and handlers like `do_trap_*`, `trap_c`, `do_notify_resume`, and `do_page_fault` drive both early vector setup and runtime dispatch. Risk is that vector numbers are ABI/hardware-facing and must stay aligned with assembly and trap decoding.

## `sources/bpf-next/arch/csky/include/asm/uaccess.h`
Implements low-level `__get_user`/`__put_user` helpers and exports raw copy/clear-user entrypoints. The key pieces are exception-table wrapped load/store asm macros for 1/2/4/8-byte access, plus `raw_copy_from_user`, `raw_copy_to_user`, and `__clear_user` hooks. It integrates with generic `asm-generic/uaccess.h`; risk is subtle fault-recovery correctness and 64-bit transfer behavior on a 32-bit core.

## `sources/bpf-next/arch/csky/include/asm/unistd.h`
Pulls in the UAPI syscall numbers and defines legacy arch-wants plus `NR_syscalls`. This is the kernel-side bridge from generated syscall numbers to arch code and tables.

## `sources/bpf-next/arch/csky/include/asm/uprobes.h`
Defines C-SKY uprobe metadata, software-breakpoint encoding, and handler prototypes. `UPROBE_SWBP_INSN` uses `USR_BKPT`, `MAX_UINSN_BYTES` is 4, and `struct arch_uprobe` carries copied instruction bytes, simulation metadata, and size. It integrates with `kernel/probes/uprobes.c`; risk is mixed 16/32-bit instruction handling.

## `sources/bpf-next/arch/csky/include/asm/vdso.h`
Defines `VDSO_SYMBOL(base, name)` to compute user-visible symbol addresses from the mapped vDSO base. It depends on linker-exported `__vdso_*` symbols and is used by signal setup to route `rt_sigreturn`. Study note: the macro relies on vDSO symbols being laid out at offset 0 in the ELF image.

## `sources/bpf-next/arch/csky/include/asm/vmalloc.h`
Empty placeholder header for arch vmalloc customizations. No visible symbols; integration likely exists only because generic code expects the header.

## `sources/bpf-next/arch/csky/include/uapi/asm/Kbuild`
Exports `unistd_32.h` to userspace and marks `ucontext.h` as generic. This controls header installation rather than runtime behavior; it matters for userspace ABI packaging.

## `sources/bpf-next/arch/csky/include/uapi/asm/byteorder.h`
Declares C-SKY userspace as little-endian by including the generic little-endian UAPI header. This is an ABI promise for userspace data layout.

## `sources/bpf-next/arch/csky/include/uapi/asm/cachectl.h`
Defines userspace cacheflush selector bits `ICACHE`, `DCACHE`, and `BCACHE`. These are consumed by the arch `cacheflush` syscall and userspace `man cacheflush` contract.

## `sources/bpf-next/arch/csky/include/uapi/asm/perf_regs.h`
Enumerates perf register indices for `struct pt_regs`, with ABI-v2 extra registers gated by `__CSKYABIV2__`. This is the public numbering used by perf sampling APIs and `perf_regs.c`; risk is that the enum order must continue to match the in-memory register layout assumptions there.

## `sources/bpf-next/arch/csky/include/uapi/asm/ptrace.h`
Defines the userspace-visible `struct pt_regs` and `struct user_fp` layouts. The file documents ABIv1/v2 register mappings and conditionally includes `exregs`, `rhi`, `rlo`, and `dcsr`. It is foundational for ptrace, core dumps, signal frames, and perf; risk is any layout drift because multiple kernel paths index these structs by raw offsets.

## `sources/bpf-next/arch/csky/include/uapi/asm/sigcontext.h`
Defines `struct sigcontext` as a snapshot of `pt_regs` plus floating-point state. It is embedded in signal frames and restored by `signal.c`. ABI stability is the key concern here.

## `sources/bpf-next/arch/csky/include/uapi/asm/unistd.h`
Includes `unistd_32.h` and remaps `__NR_sync_file_range2` over `__NR_sync_file_range`. This captures a syscall-number quirk visible to userspace and mirrored by the kernel syscall table aliasing.

## `sources/bpf-next/arch/csky/kernel/Makefile`
Build manifest for the C-SKY kernel core. It groups boot/entry, traps, syscall, process, probes, SMP, PMU, ftrace, perf, jump-label, and module objects and removes ftrace flags where required. Integration role is straightforward: this file reveals which subsystems are arch-supported and which are config-gated.

## `sources/bpf-next/arch/csky/kernel/asm-offsets.c`
Generates assembly-visible offsets/constants for task, thread, thread_info, pt_regs, irq stats, and signals. `DEFINE()` output is consumed by hand-written assembly such as `entry.S` and context-switch code. Major risk: it assumes the visible C layouts exactly, and one suspicious point is `PT_R31` indexing `exregs[15]` even though UAPI `exregs` has 15 entries (`0..14`), worth checking against actual ABI intent.

## `sources/bpf-next/arch/csky/kernel/atomic.S`
Implements `csky_cmpxchg` trap-based atomic compare-exchange, with an LL/SC path under `CONFIG_CPU_HAS_LDSTEX` and a fallback plain load/store path otherwise. It manually saves EPC/EPSR/USP around privileged execution and returns via `rte`. Integration is low-level atomics and page-fault fixups (`fault.c` references fallback labels); risk is exception-state handling and the non-LDSTEX path’s reliance on external serialization/trap context.

## `sources/bpf-next/arch/csky/kernel/cpu-probe.c`
Implements `/proc/cpuinfo` seq operations for C-SKY, including per-CPU control-register dumps. It reads CPU/product IDs via `mfcr("cr13")`, emits cache/MMU feature registers, and uses `smp_call_function_single` to run on each CPU. Integration is informational only; risk is reliance on bootloader/debugger having initialized feature registers meaningfully.

## `sources/bpf-next/arch/csky/kernel/entry.S`
Core exception/syscall/IRQ entry and context-switch assembly. It handles full register save/restore, context tracking, syscall dispatch and tracing, exception return work masks, TLS trap handling, and `__switch_to`; it depends heavily on `asm-offsets.h`, `thread_info` flags, ABI register conventions, and helper C functions like `do_page_fault`, `syscall_trace_*`, `do_notify_resume`, and `generic_handle_arch_irq`. This is the architectural control-flow spine; risks are high because signal delivery, preemption, tracing, and ABI-v1/v2 argument marshaling all converge here.

## `sources/bpf-next/arch/csky/kernel/ftrace.c`
Implements dynamic ftrace and function-graph patching for mixed 16/32-bit C-SKY instruction sequences. Key helpers are `make_jbsr`, `ftrace_modify_code`, `ftrace_make_call`, `ftrace_update_ftrace_func`, `prepare_ftrace_return`, and the stop-machine icache-sync path for CPUs lacking `CONFIG_CPU_HAS_ICACHE_INS`. It integrates with generic ftrace and graph tracing; main risks are instruction encoding correctness, branch-range handling, and making code patching globally visible on SMP.

## `sources/bpf-next/arch/csky/kernel/head.S`
Early boot entry. `_start` sets up the MMU, initializes the initial stack, and jumps into `csky_start`; the SMP secondary path additionally loads secondary MSA/PGD/stack state and jumps to `csky_start_secondary`. Integration is direct with linker symbols and setup code; risk is that these paths depend on low-level global variables being initialized exactly before secondary release.

## `sources/bpf-next/arch/csky/kernel/irq.c`
Very small IRQ init wrapper: `init_IRQ()` calls `irqchip_init()` and then `setup_smp_ipi()` when SMP is enabled. It is the architecture’s IRQ bootstrap point.

## `sources/bpf-next/arch/csky/kernel/jump_label.c`
Provides runtime static-key patching by rewriting a 32-bit NOP pair into a branch or back. `arch_jump_label_transform` computes a BSR-relative offset, validates range/alignment, writes with `copy_to_kernel_nofault`, and flushes icache. Integration is generic jump-label/static-branch infrastructure; risk is limited branch reach and correctness of patched instruction pairs.

## `sources/bpf-next/arch/csky/kernel/module.c`
Handles ELF RELA relocations for C-SKY loadable modules. It supports `R_CSKY_32`, `PC32`, `ADDR_HI16`, `ADDR_LO16`, and a CK810-specific `jsri` rewrite into `lrw` + `jsr` when needed; unknown relocation types fail module load. This is ABI/binary-tooling critical, and the main study point is that some call relocations require instruction-form rewriting rather than a simple addend write.

## `sources/bpf-next/arch/csky/kernel/perf_callchain.c`
Implements kernel and user callchain unwinding for perf sampling. Kernel unwinding walks frame-pointer-based `struct stackframe` and resolves ftrace graph returns; user unwinding reads frame tails from userspace and relies on code being compiled with `-mbacktrace`. Integration is perf callchain sampling; risk is incomplete or wrong user callchains when binaries/libc omit frame metadata or use `lr` as a temporary register.

## `sources/bpf-next/arch/csky/kernel/perf_event.c`
Full PMU driver for C-SKY. It defines register accessor macros (`cprgr/cpwgr/cprcr/cpwcr`), dozens of raw counter read/write functions, generic/cache/raw event maps, event-period management, overflow IRQ handling, CPU hotplug hooks, DT probing (`compatible = "csky,csky-pmu"`), and PMU registration. This is the most hardware-specific performance file; risks include event-map correctness across CK810 vs others, shared global `csky_pmu.hpcr` configuration being overwritten per-event init, and dependence on one interrupt line for all counters.

## `sources/bpf-next/arch/csky/kernel/perf_regs.c`
Maps `pt_regs` to perf’s register-sampling ABI. `perf_reg_value` indexes the raw register array as `u32`, `perf_reg_validate` rejects empty/reserved masks, `perf_reg_abi` always returns 32-bit ABI, and `perf_get_regs_user` exposes current task regs. Integration is narrow but ABI-sensitive; it assumes enum order matches memory layout exactly.

## `sources/bpf-next/arch/csky/kernel/power.c`
Exports `pm_power_off` and implements `machine_power_off`, `machine_halt`, and `machine_restart` by disabling interrupts, calling generic reboot helpers, then executing `bkpt`. The breakpoint acts as a terminal stop if firmware does not reset/power off cleanly.

## `sources/bpf-next/arch/csky/kernel/probes/Makefile`
Build rules for probe support. Kprobes and uprobes share `decode-insn.o` and `simulate-insn.o`; trampoline and optional ftrace-backed kprobes are added by config, and ftrace instrumentation is stripped from the simulator object. This indicates the arch uses instruction simulation for a subset of probed instructions.

## `sources/bpf-next/arch/csky/kernel/probes/decode-insn.c`
Instruction decoder for probeable control-flow/constant-load/pop instructions. `csky_probe_decode_insn` reads a little-endian instruction word and maps recognized opcodes to simulation handlers via `CSKY_INSN_SET_SIMULATE`, otherwise returning `INSN_GOOD`. Integration is shared by kprobes and uprobes; risk is that unrecognized instructions fall through as slot-stepped instructions, so decoder coverage matters.

## `sources/bpf-next/arch/csky/kernel/probes/decode-insn.h`
Declares probe decode result enums, `is_insn32()`, and the decoder prototype. It also includes kprobe/probe type dependencies. This header is the small interface between generic probe code and C-SKY instruction classification.

## `sources/bpf-next/arch/csky/kernel/probes/ftrace.c`
Hooks kprobes into ftrace callsites. `kprobe_ftrace_handler` resolves whether the probe is at `ip` or `ip - MCOUNT_INSN_SIZE`, sets up `current_kprobe`, runs pre/post handlers, and emulates a NOP advance; `arch_prepare_kprobe_ftrace` marks the probe as not needing an instruction slot. Integration role is fast-path probing of ftrace sites; risk is recursion/missed-probe accounting and the special handling when LR-saving prologues shift the effective probe address.

## `sources/bpf-next/arch/csky/kernel/probes/kprobes.c`
Main C-SKY kprobes implementation. It patches text via stop-machine, allocates single-step slots, handles nested/reentered probes, toggles trace-mode single-step bits in `sr`, restores IRQ state, services breakpoint and single-step traps, populates a blacklist, and hijacks return addresses for kretprobes. This is deeply tied to `traps.c`, `entry.S`, and the probe decoder/simulator; risks are text patch atomicity, nested trap recovery, and assumptions about 16/32-bit instruction widths.

## `sources/bpf-next/arch/csky/kernel/probes/kprobes_trampoline.S`
Tiny assembly trampoline for kretprobes. It saves ftrace-style registers, calls `trampoline_probe_handler`, uses its return value as the resumed LR, restores registers, and returns. Integration is with `arch_prepare_kretprobe()` in `kprobes.c`.

## `sources/bpf-next/arch/csky/kernel/probes/simulate-insn.c`
Implements software simulation for the branch/jump/jsr/lrw/pop and conditional branch instructions that probes do not single-step in a slot. The helper register accessors abstract pt_regs layout, and each `simulate_*` mutates `pc`, `lr`, `usp`, or general registers to match architectural behavior. This is critical to safe probing of control-flow instructions; risk is semantic drift from real hardware, especially across ABIv2-specific `exregs` handling and PC-relative literal loads.

## `sources/bpf-next/arch/csky/kernel/probes/simulate-insn.h`
Declares opcode-match helpers and simulator prototypes through macros. `__CSKY_INSN_FUNCS` builds recognizers with compile-time mask/value sanity, and `CSKY_INSN_SET_SIMULATE` wires a decode hit to a simulator and `INSN_GOOD_NO_SLOT`. This is the pattern layer shared by decode and simulation.

## `sources/bpf-next/arch/csky/kernel/probes/uprobes.c`
Implements C-SKY uprobes and uretprobes. It identifies software breakpoints, analyzes instruction size/simulability, manages XOL single-step state via `thread.trap_no`, optionally simulates instructions instead of stepping, hijacks return addresses through `lr`, and hooks trap notifiers. Integration is generic uprobes plus C-SKY trap handling; risk is correct discrimination between real traps and XOL pseudo-traps.

## `sources/bpf-next/arch/csky/kernel/process.c`
Implements thread flush/copy, core-register/FPU dump helpers, CPU idle, and exports `cpu_data`. `copy_thread` handles both kernel threads and user forks, setting up switch-stack return paths (`ret_from_kernel_thread` or `ret_from_fork`) and TLS propagation. Integration is scheduler/fork/exec/core-dump machinery; risk is exact stack/register setup for newly spawned tasks.

## `sources/bpf-next/arch/csky/kernel/ptrace.c`
Implements user regsets, single-step enable/disable, ptrace plumbing, syscall trace entry/exit, register-name lookup, stack entry extraction, and verbose register/TLB dump support. Key integration points are `task_user_regset_view`, `regs_query_register_offset`, `syscall_trace_enter/exit`, and optional CK860 TLB diagnostics. Risks include complex FPU packing/unpacking for `CONFIG_CPU_HAS_FPUV2 && !CONFIG_CPU_HAS_VDSP` and preserving special status bits when writing pt_regs.

## `sources/bpf-next/arch/csky/kernel/setup.c`
Owns early memory and platform initialization after first assembly handoff. It reserves kernel/FDT/initrd memory, computes lowmem/highmem bounds, initializes MMU state, fixes up DMA and kmap/fixmap, calls `setup_smp`, and defines `csky_start` which clears `.bss`, computes `va_pa_offset`, initializes traps, scans DT, and enters `start_kernel`. Integration is the central boot C path; risks are memory-limit calculations (`LOWMEM_LIMIT`, `SSEG_SIZE`) and DT/initrd physical-address assumptions.

## `sources/bpf-next/arch/csky/kernel/signal.c`
Implements signal frame setup/restore, `rt_sigreturn`, and user-resume work. It saves/restores `pt_regs` and optional FPU state in `struct rt_sigframe`, routes return through the vDSO `rt_sigreturn`, handles syscall restart cases, and services `_TIF_UPROBE`, pending signals, and resume work in `do_notify_resume`. This is ABI-critical code; risk centers on frame layout stability and restart logic manipulating `pc`/`orig_a0`/syscall number correctly.

## `sources/bpf-next/arch/csky/kernel/smp.c`
Full SMP/IPI support. It defines IPI message types and per-CPU stats, handles reschedule/call-function/irq-work IPIs, wires platform-specific send-IPI callbacks, enumerates CPUs from DT, performs secondary CPU boot by seeding global handoff variables, and contains CPU hotplug teardown/re-entry logic. Integration spans boot, IRQ, scheduler, MMU, and CPUHP; main risks are the ad hoc global secondary-boot mailbox and busy waits on `cpu_online()`/`secondary_stack`.

## `sources/bpf-next/arch/csky/kernel/stacktrace.c`
Implements stack walking, `show_stack`, `__get_wchan`, and `save_stack_trace*`, with separate frame-pointer and non-frame-pointer modes. It resolves ftrace graph return addresses and handles blocked tasks via saved switch-stack state. Integration is debug, scheduler, perf, and lockdep-style diagnostics; risk is partial accuracy in the non-frame-pointer fallback.

## `sources/bpf-next/arch/csky/kernel/syscall.c`
Implements a few arch-specific syscalls. `set_thread_area` writes TLS into both current regs and `thread_info`, `mmap2` validates page-shifted offsets before delegating to `ksys_mmap_pgoff`, and `csky_fadvise64_64` reorders arguments for ABIv1 compatibility. Integration is the syscall table; risks are mainly ABI quirks.

## `sources/bpf-next/arch/csky/kernel/syscall_table.c`
Builds the syscall dispatch table. It aliases `sys_fadvise64_64` and `sys_sync_file_range` to arch-specific entrypoints, fills unspecified slots with `sys_ni_syscall`, and includes the generated table header. This is the authoritative dispatch array for `entry.S`.

## `sources/bpf-next/arch/csky/kernel/time.c`
Minimal time init: initialize OF clocks then probe timers. It integrates with generic clocksource/clockevent infrastructure and DT.

## `sources/bpf-next/arch/csky/kernel/traps.c`
Sets up the vector table and handles exception dispatch, fatal oopses, trap-to-signal translation, and interaction with kprobes/uprobes/FPU emulation. `pre_trap_init` and `trap_init` bind vectors to assembly entrypoints; `die`, `do_trap_error`, and `trap_c` implement the runtime path. This is a core architectural file; risk is high because page faults, breakpoints, single-step, FPU helpers, and SMP reset vector setup all live here.

## `sources/bpf-next/arch/csky/kernel/vdso.c`
Builds a page list for the embedded vDSO image and maps it into each process with `arch_setup_additional_pages`. It records `mm->context.vdso` before installing a `[vdso]` special mapping so perf/vma naming works. Integration is signal return and userspace fastpath infrastructure; risk is low, but the mapping lifetime and page count depend on linker-generated `vdso_start/end`.

## `sources/bpf-next/arch/csky/kernel/vdso/Makefile`
Describes how the C-SKY vDSO shared object is linked, stripped, converted to symbol-offset assembly, and embedded. Important pieces are `vdso-syms += rt_sigreturn`, `obj-vdso`, `vdso.lds`, `so2s.sh`, and the `vdsold` rule that only exports intended `__vdso_*` symbols. This is binary-tooling critical because it defines the vDSO ELF shape.

## `sources/bpf-next/arch/csky/kernel/vdso/note.S`
Adds a PT_NOTE carrying `LINUX_VERSION_CODE` into the vDSO ELF. It is metadata for userland tooling/debugging rather than runtime logic.

## `sources/bpf-next/arch/csky/kernel/vdso/rt_sigreturn.S`
Implements the vDSO trampoline `__vdso_rt_sigreturn` by setting the syscall ID and trapping into the kernel. It is the userspace return path used by signal delivery code.

## `sources/bpf-next/arch/csky/kernel/vdso/so2s.sh`
Transforms `nm -D` output from the built vDSO into assembly `.global`/`.set` symbol definitions. The script hardcodes the `@@LINUX_5.10` version suffix pattern, so study note: version-script changes would require keeping this filter in sync.

## `sources/bpf-next/arch/csky/kernel/vdso/vdso.S`
Embeds `vdso.so` into the kernel image between page-aligned `vdso_start`/`vdso_end` symbols using `.incbin`. `vdso.c` later converts that region into a page list for mapping.

## `sources/bpf-next/arch/csky/kernel/vdso/vdso.lds.S`
Custom linker script for the vDSO. It fixes segment layout, places text at offset `0x800`, defines PT_LOAD/PT_DYNAMIC/PT_NOTE/PT_GNU_EH_FRAME headers, and exports only `__vdso_rt_sigreturn` under version `LINUX_5.10`. This is central ABI surface for the user-mapped ELF.

## `sources/bpf-next/arch/csky/kernel/vmlinux.lds.S`
Top-level kernel linker script for C-SKY. It sets entry `_start`, places vector base with 1KB alignment, arranges text/init/percpu/rodata/rwdata/BSS, optionally maps TCM sections into fixed virtual addresses, and emits exception tables/debug sections. Integration is with boot assembly, trap vectors, fixmap/TCM, and section symbols; risks are layout-sensitive features like vector placement and TCM aliasing.

## `sources/bpf-next/arch/csky/lib/Makefile`
Lists arch library objects: `usercopy.o`, `delay.o`, optional `string.o`, and optional error injection helper. This shows C-SKY overrides for generic libc-like primitives and usercopy.

## `sources/bpf-next/arch/csky/lib/delay.c`
Implements busy-loop delay primitives `__delay`, `__const_udelay`, `__udelay`, and `__ndelay`. It depends on `loops_per_jiffy` and `HZ`; integration is generic kernel timing helpers. Accuracy depends on calibration elsewhere.

## `sources/bpf-next/arch/csky/lib/error-inject.c`
Implements `override_function_with_return()` for function error injection by forcing `pc = lr`. Marked `NOKPROBE_SYMBOL`, so probes avoid instrumenting it. Integration is generic error-injection framework.

## `sources/bpf-next/arch/csky/lib/string.c`
Provides fallback optimized `memcpy`, `memmove`, and `memset` for hardware with inefficient unaligned accesses. The code uses word-at-a-time copies when possible, including a shifted-word path for misaligned source/destination relationships. Integration is arch libc override; risk is subtle alignment/alias correctness, but the implementation is straightforward and self-contained.

## `sources/bpf-next/arch/csky/lib/usercopy.c`
Implements `raw_copy_from_user`, `raw_copy_to_user`, and `__clear_user` in hand-written assembly with exception-table fixups and mixed word/byte copy loops. This is performance-critical and fault-sensitive plumbing under `uaccess`; risk is high because partial-copy accounting and exception fixup labels must be exact.

## `sources/bpf-next/arch/csky/mm/Makefile`
Build manifest for arch MM. It selects cache implementation by `CONFIG_CPU_HAS_CACHEV2`, always builds DMA/fault/init/ioremap/syscache/tlb/asid/context, and conditionally builds highmem and TCM. This file is a concise map of C-SKY MM feature coverage.

## `sources/bpf-next/arch/csky/mm/asid.c`
Generic ASID allocator implementation specialized through `struct asid_info`. It tracks per-CPU active/reserved ASIDs, handles rollover by reserving live ASIDs and setting a flush-pending cpumask, and allocates new contexts with generation bits. Integration is through `context.c`; risk is concurrency correctness around rollover and preserving ASIDs still running on CPUs.

## `sources/bpf-next/arch/csky/mm/cachev1.c`
Implements cache maintenance for cache-v1 systems via control-register operations and a global lock for line-by-line range operations. It provides icache/dcache/all/range and DMA sync variants, optionally syncing L2 when enabled. Integration is MMU page updates, DMA, ftrace/jump-label patching, and module/probe text patching; risk is fallback-to-full-cache behavior for large or non-lowmem ranges and serialized performance cost.

## `sources/bpf-next/arch/csky/mm/cachev2.c`
Cache-v2 implementation using dedicated cache instructions when available, otherwise SMP broadcast plus locked control-register loops for icache invalidation. It exports `dcache_wb_line/range`, `cache_wbinv_range`, and DMA sync helpers. Compared with v1 it is simpler and more instruction-driven; risk is SMP visibility when `CONFIG_CPU_HAS_ICACHE_INS` is absent.

## `sources/bpf-next/arch/csky/mm/context.c`
Binds the generic ASID allocator to C-SKY MM contexts. It defines per-CPU `active_asids`/`reserved_asids`, exposes `check_and_switch_context`, flushes local TLB on pending context rollover, and initializes allocator state at early boot. Integration is context-switch/MMU code; study note is that `CONFIG_CPU_ASID_BITS` must exceed CPU count.

## `sources/bpf-next/arch/csky/mm/dma-mapping.c`
Implements architecture cache maintenance for DMA on possibly highmem-backed pages. `cache_op()` walks physical ranges page by page, kmaping highmem pages when needed, and higher-level hooks zero/prepare coherent memory or sync for device/CPU by direction. Integration is generic DMA API; risk is correctness across page boundaries and matching the right cache op to direction.

## `sources/bpf-next/arch/csky/mm/fault.c`
Page-fault handler and kernel exception fixup logic. It searches exception tables, distinguishes write faults from trap vectors, special-cases cmpxchg fallback faults, mirrors kernel vmalloc mappings on demand, checks VMA access, delegates to `handle_mm_fault`, and converts MM fault results into signals/OOM handling or kernel oopses. This is one of the most important MM files; risks are trap-vector decoding, vmalloc synchronization, and interaction with fault retries and probes.

## `sources/bpf-next/arch/csky/mm/highmem.c`
Initializes permanent kmap/pkmap state and exports `kmap_flush_tlb`. It creates fixmap-backed PKMAP PTEs and stores `pkmap_page_table`; integration is generic highmem. The code assumes the PKMAP range can be initialized via `fixrange_init` into `swapper_pg_dir`.

## `sources/bpf-next/arch/csky/mm/init.c`
Builds the kernel page tables and fixed mappings. It defines `swapper_pg_dir`, `invalid_pte_table`, and `kernel_pte_tables`, initializes PGDs to invalid PTE tables, maps lowmem PFNs with `PAGE_KERNEL`, sets page mask to 4K, builds fixmap ranges, and defines `protection_map` for VMA flags. Integration spans boot, highmem, fixmap, and all later MM operations; risk is that these tables and `va_pa_offset` assumptions are foundational to every virtual/physical translation.

## `sources/bpf-next/arch/csky/mm/ioremap.c`
Implements `phys_mem_access_prot()` for `/dev/mem`-style mappings. Invalid PFNs become noncached; valid PFNs with `O_SYNC` get writecombine; otherwise `vma_prot` is preserved. It integrates with generic ioremap/device-memory access policy.

## `sources/bpf-next/arch/csky/mm/syscache.c`
Provides the `cacheflush` syscall implementation, mapping UAPI selectors to dcache writeback and icache flush over the current process range. Integration is userspace ABI from `uapi/cachectl.h`; risk is that this uses the current `mm` and raw user addresses directly, so semantics are narrow and architecture-specific.

## `sources/bpf-next/arch/csky/mm/tcm.c`
Maps ITCM/DTCM into fixmap virtual space, copies linker-placed TCM sections into RAM, and exposes a `gen_pool` allocator over remaining TCM memory. It validates configured RAM bases, builds PTEs at `FIX_TCM`, flushes TLB entries, logs mapped regions, and provides `tcm_alloc/free`. This is tightly coupled to linker script sections and Kconfig addresses; risks are configuration errors and split ITCM/DTCM size arithmetic.

## `sources/bpf-next/arch/csky/mm/tlb.c`
Implements all TLB flush variants for C-SKY, accounting for the fact that one TLB entry covers two pages. It uses `tlbi.*` instructions when present or explicit probe/invalidate sequences otherwise, with extra ASID juggling to invalidate micro-TLBs on older hardware. Integration is page-table mutation and context switch; risk is hardware-specific invalidation semantics and correct alignment to `TLB_ENTRY_SIZE`.

## `sources/bpf-next/arch/hexagon/Kbuild`
Top-level build manifest for the Hexagon architecture, adding `kernel/`, `mm/`, and `lib/`. It is only a build-graph entrypoint in the visible subset.

## `sources/bpf-next/arch/hexagon/Kconfig`
Defines the Hexagon architecture’s main Kconfig surface: selects generic kernel features, enables MMU/SMP/perf/stacktrace/frame pointers, defines machine choice (`HEXAGON_COMET`), arch version, default cmdline, and CPU count. This is the main configuration contract for the arch; study note is that many capabilities are enabled by generic selects rather than arch-private code in this subset.

## `sources/bpf-next/arch/hexagon/Kconfig.debug`
Dummy placeholder debug Kconfig file. No runtime meaning, but the build system expects it.

## `sources/bpf-next/arch/hexagon/Makefile`
Defines Hexagon compiler/linker flags: `-G0`, `-fno-short-enums`, `-mlong-calls`, arch-version flags, fixed thread-info register `r19`, and an LLVM workaround disabling HexagonConstExtenders before Clang 19.1. This is ABI/toolchain relevant: it hardcodes calling/codegen assumptions used elsewhere.

## `sources/bpf-next/arch/hexagon/include/asm/Kbuild`
Header export rules for Hexagon. It installs `syscall_table_32.h` and marks several headers generic (`extable.h`, `iomap.h`, `kvm_para.h`, `mcs_spinlock.h`, `text-patching.h`).

## `sources/bpf-next/arch/hexagon/include/asm/asm-offsets.h`
Simple include of generated asm offsets. This is the handoff point between C layout generation and assembly.

## `sources/bpf-next/arch/hexagon/include/asm/atomic.h`
Implements atomic operations with Hexagon `memw_locked` LL/SC-style instructions. It covers set/read, add/sub return/fetch variants, bitwise ops, and `arch_atomic_fetch_add_unless`, relying on inline asm and barrier semantics from `cmpxchg.h`/`barrier.h`. This is core concurrency infrastructure; risks are instruction correctness and lock-reservation behavior assumptions noted in comments.

## `sources/bpf-next/arch/hexagon/include/asm/bitops.h`
Provides atomic and non-atomic bit operations, bit scans (`ffz`, `fls`, `ffs`, `__ffs`, `__fls`), and ties into generic bitop helpers. The code is built around 32-bit-long assumptions and raw register-clobbering asm sequences. Integration is broad across the kernel; study note is that some “non-atomic” helpers are still implemented atomically because ordinary stores do not invalidate LL/SC reservations on this arch.

## `sources/bpf-next/arch/hexagon/include/asm/cache.h`
Defines cacheline size/alignment and `ARCH_DMA_MINALIGN` for Hexagon. This feeds structure alignment and DMA-safe allocation behavior.

## `sources/bpf-next/arch/hexagon/include/asm/cacheflush.h`
Declares icache/dcache flush operations and documents the weak assumptions of the Hexagon VM cache model. It makes `update_mmu_cache_range()` a no-op, exports user-page copy helpers, and includes generic cacheflush pieces. Integration is MMU/text patching/DMA; risk is that some stubs rely on VM behavior rather than native hardware cache complexity.

## `sources/bpf-next/arch/hexagon/include/asm/checksum.h`
Declares arch checksum helpers `do_csum`, `csum_tcpudp_nofold`, and `csum_tcpudp_magic`, then falls back to generic checksum helpers. This is network ABI/performance plumbing.

## `sources/bpf-next/arch/hexagon/include/asm/cmpxchg.h`
Implements `arch_xchg` and `arch_cmpxchg` for 32-bit words using `memw_locked`. It explicitly traps if used on unsupported sizes. This underpins spinlocks, atomics, and futexes; risk is narrow size support.

## `sources/bpf-next/arch/hexagon/include/asm/delay.h`
Declares `__delay`/`__udelay` and maps `udelay()` to `__udelay`. Simple arch timing API glue.

## `sources/bpf-next/arch/hexagon/include/asm/dma.h`
Defines DMA channel/address limits and declares `hexagon_coherent_pool_size`. Integration is generic DMA setup and coherent pool sizing.

## `sources/bpf-next/arch/hexagon/include/asm/elf.h`
Hexagon ELF ABI definition file. It lists relocation types, core-register copy macros, ELF class/data/arch values, eflags by arch version, ET_DYN base, platform/HWCAP stubs, and declares `arch_setup_additional_pages`. This is binary-interface critical; study note is that it still uses direct core-copy macros rather than regset-driven abstraction.

## `sources/bpf-next/arch/hexagon/include/asm/exec.h`
Defines `arch_align_stack()` as 8-byte alignment via `STACK_MASK`. This is a small but ABI-visible process-exec rule.

## `sources/bpf-next/arch/hexagon/include/asm/fixmap.h`
Binds fixmap support to Hexagon memory layout definitions and generic fixmap helpers. It exists mainly for highmem/permanent mapping support.

## `sources/bpf-next/arch/hexagon/include/asm/fpu.h`
Placeholder FPU header with only a comment. No visible implementation in this subset.

## `sources/bpf-next/arch/hexagon/include/asm/futex.h`
Implements futex atomic-op and cmpxchg helpers against userspace using `memw_locked` and exception-table fixups. It supports `SET`, `ADD`, `OR`, `ANDN`, and `XOR`, plus in-atomic compare/exchange. This is userspace synchronization ABI code; risk is fault-fixup correctness and the TODO note about missing explicit sync barriers.

## `sources/bpf-next/arch/hexagon/include/asm/hexagon_vm.h`
Declares the Hypervisor/Virtual Machine trap interface used by Hexagon Linux. It enumerates trap numbers, cache and interrupt op enums, wrapper functions like `__vmcache`, `__vmintop`, `__vmnewmap`, `__vmsetie`, event/cause codes, and several inline convenience wrappers. Integration is broad for IRQ, MMU, cache, and timing on VM-backed systems; this header is the architecture abstraction boundary.

## `sources/bpf-next/arch/hexagon/include/asm/intrinsics.h`
Maps a few compiler builtins to more readable macro names for vector multiply and count-leading-zero operations. This is toolchain glue rather than subsystem logic.

## `sources/bpf-next/arch/hexagon/include/asm/io.h`
Defines MMIO read/write primitives, `virt_to_phys`/`phys_to_virt`, and an `_PAGE_IOREMAP` encoding for device mappings. It depends on arch page/cache headers and includes generic I/O helpers afterward. This is low-level device access ABI; risk is that memory ordering is mostly left to `"memory"` clobbers and generic APIs.

## `sources/bpf-next/arch/hexagon/include/asm/irq.h`
Defines `HEXAGON_CPUINTS`, `NR_IRQS`, and declares `arch_do_IRQ`. It is the arch IRQ namespace contract used before pulling in generic IRQ definitions.

## `sources/bpf-next/arch/hexagon/include/asm/irqflags.h`
Implements local IRQ save/restore/enable/disable and interrupt-state queries using VM hypercalls (`__vmgetie`, `__vmsetie`). This is the interrupt-control layer for Hexagon-on-VM; study note is that IRQ state is modeled as a simple enable bit.

## `sources/bpf-next/arch/hexagon/include/asm/kgdb.h`
Defines Hexagon KGDB breakpoint parameters, register counts, and a trap instruction helper. It assumes a 4-byte breakpoint and fixed register packet sizes. Integration is debugger stub support.

## `sources/bpf-next/arch/hexagon/include/asm/linkage.h`
Defines assembly alignment macros `__ALIGN`/`__ALIGN_STR`. It is simple assembler support glue.

## `sources/bpf-next/arch/hexagon/include/asm/mem-layout.h`
Describes Hexagon virtual memory layout: `PAGE_OFFSET`, optional runtime `PHYS_OFFSET`, task/stack size, fixmap and PKMAP layout, and vmalloc bounds. Important symbols are `VMALLOC_START/END`, `FIXADDR_TOP/START`, `PKMAP_BASE`, and `MIN_KERNEL_SEG`. This is central to any MM code using virtual layout; risk is that many values are interdependent and some are derived from runtime `high_memory`.

## `sources/bpf-next/arch/hexagon/include/asm/mmu.h`
Defines `struct mm_context` with generation, page-table base, and vDSO pointer. Integration is MMU context-switch code and vDSO setup.

## `sources/bpf-next/arch/hexagon/include/asm/mmu_context.h`
Implements `switch_mm`/`activate_mm` for Hexagon by copying kernel PGD entries forward when generation changed and calling `__vmnewmap()` with the new page-table base. It assumes VM-backed MMU management and includes generic mm hooks/context helpers. Risk is that generation-based kernel mapping sync must stay coherent with PGD mutation elsewhere.
