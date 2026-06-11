## `sources/bpf-next/arch/powerpc/kernel/tm.S`
- Purpose: low-level PowerPC transactional memory save/restore paths. `tm_enable`, `tm_disable`, `tm_save_sprs`, `tm_restore_sprs`, `tm_abort`, `tm_reclaim`, and `__tm_recheckpoint` manipulate TM SPRs and checkpointed thread state during context switch and fault recovery.
- Important symbols/config: heavy use of `thread_struct`/`pt_regs` offsets, PACA scratch fields, `TRECLAIM`/`TRECHKPT`, and `CONFIG_VSX`/`CONFIG_ALTIVEC` gates for FP/VR/VSR save macros. It explicitly toggles MSR bits (`TM`, `FP`, `VEC`, `VSX`, `RI`, `EE`) and stores TAR/DSCR/AMR/PPR/TEXASR/TFHAR/TFIAR.
- Integration/risk/study notes: tightly coupled to `traps.c` TM-unavailable handlers and scheduler restore paths; correctness depends on exact stack/PACA layout and recoverability rules while `MSR_RI=0`. The bug traps show invariants worth studying first: reclaim expects suspended state, recheckpoint expects `TEXASR_FS` set and non-transactional MSR before `TRECHKPT`.

## `sources/bpf-next/arch/powerpc/kernel/trace/Makefile`
- Purpose: selects PowerPC tracing objects and disables instrumentation on sensitive ftrace code.
- Important symbols/config: `CONFIG_FUNCTION_TRACER` picks either patchable-entry or classic PPC64 implementations; `CONFIG_TRACING` adds `trace_clock.o`; `CONFIG_PPC64`/`CONFIG_PPC32` choose `obj64-y` vs `obj32-y`.
- Integration/risk/study notes: GCOV/KCOV/KCSAN/UBSAN are disabled for ftrace objects because self-instrumenting code patchers are fragile. Build selection here explains why both `ftrace.c` and `ftrace_64_pg.c` coexist.

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace.c`
- Purpose: modern PowerPC ftrace text patching path, especially for patchable function entry and out-of-line stubs.
- Important symbols/config: `ftrace_call_adjust()`, `ftrace_get_call_inst()`, `ftrace_init_ool_stub()`, `ftrace_replace_code()`, `ftrace_init_nop()`, `ftrace_dyn_arch_init()`, and graph hook `ftrace_graph_func()`. Key configs are `CONFIG_ARCH_USING_PATCHABLE_FUNCTION_ENTRY`, `CONFIG_PPC_FTRACE_OUT_OF_LINE`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `...WITH_REGS`, `...WITH_DIRECT_CALLS`, and `CONFIG_MODULES`.
- Integration/risk/study notes: depends on `asm/text-patching.h`, instruction decoders, module trampolines, reserved `.tramp.ftrace.*` areas, and assembly entry stubs. Main risk is instruction-sequence drift: several paths assume exact emitted NOP/`mflr`/branch patterns and module/global-entry quirks, including a Clang PPC64 workaround.

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace_64_pg.c`
- Purpose: older/classic PPC64 ftrace implementation for non-patchable-entry kernels, including branch trampolines and module call rewriting.
- Important symbols/config: `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_modify_call()`, `setup_mcount_compiler_tramp()`, `find_ftrace_tramp()`, `ftrace_dyn_arch_init()`, and function-graph helpers. It distinguishes in-range REL24 branches from out-of-range trampoline cases.
- Integration/risk/study notes: tightly coupled to compiler-generated `_mcount` long-branch stubs, module arch trampolines, and entry assembly in `ftrace_64_pg_entry.S`. Fragility comes from validating live opcodes and ABI-specific TOC restore sequences; wrong expectations lead to patch refusal rather than silent corruption.

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace_64_pg_entry.S`
- Purpose: PPC64 assembly entry/exit stubs for classic `_mcount`-based ftrace and function graph tracing.
- Important symbols/config: exports `ftrace_caller`, `ftrace_call`, optional `ftrace_graph_call`/`ftrace_graph_caller`, `_mcount`, `return_to_handler`, and reserves `.tramp.ftrace.text`/`.init` space. Uses TOC switching, saves LR/caller frame state, and tailors behavior under `CONFIG_FUNCTION_GRAPH_TRACER`.
- Integration/risk/study notes: C patchers rewrite branches targeting the labels defined here, so instruction layout is ABI. Study alongside `ftrace_64_pg.c` because trampoline initialization and runtime patching assume these exact labels and stack slots.

## `sources/bpf-next/arch/powerpc/kernel/trace/ftrace_entry.S`
- Purpose: generic/modern ftrace assembly callers for regs and non-regs modes, direct calls, out-of-line stubs, livepatch handoff, and graph return hijacking.
- Important symbols/config: macros `ftrace_regs_entry/exit/func`, symbols `ftrace_regs_caller`, `ftrace_caller`, `ftrace_stub`, `ftrace_stub_direct_tramp`, livepatch-only `livepatch_handler`, graph `return_to_handler`, and optional OOL stub reservation block. Config switches include `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `...WITH_DIRECT_CALLS`, `CONFIG_PPC_FTRACE_OUT_OF_LINE`, `CONFIG_LIVEPATCH_64`, and `CONFIG_FUNCTION_GRAPH_TRACER`.
- Integration/risk/study notes: this is the ABI bridge between compiler-inserted profiling points and C ftrace core. Highest-risk areas are NIP/LR reconstruction for out-of-line stubs, direct-call detection through saved `orig_gpr3`, and livepatch’s no-stack-frame transition logic.

## `sources/bpf-next/arch/powerpc/kernel/trace/trace_clock.c`
- Purpose: architecture trace clock backend returning the PowerPC timebase.
- Important symbols/config: single `notrace` function `trace_clock_ppc_tb()` delegates to `get_tb()`.
- Integration/risk/study notes: tiny but important for tracing timestamps; `notrace` avoids recursion into ftrace. Precision/ordering semantics are inherited entirely from the platform timebase.

## `sources/bpf-next/arch/powerpc/kernel/traps.c`
- Purpose: central PowerPC exception/trap handling, signal delivery, instruction emulation, machine check/NMI paths, facility-unavailable handling, TM interactions, and emulated-instruction statistics.
- Important symbols/config: broad surface including `die()/oops_*()`, `_exception*()`, `system_reset_exception`, machine-check handlers, `do_program_check()`, `alignment_exception`, `facility_unavailable_exception`, TM unavailable handlers, `emulate_instruction()`, `emulate_math()`, and optional debugfs-backed `ppc_emulated`. Major configs: `CONFIG_PPC_TRANSACTIONAL_MEM`, `CONFIG_VSX`, `CONFIG_ALTIVEC`, `CONFIG_PPC64`, `CONFIG_PPC_ADV_DEBUG_REGS`, `CONFIG_SPE`, `CONFIG_MATH_EMULATION`, `CONFIG_PPC_EMULATED_STATS`.
- Integration/risk/study notes: depends on many arch helpers (`tm.S`, `vecemu.c`, perf, kprobes, RTAS/OPAL, paca/NMI state) and encodes many user/kernel-mode divergence rules. Main risks are context sensitivity and recoverability: several handlers must not enable IRQs, TM emulation may force aborts, and fault classification depends on exact MSR/ESR bits.

## `sources/bpf-next/arch/powerpc/kernel/ucall.S`
- Purpose: minimal ultravisor call wrapper.
- Important symbols/config: exported `ucall_norets` issues `sc 2` then returns with status in `r3`.
- Integration/risk/study notes: ABI surface is tiny and assembly-only; caller must understand ultravisor convention and return semantics. No argument marshalling or error translation happens here.

## `sources/bpf-next/arch/powerpc/kernel/udbg.c`
- Purpose: early/polling debug console framework exposing `udbg_putc/getc/flush` hooks and an optional early boot console.
- Important symbols/config: `udbg_early_init()` selects one backend by `CONFIG_PPC_EARLY_DEBUG_*`, `udbg_puts()/write()/printf()/progress()` provide helpers, and `register_early_udbg_console()` registers a `struct console` if `CONFIG_PPC_EARLY_DEBUG` is on.
- Integration/risk/study notes: integration is through backend-specific initializers and global function pointers rather than a device model. The comment is explicit: enabling a platform-specific early backend can make the kernel unbootable elsewhere.

## `sources/bpf-next/arch/powerpc/kernel/udbg_16550.c`
- Purpose: NS16550-based `udbg` backend with PIO, MMIO, PASemi real-mode, 44x, and fixed early-ioremap startup support.
- Important symbols/config: UART register constants, backend hooks `udbg_uart_in/out`, setup/probe helpers, and init entrypoints such as `udbg_uart_init_pio/mmio()`, `udbg_uart_setup()`, `udbg_probe_uart_speed()`, and `udbg_init_debug_16550()`. `early_initcall(udbg_init_debug_16550_ioremap)` converts the temporary early mapping into a permanent one.
- Integration/risk/study notes: depends on `asm/io.h`, `early_ioremap`, and some real-mode accessors. There appears to be a suspicious logic inversion in `udbg_uart_getc_poll()` returning a byte when `LSR_DR` is clear; that is worth checking against the intended poll API and upstream history.

## `sources/bpf-next/arch/powerpc/kernel/uprobes.c`
- Purpose: PowerPC architecture support for uprobes, out-of-line execution, and uretprobe return-address hijacking.
- Important symbols/config: `arch_uprobe_analyze_insn()`, `arch_uprobe_pre_xol()/post_xol()/abort_xol()`, `arch_uprobe_skip_sstep()`, notifier `arch_uprobe_exception_notify()`, and `arch_uretprobe_hijack_return_addr()`. It rejects unaligned or un-single-step-able instructions and special-cases prefixed instructions near 64-byte boundaries.
- Integration/risk/study notes: depends on `asm/sstep.h`, PowerPC instruction helpers, and die notifiers from trap handling. Correctness hinges on preserving `thread.trap_nr` across XOL and on branch-emulation behavior noted in the post-XOL comment.

## `sources/bpf-next/arch/powerpc/kernel/vdso.c`
- Purpose: sets up PowerPC vDSO/vvar mappings, tracks the active vDSO base in `mm->context`, applies feature fixups, populates syscall maps, and exposes per-CPU data for `getcpu`.
- Important symbols/config: `arch_setup_additional_pages()`, `vdso32_spec`/`vdso64_spec`, `vdso_fixup_features()`, `vdso_setup_syscall_map()`, `vdso_getcpu_init()`, and `vdso_init()`. It uses embedded blobs `vdso32_start/end` and `vdso64_start/end` and `vm_special_mapping` hooks for mremap/close.
- Integration/risk/study notes: linker-script-generated symbol ranges and datastore layout are ABI for userspace. Mapping alignment, fixup section boundaries, and `mm->context.vdso` lifetime handling are the critical study points.

## `sources/bpf-next/arch/powerpc/kernel/vdso/Makefile`
- Purpose: builds 32-bit and 64-bit PowerPC vDSO shared objects, C wrappers, linker scripts, and generated offset headers.
- Important symbols/config: `obj-vdso32/64`, custom compile/link rules, `VDSOCC`, `CC32FLAGSREMOVE`, `ldflags-y`, and generation of `include/generated/vdso{32,64}-offsets.h` via helper scripts. It conditionally injects generic `c-gettimeofday-y`/`c-getrandom-y` sources and works around Go/r30 and clang 32-bit flag issues.
- Integration/risk/study notes: vDSO builds deliberately strip many kernel build flags (`ftrace`, stack protector, latent entropy, some clang defines) because user ABI blobs must be tiny and toolchain-compatible. This file is the build contract for all `vdso/*.S` and `vget*` objects.

## `sources/bpf-next/arch/powerpc/kernel/vdso/cacheflush.S`
- Purpose: vDSO implementation of `__kernel_sync_dicache(start, end)` for userspace cache management.
- Important symbols/config: uses feature fixups to fast-path coherent icache systems, otherwise reads cache block sizes from the vDSO datapage on PPC64 or uses compile-time `L1_CACHE_*` on PPC32. It emits `dcbst`, `sync`, `icbi`, and `isync`.
- Integration/risk/study notes: ABI-visible symbol exported through the vDSO linker scripts. Study the `BEGIN_FTR_SECTION` split because runtime patching changes control flow based on CPU coherency support.

## `sources/bpf-next/arch/powerpc/kernel/vdso/datapage.S`
- Purpose: vDSO accessors for syscall availability bitmap and timebase frequency.
- Important symbols/config: `__kernel_get_syscall_map()` returns either `CFG_SYSCALL_MAP32` or `CFG_SYSCALL_MAP64` and optionally writes `NR_syscalls`; `__kernel_get_tbfreq()` returns `CFG_TB_TICKS_PER_SEC`.
- Integration/risk/study notes: depends on datastore layout macros from `vdso_datapage.h` and symbol offsets generated from the final blob. This is simple ABI glue and a good entry point for understanding the vDSO datapage contract.

## `sources/bpf-next/arch/powerpc/kernel/vdso/gen_vdso32_offsets.sh`
- Purpose: extracts `VDSO_*` symbol offsets from the built 32-bit vDSO and emits C preprocessor defines.
- Important symbols/config: sed transforms `nm` output into `#define vdso32_offset_<sym> 0x<addr>`.
- Integration/risk/study notes: invoked by the vDSO Makefile; offset stability matters to kernel-side consumers of embedded blobs. The script is intentionally separate because doing this inline in Kbuild caused rebuild churn.

## `sources/bpf-next/arch/powerpc/kernel/vdso/gen_vdso64_offsets.sh`
- Purpose: 64-bit twin of the 32-bit offset generator.
- Important symbols/config: emits `vdso64_offset_*` defines from `nm` output using the same sed pattern.
- Integration/risk/study notes: build-only tooling, but it codifies the symbol naming convention the linker scripts must maintain.

## `sources/bpf-next/arch/powerpc/kernel/vdso/getcpu.S`
- Purpose: vDSO `__kernel_getcpu()` implementation.
- Important symbols/config: PPC64 reads packed CPU/node from `SPRN_SPRG_VDSO_READ`; non-SMP 32-bit returns zeros without touching SPRs. It conditionally stores into caller-provided `cpu`/`node` pointers and always reports success.
- Integration/risk/study notes: relies on `vdso_getcpu_init()` in `vdso.c` to seed the SPRG field. ABI is intentionally trivial; the config split explains why the linker scripts only export it in supported cases.

## `sources/bpf-next/arch/powerpc/kernel/vdso/getrandom.S`
- Purpose: assembly entry wrapper for vDSO `__kernel_getrandom`.
- Important symbols/config: macro `cvdso_call` creates two minimal stack frames, preserves LR and TOC, calls `__c_kernel_getrandom`, then converts negative C return codes into errno-style condition-register signaling.
- Integration/risk/study notes: this wrapper mirrors the gettimeofday wrapper pattern and exists because callers may not have a compliant frame. The stack/TOC save protocol is ABI-sensitive on PPC64.

## `sources/bpf-next/arch/powerpc/kernel/vdso/gettimeofday.S`
- Purpose: assembly wrappers exposing `__kernel_gettimeofday`, `clock_gettime`, `clock_getres`, `time`, and 32-bit-only time64 variants from vDSO C helpers.
- Important symbols/config: macro `cvdso_call` saves LR/TOC, fetches the vDSO time datapage, calls `__c_kernel_*`, and normalizes return/error behavior; `call_time=1` adjusts argument placement for `time()`.
- Integration/risk/study notes: these are thin ABI veneers over `vgettimeofday.c` and generic `__cvdso_*` helpers. The dual-frame setup and argument-register differences are the main assembly details to study.

## `sources/bpf-next/arch/powerpc/kernel/vdso/note.S`
- Purpose: emits ELF note metadata into the vDSO PT_NOTE segment.
- Important symbols/config: assembler macros define a `UTS_SYSNAME`-named `.note.kernel-version` carrying `LINUX_VERSION_CODE`, plus `BUILD_SALT`.
- Integration/risk/study notes: consumed indirectly by tooling/debuggers rather than kernel runtime. Linker scripts explicitly place `.note.*` into `PT_NOTE`.

## `sources/bpf-next/arch/powerpc/kernel/vdso/sigtramp32.S`
- Purpose: 32-bit signal trampoline entrypoints and DWARF unwind metadata for vDSO-based `sigreturn`/`rt_sigreturn`.
- Important symbols/config: `__kernel_sigtramp32` and `__kernel_sigtramp_rt32` perform `sc` syscalls; a large `.eh_frame` block describes saved GPR/FP/VMX state layout relative to `pt_regs`.
- Integration/risk/study notes: this is pure ABI for userspace unwinding and signal return. The unwind expressions are dense but important: they encode stack frame layouts the kernel signal path must continue to honor.

## `sources/bpf-next/arch/powerpc/kernel/vdso/sigtramp64.S`
- Purpose: 64-bit realtime signal trampoline and unwind metadata.
- Important symbols/config: split entrypoints `__kernel_start_sigtramp_rt64` and `__kernel_sigtramp_rt64` implement handler call/return sequencing, followed by compatibility padding and a `.eh_frame` description for 64-bit `pt_regs` and optional VMX state.
- Integration/risk/study notes: the symbol split is deliberate so glibc can identify the frame while the kernel jumps to the start label; linker script exports `VDSO_sigtramp_rt64 = __kernel_start_sigtramp_rt64`. Unwind metadata is again ABI-critical.

## `sources/bpf-next/arch/powerpc/kernel/vdso/vdso32.lds.S`
- Purpose: linker script for the 32-bit PowerPC vDSO shared object.
- Important symbols/config: defines one RX PT_LOAD plus PT_NOTE/PT_DYNAMIC/PT_GNU_EH_FRAME, places fixup sections (`__ftr_fixup`, `__mmu_ftr_fixup`, `__lwsync_fixup`, optional `__fw_ftr_fixup`), exports the public symbol version set, and aliases `VDSO_sigtramp*`.
- Integration/risk/study notes: this controls final memory layout, exported ABI, and discard policy. Any section-name or symbol-name change must stay aligned with `vdso.c`, offset-generator scripts, and userspace expectations.

## `sources/bpf-next/arch/powerpc/kernel/vdso/vdso64.lds.S`
- Purpose: 64-bit vDSO linker script.
- Important symbols/config: same general structure as the 32-bit script, but includes `.sfpr`, mandatory firmware fixup section, a different exported symbol set, and aliases `VDSO_sigtramp_rt64` to `__kernel_start_sigtramp_rt64`.
- Integration/risk/study notes: also governs final GOT/TOC placement and removal of `.opd`/PLT/glink sections. It is a key binary-tooling file for understanding the embedded 64-bit blob.

## `sources/bpf-next/arch/powerpc/kernel/vdso/vgetrandom-chacha.S`
- Purpose: stack-minimizing PowerPC implementation of ChaCha20 block generation for vDSO getrandom support.
- Important symbols/config: `__arch_chacha20_blocks_nostack` reads an 8-word key plus 64-bit counter, runs 10 double-rounds using the `quarterround4` macro over 16 state registers, writes 64-byte blocks, and updates the counter in place. PPC32/PPC64 and endianness paths differ in save/restore and stores.
- Integration/risk/study notes: performance-sensitive cryptographic primitive used by generic vDSO getrandom code. The file claims “does not spill to the stack” conceptually, but it still saves callee-saved state and the counter pointer around execution; the practical point is no per-round state spilling.

## `sources/bpf-next/arch/powerpc/kernel/vdso/vgetrandom.c`
- Purpose: trivial C bridge from PowerPC-named vDSO symbol to generic `__cvdso_getrandom`.
- Important symbols/config: single `__c_kernel_getrandom()` function forwards `(buffer,len,flags,opaque_state,opaque_len)`.
- Integration/risk/study notes: useful mainly because the assembly wrapper calls this exact symbol; behavior is inherited from generic vDSO code, not implemented here.

## `sources/bpf-next/arch/powerpc/kernel/vdso/vgettimeofday.c`
- Purpose: PowerPC-named C entrypoints that forward to generic `__cvdso_*` time helpers.
- Important symbols/config: 64-bit exports `__c_kernel_clock_gettime`, `__c_kernel_clock_getres`; 32-bit additionally exports time64 variants. `__c_kernel_gettimeofday()` and `__c_kernel_time()` are common.
- Integration/risk/study notes: architecture-specific only in type signatures and naming. The real time logic lives in generic `__cvdso_*` helpers and the vDSO time datapage.

## `sources/bpf-next/arch/powerpc/kernel/vdso32_wrapper.S`
- Purpose: embeds the built `vdso32.so.dbg` blob into the kernel image.
- Important symbols/config: defines page-aligned `vdso32_start`/`vdso32_end` in `.data..ro_after_init` and uses `.incbin`.
- Integration/risk/study notes: `vdso.c` maps pages from this blob into user processes. The wrapper makes the generated ELF a first-class kernel binary asset.

## `sources/bpf-next/arch/powerpc/kernel/vdso64_wrapper.S`
- Purpose: embeds the built 64-bit vDSO blob.
- Important symbols/config: same pattern as the 32-bit wrapper with `vdso64_start`/`vdso64_end`.
- Integration/risk/study notes: this file is part of the kernel/vDSO ABI pipeline rather than logic, but without it `vdso.c` has nothing to map.

## `sources/bpf-next/arch/powerpc/kernel/vecemu.c`
- Purpose: software emulation for selected Altivec/VMX floating/vector instructions, especially Java-mode denormal traps.
- Important symbols/config: helpers implement reciprocal/log/exp/round/convert approximations and `emulate_altivec()` decodes opcode fields and mutates `current->thread.vr_state`. It calls FP-backed helpers from `vector.S` for `vaddfp`, `vsubfp`, `vmaddfp`, `vnmsubfp`, `vrefp`, and `vrsqrtefp`.
- Integration/risk/study notes: invoked from trap handling on Altivec assist exceptions. Numerical behavior is approximation-oriented, saturation updates `VSCR`, and decode support is deliberately partial.

## `sources/bpf-next/arch/powerpc/kernel/vector.S`
- Purpose: low-level VMX/VSX save/restore helpers, altivec unavailable recovery paths, and FP-based implementations of vector floating operations used by emulation.
- Important symbols/config: exports `load_vr_state`, `store_vr_state`, `load_up_altivec`, `save_altivec`, optional `load_up_vsx`, and arithmetic helpers like `vaddfp`, `vsubfp`, `vmaddfp`, `vnmsubfp`, `vrefp`, `vrsqrtefp`. It manipulates MSR bits, thread flags like `THREAD_LOAD_VEC`/`THREAD_USED_VR`, and PACA state.
- Integration/risk/study notes: integrates with exception paths (`traps.c`) and `vecemu.c`. Correctness depends on ABI-preserved registers and exact lazy-restore protocol; the internal `fpenable`/`fpdisable` helpers are not C-callable by design.

## `sources/bpf-next/arch/powerpc/kernel/vmlinux.lds.S`
- Purpose: top-level PowerPC kernel linker script controlling section order, fixup tables, RO/RW boundaries, embedded trampolines, init/discard layout, and exported linker symbols.
- Important symbols/config: places fixed-head vectors, main `.text`, `.tramp.ftrace.*`, feature-fixup sections, soft-mask/restart tables, optional `.opd`, relocations for relocatable kernels, init/end boundaries, and many architecture-specific fixup arrays. `STRICT_ALIGN_SIZE` and `__srwx_boundary` enforce section-protection transitions.
- Integration/risk/study notes: many files in this subset rely on exact linker symbols from here: ftrace trampolines, `__exittext_*`, fixup ranges for vDSO and CPU features, and crash/kexec properties. This is the primary binary-layout source for the PowerPC kernel image.

## `sources/bpf-next/arch/powerpc/kernel/watchdog.c`
- Purpose: PowerPC hard-lockup watchdog using per-CPU heartbeat timers plus a soft-NMI local detector and SMP cross-CPU detector.
- Important symbols/config: `soft_nmi_interrupt`, `watchdog_timer_fn`, `watchdog_hardlockup_start/stop/probe`, `watchdog_smp_panic`, and shared masks/timestamps like `wd_cpus_enabled`, `wd_smp_cpus_pending`, `wd_smp_cpus_stuck`. Timeouts are derived from `watchdog_thresh`, timebase frequency, and optional pseries percentage adjustment.
- Integration/risk/study notes: depends on hrtimers, NMI IPIs, PACA/irq tracing, `sys_info`, and console flush behavior for NMI printk. Main study point is the lockless-plus-locked pending-mask protocol that avoids false positives while allowing stuck CPUs to be reported or recovered.

## `sources/bpf-next/arch/powerpc/kexec/Makefile`
- Purpose: builds PowerPC kexec core, width-specific sources, crash dump, and kexec-file support while disabling some instrumentation.
- Important symbols/config: `obj-y += core.o core_$(BITS).o ranges.o`, optional `relocate_32.o`, `file_load*`, `vmcore_info.o`, and `crash.o`; disables GCOV/KCOV/UBSAN/KASAN for sensitive objects.
- Integration/risk/study notes: build selection shows split between generic machine_kexec logic and width-specific relocation code. Sanitizer suppression is important because this code runs in reboot/crash contexts.

## `sources/bpf-next/arch/powerpc/kexec/core.c`
- Purpose: common PowerPC kexec/crash-kernel control path, including crash shutdown, transition into new kernels, crashkernel reservation, and device-tree export of kexec metadata.
- Important symbols/config: `machine_kexec()` disables local ftrace around `ppc_md.machine_kexec`/`default_machine_kexec`, `arch_reserve_crashkernel()`, `kdump_cma_reserve()`, `overlaps_crashkernel()`, and late `kexec_setup()` populating `/chosen` properties such as `linux,kernel-end` and crashkernel base/size.
- Integration/risk/study notes: depends on memblock, OF tree mutation, firmware features, and global linker symbols like `_stext/_end`. Reservation logic is config- and platform-sensitive, especially non-static kernels and pseries/LPAR crash-base placement.

## `sources/bpf-next/arch/powerpc/kexec/core_32.c`
- Purpose: 32-bit default machine_kexec implementation that copies relocation code into the control page and jumps to it.
- Important symbols/config: `default_machine_kexec()` disables IRQs, masks interrupts, copies `relocate_new_kernel` into `image->control_code_page`, flushes icache, optionally runs it directly on some platforms, then calls the relocated function. `machine_kexec_prepare()` is a no-op.
- Integration/risk/study notes: tightly coupled to the relocation blob ABI (`relocate_new_kernel_size`, page list, start address) and platform exclusions like `CONFIG_PPC_85xx`/`CONFIG_44x`. Since this is post-no-return code, allocation and failure paths are intentionally absent.
