## `sources/bpf-next/arch/parisc/kernel/perf_regs.c`
- Purpose/integration: PA-RISC perf register accessor used by `perf_event` register sampling; maps `struct pt_regs` into the perf ABI, validates user masks, selects 32-bit vs 64-bit sample ABI, and fills `struct perf_regs` for the current task.
- Key symbols/deps/risks/study notes: `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()` depend on `linux/perf_*` and `asm/ptrace.h`; `REG_RESERVED` rejects bits outside `PERF_REG_PARISC_MAX`. Visible risk: `PERF_REG_PARISC_IAOQ0 ... IAOQ1` returns `regs->iasq[...]` instead of `regs->iaoq[...]`, which looks like a real register mapping bug; `perf_get_regs_user()` ignores its `regs` parameter and always uses `task_pt_regs(current)`.

## `sources/bpf-next/arch/parisc/kernel/process.c`
- Purpose/integration: Architecture process/power/idle glue for reboot, power-off, CPU-idle-dead, thread cloning, and blocked-task unwind support. This is the bridge between generic task lifecycle code and PA-RISC firmware/PDC behavior.
- Key symbols/deps/risks/study notes: `machine_restart()`, `machine_power_off()`, `arch_cpu_idle_dead()`, `arch_cpu_idle()`, `copy_thread()`, `__get_wchan()` depend on PDC helpers, cache/TLB flushers, unwind code, and clone args. `copy_thread()` has distinct kernel-thread vs user-thread setup and manually seeds `ksp`, `kpc`, TLS, and function argument registers; study the 32/64-bit function-pointer handling and note that user-thread setup appears intentionally partial, relying on surrounding fork/clone state.

## `sources/bpf-next/arch/parisc/kernel/processor.c`
- Purpose/integration: CPU discovery and per-CPU bring-up logic; fills `boot_cpu_data`, claims processor devices via `parisc_driver`, initializes FP state and topology, and emits `/proc/cpuinfo` content.
- Key symbols/deps/risks/study notes: `processor_probe()`, `collect_boot_cpu_data()`, `init_per_cpu()`, `show_cpuinfo()`, `processor_init()` depend on PDC/PAT firmware calls, topology helpers, per-CPU `cpu_data`, cache reporting, and `register_parisc_driver()`. Visible risks are mostly bring-up fragility: heavy reliance on PAT/PDC invariants with `BUG_ON()`, and mixed boot/runtime state mutations (`boot_cpu_data.cpu_count`, topology, present CPUs) that must stay consistent across SMP and non-SMP builds.

## `sources/bpf-next/arch/parisc/kernel/ptrace.c`
- Purpose/integration: Implements PA-RISC `ptrace`, syscall tracing, regset exposure, compat offset translation, and stack/register query helpers for debugging/profiling subsystems.
- Key symbols/deps/risks/study notes: `arch_ptrace()`, `compat_arch_ptrace()`, `do_syscall_trace_enter()/exit()`, `gpr_get/set()`, `fpr_get/set()`, `task_user_regset_view()`, `regs_query_register_*()` depend on generic ptrace/regset code, thread flags, audit, seccomp, and tracepoints. Two visible risks stand out: `PTRACE_GET/SET*REGS` use `task_user_regset_view(current)` instead of `task_user_regset_view(child)`, which looks wrong for compat tracing, and `trace_sys_exit(regs, regs->gr[20])` passes the syscall number register rather than the visible return-value register `gr[28]`.

## `sources/bpf-next/arch/parisc/kernel/real2.S`
- Purpose/integration: Low-level real-mode call machinery for invoking firmware/IODC/PDC code from virtual-mode kernel context, including 32-bit and 64-bit entry paths plus mode-switch RFIs.
- Key symbols/deps/risks/study notes: `real32_call_asm`, `real64_call_asm`, `save_control_regs`, `restore_control_regs`, `rfi_virt2real`, `rfi_real2virt`, `__canonicalize_funcptr_for_compare` depend on PA-RISC PSW/control-register semantics and assembly macros from `asm/assembly.h`. Main study point is the exact mode transition sequence and saved control registers; visible risk is `save_cr_space` being a single global scratch buffer, which would be unsafe if concurrent real-mode calls can happen.

## `sources/bpf-next/arch/parisc/kernel/relocate_kernel.S`
- Purpose/integration: `kexec` relocation stub that disables translation, runs from a physical location, walks the `kimage->head` indirection/source/destination list, copies pages, and jumps into the new kernel with handoff parameters.
- Key symbols/deps/risks/study notes: `relocate_new_kernel`, `relocate_new_kernel_size`, and the `kexec_*` parameter slots/offset symbols are ABI-facing pieces used by the kexec loader. The code is tightly coupled to the generic kexec entry encoding bits (`IND_*`) and to PA-RISC RFI/PSW behavior; risk is mostly in the no-safety-net nature of physical-mode copying and the fact that any offset/layout drift breaks boot.

## `sources/bpf-next/arch/parisc/kernel/setup.c`
- Purpose/integration: Main PA-RISC boot setup path after early assembly; parses firmware boot args, initializes memory/cache/paging/PDC state, registers resources and CPUs, and then hands off to the generic kernel.
- Key symbols/deps/risks/study notes: `setup_cmdline()`, `setup_arch()`, `parisc_init()`, `start_parisc()` depend on `PAGE0`, PDC, memory inventory, topology, LED/chassis helpers, and `start_kernel()`. Study the split between `start_parisc()` early pre-MM bring-up and `setup_arch()` later generic-boot integration; visible risk is that `parisc_init_resources()` failures are printed/returned but `parisc_init()` does not branch on that return.

## `sources/bpf-next/arch/parisc/kernel/signal.c`
- Purpose/integration: Native PA-RISC signal delivery and return path, including rt frame construction/restoration, altstack handling, syscall restart policy, and VDSO trampoline handoff.
- Key symbols/deps/risks/study notes: `sys_rt_sigreturn()`, `setup_rt_frame()`, `handle_signal()`, `do_signal()`, `do_notify_resume()`, `check_syscallno_in_delay_branch()` depend on `ucontext`, `rt_sigframe`, VDSO symbols, ptrace single-step state, and compat hooks from `signal32.h`. Important study notes are that PA-RISC stacks grow upward here, syscall restart depends on delay-slot decoding, and `in_syscall` changes how IAOQ is reconstructed; the code is correctness-sensitive around function descriptors and restart trampolines.

## `sources/bpf-next/arch/parisc/kernel/signal32.c`
- Purpose/integration: Compat signal context save/restore for 32-bit user processes on a 64-bit kernel, including preservation of truncated upper halves via a hidden register file.
- Key symbols/deps/risks/study notes: `restore_sigcontext32()` and `setup_sigcontext32()` marshal `compat_sigcontext` plus `compat_regfile` into full 64-bit `pt_regs`. This file is ABI-fragile by design: user-visible 32-bit state is paired with a private trailing structure for upper halves, so layout changes or mismatched producer/consumer assumptions would silently corrupt compat signal handling.

## `sources/bpf-next/arch/parisc/kernel/signal32.h`
- Purpose/integration: Defines the compat `ucontext`, hidden `compat_regfile`, `compat_rt_sigframe`, and sizing constants used by `signal.c` and `signal32.c`.
- Key symbols/deps/risks/study notes: `struct compat_ucontext`, `struct compat_regfile`, `struct compat_rt_sigframe`, `PARISC_RT_SIGFRAME_SIZE32`, and the `restore/setup_sigcontext32()` declarations are the visible compat-frame contract. The hidden-register-file comment is the key study note: this is intentionally non-portable, not guaranteed-stable storage glued after the normal 32-bit frame.

## `sources/bpf-next/arch/parisc/kernel/smp.c`
- Purpose/integration: SMP IPI transport, secondary CPU boot/shutdown, per-CPU initialization, and hotplug coordination for PA-RISC.
- Key symbols/deps/risks/study notes: `ipi_interrupt()`, `ipi_send()`, `smp_callin()`, `smp_boot_one_cpu()`, `__cpu_up()`, `__cpu_disable()`, `arch_cpuhp_cleanup_dead_cpu()` depend on per-CPU `cpu_data`, PDC rendezvous, IRQ init, scheduler IPIs, and topology/hotplug helpers. Study the boot handshake through `cpu_now_booting` and PDC rendezvous; visible risks are fixed-time waits/sleeps during shutdown and the delicate interaction between pending IPI bits, locks, and interrupt state.

## `sources/bpf-next/arch/parisc/kernel/stacktrace.c`
- Purpose/integration: Thin arch wrapper exposing stack walking to the generic stacktrace APIs using the PA-RISC unwinder.
- Key symbols/deps/risks/study notes: `walk_stackframe()`, `arch_stack_walk()`, and `arch_stack_walk_reliable()` depend entirely on `asm/unwind.h` and `__kernel_text_address()`. The “reliable” variant unconditionally returns success after using the same unwinder, so reliability is only as strong as the underlying unwind metadata/path.

## `sources/bpf-next/arch/parisc/kernel/sys_parisc.c`
- Purpose/integration: PA-RISC syscall wrappers and mmap-layout policy, mainly for ABI quirks, shared-memory color alignment, stack-limit handling, split 64-bit arguments on 32-bit ABIs, and compatibility shims for legacy flag values.
- Key symbols/deps/risks/study notes: `arch_get_unmapped_area*_common()`, `mmap_upper_limit()`, `sys_mmap*()`, `parisc_*64` wrappers, `parisc_personality()`, `FIX_O_NONBLOCK()`, `parisc_madvise()` depend on MM internals, `rlimit`, compat state, and syscall core helpers. Good study targets are the color-alignment logic and the legacy ABI translation wrappers; visible risks are long-lived compatibility shims with “remove later” comments and policy that differs by `USER_WIDE_MODE`.

## `sources/bpf-next/arch/parisc/kernel/sys_parisc32.c`
- Purpose/integration: Minimal stub layer for 32-on-64 syscalls that have no implementation.
- Key symbols/deps/risks/study notes: `sys32_unimplemented()` just logs the task and syscall number from `%r20` then returns `-ENOSYS`. Integration is via the generated syscall table, so the important study point is where this stub is referenced in `syscall.tbl`.

## `sources/bpf-next/arch/parisc/kernel/syscall.S`
- Purpose/integration: Core syscall entry/gateway-page implementation, including privileged gateway-page layout, traced vs non-traced syscall entry, compat/native syscall table dispatch, and “light-weight syscall” atomic primitives used from userspace.
- Key symbols/deps/risks/study notes: fixed offsets matter: `lws_entry` at `0xb0`, `set_thread_pointer` at `0xe0`, `linux_gateway_entry` at `0x100`; tables `lws_table`, `sys_call_table`, `sys_call_table64`, and lock array `lws_lock_start` are ABI-critical. Highest-risk areas are the duplicated trace/non-trace entry paths that must stay in sync, the execute-only gateway constraints, and the large body of inline atomic LWS code with exception-table recovery and user/kernel privilege transitions.

## `sources/bpf-next/arch/parisc/kernel/syscalls/Makefile`
- Purpose/integration: Kbuild glue that generates PA-RISC syscall number headers and syscall table include files from `syscall.tbl`.
- Key symbols/deps/risks/study notes: emits `unistd_32.h`, `unistd_64.h`, `syscall_table_32.h`, and `syscall_table_64.h` using `scripts/syscallhdr.sh` and `scripts/syscalltbl.sh`. This file is straightforward; the main study point is that assembly in `syscall.S` consumes the generated table headers, so table generation is part of the syscall ABI pipeline.

## `sources/bpf-next/arch/parisc/kernel/syscalls/syscall.tbl`
- Purpose/integration: Single source of truth for PA-RISC syscall numbering and native/compat entrypoint selection across common/32/64 ABIs.
- Key symbols/deps/risks/study notes: the table wires many arch wrappers from `sys_parisc.c`/`sys_parisc32.c` and several compat entrypoints into generated headers consumed by `syscall.S`. Study points are arch-specific wrappers like `parisc_madvise`, split-argument syscalls, and reserved ranges; any renumbering or entry mismatch is an ABI break.

## `sources/bpf-next/arch/parisc/kernel/time.c`
- Purpose/integration: Timer interrupt, clockevent, clocksource, persistent clock, RTC registration, and profiling-PC support for PA-RISC using CR16/PAGE0 timing.
- Key symbols/deps/risks/study notes: `timer_interrupt()`, `parisc_clockevent_init()`, `time_init()`, `read_persistent_clock64()`, `profile_pc()` depend on clockevents/clocksource core, `PAGE0->mem_10msec`, PDC TOD, and SMP lock-function detection. Study the simple CR16-based periodic/oneshot reprogramming; visible limitations are that the 64-bit platform counter is only logged, not used, and the generic RTC path is bounded by firmware’s 32-bit TOD setter.

## `sources/bpf-next/arch/parisc/kernel/toc.c`
- Purpose/integration: High-priority TOC/NMI-like crash capture path that reads PIM state from firmware, converts it into `pt_regs`, serializes console dumping, optionally enters KGDB, and forces reboot.
- Key symbols/deps/risks/study notes: `toc20_to_pt_regs()`, `toc11_to_pt_regs()`, `toc_intr()`, `setup_toc()` depend on PDC PIM calls, per-CPU `toc_stack`, `show_regs()`, and firmware vector registration in `PAGE0`. The critical study point is the firmware checksum/registration handshake; operationally, secondaries spin forever after dumping while CPU0 delays then reboots.

## `sources/bpf-next/arch/parisc/kernel/toc_asm.S`
- Purpose/integration: Assembly TOC handler that switches to the per-CPU TOC stack, snapshots FP state, reestablishes virtual mappings, and calls `toc_intr()`.
- Key symbols/deps/risks/study notes: `toc_handler`, `toc_handler_csum`, and `toc_handler_size` are exported so `toc.c` can register and checksum the handler in firmware tables. This code is tightly coupled to per-CPU offsets, `swapper_pg_dir`, and the checksum range ending at `toc_handler_size`; any instruction/layout drift changes the checksum contract.

## `sources/bpf-next/arch/parisc/kernel/topology.c`
- Purpose/integration: Populates generic CPU topology from PA-RISC CPU location metadata and registers CPU devices.
- Key symbols/deps/risks/study notes: `store_cpu_topology()` and `init_cpu_topology()` depend on `cpu_topology[]`, per-CPU `cpu_data`, `register_cpu()`, and sibling-mask helpers. The mapping is intentionally simple: `core_id` and `package_id` are inferred from `cpu_loc`, so it may not model more complex topologies beyond what firmware exposes here.

## `sources/bpf-next/arch/parisc/kernel/traps.c`
- Purpose/integration: Central trap/interruption dispatcher, register dumping, fatal-oops path, break/kprobe/kgdb handling, HPMC/LPMC handling, and page-fault routing.
- Key symbols/deps/risks/study notes: `show_regs()`, `die_if_kernel()`, `handle_break()`, `handle_interruption()`, `parisc_terminate()`, `early_trap_init()` depend on unwind, PDC, page-fault code, perf software events, kfence, kgdb, and kprobes. This is one of the highest-risk files: it mixes user-signal delivery, kernel fatal paths, firmware crash-state import, and special-case emulation/fixups; visible oddity is `is_valid_bugaddr()` always returning `1`, which weakens validation.

## `sources/bpf-next/arch/parisc/kernel/unaligned.c`
- Purpose/integration: Software emulator for unaligned memory accesses, decoding many PA-RISC integer and FP load/store forms and replaying them with fault recovery.
- Key symbols/deps/risks/study notes: `handle_unaligned()`, `check_unaligned()`, and helpers like `emulate_ldh/ldw/ldd/sth/stw/std` depend on inline assembly, exception tables, perf accounting, and signal delivery. Study the opcode masks and post-modify base updates carefully; risk is high because partial opcode coverage or a decode mistake silently corrupts architectural state, especially across 32/64-bit and FP cases.

## `sources/bpf-next/arch/parisc/kernel/unaligned.h`
- Purpose/integration: Minimal header exposing the unaligned trap handlers to `traps.c`.
- Key symbols/deps/risks/study notes: only declares `handle_unaligned()` and `check_unaligned()`. It is intentionally tiny; the interesting behavior is entirely in `unaligned.c`.

## `sources/bpf-next/arch/parisc/kernel/unwind.c`
- Purpose/integration: Kernel stack unwinder backed by `.unwind` tables plus heuristic fallback paths, used by stacktrace, wchan lookup, and trap/oops reporting.
- Key symbols/deps/risks/study notes: `unwind_init()`, `unwind_table_add/remove()`, `unwind_frame_init*()`, `unwind_once()`, `return_address()` depend on linker-provided unwind sections, module unwind tables, task stack layout, and several hard-coded special frames (`handle_interruption`, `intr_return`, `_switch_to`, etc.). The blind fallback path is explicitly weak for module frames and missing unwind info, so reliability depends heavily on correct unwind metadata.

## `sources/bpf-next/arch/parisc/kernel/vdso.c`
- Purpose/integration: Maps the 32-bit or 64-bit vDSO into user processes, tracks its base in `mm->context`, and prepares the page lists for `vm_special_mapping`.
- Key symbols/deps/risks/study notes: `arch_setup_additional_pages()`, `vdso_mremap()`, `vdso_setup_pages()`, `vdso_init()` depend on `vdso{32,64}_{start,end}` blobs, VMA installation helpers, randomization, and compat task detection. Visible risk: on `_install_special_mapping()` failure, `do_munmap()` is called for one page (`PAGE_SIZE`) rather than the full attempted length, which looks suspicious if the chosen area spans more than one page.

## `sources/bpf-next/arch/parisc/kernel/vdso32/Makefile`
- Purpose/integration: Builds the 32-bit PA-RISC vDSO shared object, its wrapper object, and generated symbol-offset header.
- Key symbols/deps/risks/study notes: disables sanitizers/profiling, uses `CROSS32CC`, links `vdso32.so` with `vdso32.lds`, wraps it via `vdso32_wrapper.o`, and generates `include/generated/vdso32-offsets.h` from `nm` output. Study points are the custom toolchain split and the fact that this build is intentionally freestanding and stripped down.

## `sources/bpf-next/arch/parisc/kernel/vdso32/gen_vdso_offsets.sh`
- Purpose/integration: Extracts `__kernel_*` symbol offsets from the built 32-bit vDSO ELF and emits preprocessor macros.
- Key symbols/deps/risks/study notes: the script is just a `sed` filter producing `#define vdso32_offset_* 0x...`. It is simple but format-sensitive: any symbol naming drift or `nm` output shape change breaks offset header generation.

## `sources/bpf-next/arch/parisc/kernel/vdso32/note.S`
- Purpose/integration: Emits PT_NOTE payload in the vDSO, currently a kernel-version note.
- Key symbols/deps/risks/study notes: the `ASM_ELF_NOTE_BEGIN/END` macros create `.note.kernel-version` with `UTS_SYSNAME` and `LINUX_VERSION_CODE`. This is metadata-only; ABI impact is limited to userland tools that inspect vDSO notes.

## `sources/bpf-next/arch/parisc/kernel/vdso32/restart_syscall.S`
- Purpose/integration: Tiny vDSO trampoline that reloads the saved return pointer and re-enters the gateway page with `__NR_restart_syscall`.
- Key symbols/deps/risks/study notes: `__kernel_restart_syscall` depends on stack layout and the fixed gateway entry at `0x100(%sr2,%r0)`. It is extremely small but ABI-critical because signal restart logic in `signal.c` points user return flow here.

## `sources/bpf-next/arch/parisc/kernel/vdso32/sigtramp.S`
- Purpose/integration: 32-bit vDSO signal trampoline plus DWARF unwind metadata for GDB/unwinders to recover `mcontext` from an upward-growing PA-RISC signal frame.
- Key symbols/deps/risks/study notes: `__kernel_sigtramp_rt`, the fixed 64-byte-aligned header word `SIGFRAME_CONTEXT_REGS32`, and the `.eh_frame` CIE/FDE are tightly coupled to GDB expectations and to `signal.c`’s `in_syscall` convention via `%r25`. This is highly ABI-sensitive: the comments explicitly warn not to change the instruction sequence.

## `sources/bpf-next/arch/parisc/kernel/vdso32/vdso32.lds.S`
- Purpose/integration: Linker script defining the 32-bit vDSO ELF layout, PHDRs, discarded sections, and exported symbol version map.
- Key symbols/deps/risks/study notes: controls text/note/dynamic placement and exports `__vdso_gettimeofday`, `__vdso_clock_gettime`, `__vdso_clock_gettime64`, `__kernel_sigtramp_rt32`, and `__kernel_restart_syscall32`. Visible study point/risk: the export names shown here have `32` suffixes, while the visible assembly sources define unsuffixed `__kernel_sigtramp_rt` and `__kernel_restart_syscall`, so name-aliasing must come from elsewhere or this is inconsistent.

## `sources/bpf-next/arch/parisc/kernel/vdso32/vdso32_generic.c`
- Purpose/integration: C implementations of vDSO entrypoints that simply fall back to real syscalls rather than using a fast userspace time algorithm.
- Key symbols/deps/risks/study notes: `__vdso_gettimeofday()`, `__vdso_clock_gettime()`, and `__vdso_clock_gettime64()` use the `syscall2` helper and numbers from `uapi/asm/unistd_32.h`. Integration is minimal: this vDSO is more of an ABI wrapper than a performance optimization.

## `sources/bpf-next/arch/parisc/kernel/vdso32/vdso32_wrapper.S`
- Purpose/integration: Embeds the built `vdso32.so` into the kernel image as page-aligned binary data.
- Key symbols/deps/risks/study notes: exports `vdso32_start` and `vdso32_end` around an `.incbin` of the built shared object. `vdso.c` depends directly on these symbols to map vDSO pages into user space.

## `sources/bpf-next/arch/parisc/kernel/vdso64/Makefile`
- Purpose/integration: 64-bit counterpart to the vDSO32 build rules, using the native compiler/toolchain and generating `vdso64.so` plus offsets.
- Key symbols/deps/risks/study notes: same general pattern as the 32-bit makefile, but with native `CC`/`NM` and no `CROSS32CC`. Important integration point is the generated `include/generated/vdso64-offsets.h`, which visible sources such as signal handling can use for symbol placement.

## `sources/bpf-next/arch/parisc/kernel/vdso64/gen_vdso_offsets.sh`
- Purpose/integration: 64-bit vDSO symbol-offset extractor.
- Key symbols/deps/risks/study notes: identical structure to the 32-bit version, emitting `vdso64_offset_*` macros from `nm` output. Same format fragility applies.

## `sources/bpf-next/arch/parisc/kernel/vdso64/note.S`
- Purpose/integration: Reuses the 32-bit note source for the 64-bit vDSO build.
- Key symbols/deps/risks/study notes: literally `#include "../vdso32/note.S"`, so note payload stays synchronized across both ABIs. The dependency is explicit source reuse rather than duplication.

## `sources/bpf-next/arch/parisc/kernel/vdso64/restart_syscall.S`
- Purpose/integration: Reuses the shared restart-syscall trampoline source for the 64-bit vDSO build.
- Key symbols/deps/risks/study notes: includes the 32-bit source, which already has `__VDSO64__` conditionals for stack-width differences. The study point is that ABI differences are handled in the shared assembly rather than separate files.

## `sources/bpf-next/arch/parisc/kernel/vdso64/sigtramp.S`
- Purpose/integration: 64-bit vDSO signal trampoline and unwind metadata, analogous to the 32-bit version but with 64-bit frame sizing, register numbering, and data-alignment factors.
- Key symbols/deps/risks/study notes: `__kernel_sigtramp_rt`, `SIGFRAME_CONTEXT_REGS`, and the `.eh_frame` encoding are tightly coupled to GDB, unwinding, and `signal.c`’s rt-sigreturn path. Like the 32-bit version, the instruction sequence and alignment are ABI-critical and intentionally rigid.
