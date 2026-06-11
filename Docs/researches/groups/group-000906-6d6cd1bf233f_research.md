## `sources/bpf-next/arch/x86/entry/entry_64.S`
- Purpose and key symbols: core 64-bit x86 entry/exit assembly for syscalls, exceptions, interrupts, context switch, fork return, NMI, and mitigation helpers; major entry points/macros are `entry_SYSCALL_64`, `__switch_to_asm`, `ret_from_fork_asm`, `idtentry*`, `paranoid_entry/paranoid_exit`, `error_entry/error_return`, `asm_exc_nmi`, `asm_load_gs_index`, and `clear_bhb_loop`.
- Dependencies, integration, risks, study notes: tightly coupled to `struct pt_regs`/TSS/per-CPU offsets, C handlers like `do_syscall_64`, `ret_from_fork`, `exc_nmi`, and generated IDT stubs from `<asm/idtentry.h>`; heavy `ALTERNATIVE` use for `XENPV`, `PTI`, `FRED`, `FSGSBASE`, `ESPFIX64`, `AMD_MEM_ENCRYPT`; correctness depends on exact stack layout, GS/CR3 ordering, unwind hints, and SYSRET-vs-IRET eligibility checks.

## `sources/bpf-next/arch/x86/entry/entry_64_compat.S`
- Purpose and key symbols: 64-bit-kernel compat entry assembly for 32-bit `SYSENTER`, 32-bit `SYSCALL`, and `int $0x80`; main paths are `entry_SYSENTER_compat`, `entry_SYSCALL_compat`, `sysret32_from_system_call`, and `int80_emulation`.
- Dependencies, integration, risks, study notes: feeds into `do_SYSENTER_32`, `do_fast_syscall_32`, and `do_int80_emulation`; coordinates with vDSO landing pads and uses mitigations (`IBRS`, branch-history clearing) before C entry; risks are register/flag fixups (`IF`, `NT`, `AC`, `TF`), delayed CR3 switch on return, and strict SYSRETL/SYSEXIT state validation.

## `sources/bpf-next/arch/x86/entry/entry_64_fred.S`
- Purpose and key symbols: raw FRED assembly entry/exit layer; `FRED_ENTER/FRED_EXIT` normalize a FRED stack frame into `pt_regs`, with `asm_fred_entrypoint_user`, `asm_fred_entrypoint_kernel`, and KVM helper `asm_fred_entry_from_kvm`.
- Dependencies, integration, risks, study notes: hands off to C dispatchers `fred_entry_from_user`, `fred_entry_from_kernel`, and `__fred_entry_from_kvm`; layout is constrained by FRED hardware (`4K` alignment, kernel slot at `+256`, `ERETU/ERETS` semantics); risk is that frame shape/alignment is architectural, so any mismatch breaks return or unwinding.

## `sources/bpf-next/arch/x86/entry/entry_fred.c`
- Purpose and key symbols: high-level FRED event dispatcher; decodes `regs->fred_ss.type/vector` and routes to syscall, software interrupt, external interrupt, NMI, and hardware exception handlers via `fred_other`, `fred_intx`, `fred_extint`, `fred_hwexc`, `fred_swexc`, `fred_entry_from_user`, and `fred_entry_from_kernel`.
- Dependencies, integration, risks, study notes: depends on generic trap/syscall handlers (`do_syscall_64`, `do_fast_syscall_32`, `exc_*`, `common_interrupt`) plus a mutable `sysvec_table` built by `fred_install_sysvec`/`fred_complete_exception_setup`; notable risks are bad-type handling path severity, need to sanitize vector indexes with `array_index_nospec`, and split user/kernel semantics for event types.

## `sources/bpf-next/arch/x86/entry/syscall_32.c`
- Purpose and key symbols: 32-bit syscall dispatch and ABI glue; generated declarations from `syscalls_32.h`, dispatcher `ia32_sys_call`, entry helpers `syscall_32_enter`, `do_syscall_32_irqs_on`, INT80 emulation (`do_int80_emulation`, FRED variant), and fast-path helpers `__do_fast_syscall_32`, `do_fast_syscall_32`, `do_SYSENTER_32`.
- Dependencies, integration, risks, study notes: integrates with entry assembly, ptrace/seccomp/syscall work (`syscall_enter_from_user_mode_work`, `syscall_exit_to_user_mode`), APIC validation for INT80, and vDSO landing-pad state; main risks are compat-mode register conventions (`orig_ax`, `bp`, landing pad IP), `EFAULT` path when fetching arg6 from user stack, and return-path gating for SYSRETL/SYSEXIT.

## `sources/bpf-next/arch/x86/entry/syscall_64.c`
- Purpose and key symbols: 64-bit and x32 syscall dispatch; generated declarations from `syscalls_64.h`/`syscalls_x32.h`, dispatchers `x64_sys_call` and `x32_sys_call`, per-ABI helpers `do_syscall_x64`/`do_syscall_x32`, and top-level `do_syscall_64`.
- Dependencies, integration, risks, study notes: called from `entry_SYSCALL_64` and FRED `EVENT_TYPE_OTHER`; integrates with generic syscall entry/exit work and uses `array_index_nospec` for dispatch hardening; key study point is SYSRET eligibility logic (`RCX/R11`, segments, canonical RIP, `RF/TF`), since it defines when assembly takes the fast exit.

## `sources/bpf-next/arch/x86/entry/syscalls/Makefile`
- Purpose and key symbols: build rules for generating syscall number headers and switch tables from `syscall_32.tbl` and `syscall_64.tbl`; central commands are `syshdr`, `systbl`, and `xen-hypercalls`.
- Dependencies, integration, risks, study notes: outputs generated ABI headers under `arch/.../include/generated/{asm,uapi}/asm`, feeding both kernel dispatch code and exported UAPI numbers; changing table contents or `abis/offset/prefix` arguments directly changes userspace ABI definitions and generated dispatch include files.

## `sources/bpf-next/arch/x86/entry/syscalls/syscall_32.tbl`
- Purpose and key symbols: authoritative 32-bit syscall-number table; each row encodes number, ABI (`i386`), public name, kernel entry point, optional compat entry, and optional `noreturn`.
- Dependencies, integration, risks, study notes: consumed by the generation scripts to build `unistd_32.h`, `syscalls_32.h`, and IA32-prefixed variants; ABI stability is the critical risk, and visible patterns include legacy holes, old 16-bit UID/GID forms, time32/time64 transitions, and explicit compat shims.

## `sources/bpf-next/arch/x86/entry/syscalls/syscall_64.tbl`
- Purpose and key symbols: authoritative 64-bit/x32 syscall-number table; rows distinguish `common`, `64`, and `x32` ABIs and point to native or compat entry symbols, with a reserved legacy x32 range `512-547`.
- Dependencies, integration, risks, study notes: drives generation of `unistd_64.h`, `unistd_x32.h`, `syscalls_64.h`, and `syscalls_x32.h`; study the ABI partitioning rules and comments around forbidden numbering ranges, because numbering here is the user-visible contract.

## `sources/bpf-next/arch/x86/entry/thunk.S`
- Purpose and key symbols: tiny thunk wrappers created by the `THUNK` macro for `preempt_schedule` and `preempt_schedule_notrace`, exported for external callers.
- Dependencies, integration, risks, study notes: depends on `calling.h` thunk machinery and lives in low-level entry code to preserve register allocation assumptions around inline asm; low complexity, but symbol/export names matter to callers and unwind/instrumentation expectations.

## `sources/bpf-next/arch/x86/entry/vdso/Makefile`
- Purpose and key symbols: top-level build wiring for x86 vDSO pieces; always builds kernel-side `vma.o` and `extable.o`, conditionally `vdso32-setup.o`, plus architecture-specific `vdso64/` and `vdso32/` subdirs.
- Dependencies, integration, risks, study notes: this is the directory-level composition point for user-mapped vDSO images and their kernel-side mapping logic; config gates (`CONFIG_X86_64`, `CONFIG_COMPAT_32`) decide which ABIs are produced.

## `sources/bpf-next/arch/x86/entry/vdso/common/note.S`
- Purpose and key symbols: emits ELF note sections for vDSO images using `ELFNOTE_START/END` and `BUILD_SALT`; the note carries `LINUX_VERSION_CODE`.
- Dependencies, integration, risks, study notes: included by ABI-specific `note.S` wrappers and linked into the PT_NOTE segment via linker scripts; simple but ABI-visible metadata, so format stability matters.

## `sources/bpf-next/arch/x86/entry/vdso/common/vclock_gettime.c`
- Purpose and key symbols: thin exported vDSO wrappers around generic `lib/vdso/gettimeofday.c`; defines `__vdso_gettimeofday`, `__vdso_time`, and architecture/ABI-dependent `__vdso_clock_gettime*`/`__vdso_clock_getres*` plus weak public aliases.
- Dependencies, integration, risks, study notes: behavior is mostly inherited from the included generic vDSO implementation; the visible x86-specific role is selecting 64-bit vs old-32-bit time structures, which is the main ABI risk.

## `sources/bpf-next/arch/x86/entry/vdso/common/vdso-layout.lds.S`
- Purpose and key symbols: shared linker script fragment for vDSO layout; defines VVAR/vclock symbol placement, ELF sections, PT_NOTE/PT_DYNAMIC/PT_GNU_* headers, and a single RX PT_LOAD image.
- Dependencies, integration, risks, study notes: included by ABI-specific `.lds.S` files and depends on `asm/vdso.h`, `asm/vdso/vsyscall.h`, and `vdso/datapage.h`; ordering is security- and ABI-relevant because user code sees section addresses, note layout, and VVAR-relative symbol positions.

## `sources/bpf-next/arch/x86/entry/vdso/common/vgetcpu.c`
- Purpose and key symbols: trivial vDSO `getcpu` implementation; `__vdso_getcpu` calls `vdso_read_cpunode` and returns `0`, with a weak alias `getcpu`.
- Dependencies, integration, risks, study notes: uses `vdso/processor.h` helpers and is shared by 32/64/x32 wrappers; low risk, mostly ABI/export surface.

## `sources/bpf-next/arch/x86/entry/vdso/extable.c`
- Purpose and key symbols: kernel-side vDSO exception fixup walker; `fixup_vdso_exception` searches the vDSO exception table for a faulting IP and rewrites registers to a fixup handler.
- Dependencies, integration, risks, study notes: relies on `current->mm->context.vdso_image`, relative exception-table entries, and trap metadata; explicitly refuses `#DB/#BP` fixups due to SGX ambiguity, which is an important semantic boundary.

## `sources/bpf-next/arch/x86/entry/vdso/extable.h`
- Purpose and key symbols: macro interface for emitting vDSO-specific exception-table entries; `_ASM_VDSO_EXTABLE_HANDLE`/`ASM_VDSO_EXTABLE_HANDLE` store offsets relative to `__ex_table`.
- Dependencies, integration, risks, study notes: consumed by vDSO assembly such as `vsgx.S`; unlike normal kernel extables, the offsets are relative to the whole table, so using ordinary extable macros here would be wrong.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32-setup.c`
- Purpose and key symbols: kernel-side policy/setup for 32-bit vDSO mapping; manages boot param `vdso32=`, optional `vdso=` alias on 32-bit kernels, global `vdso32_enabled`, and optional sysctl registration.
- Dependencies, integration, risks, study notes: feeds `vma.c`’s `load_vdso32()` path and exposes runtime control under `abi/vsyscall32` or `vm/vdso_enabled`; main risk is that this is policy-only, so callers must still handle disabled mappings.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/Makefile`
- Purpose and key symbols: build recipe for the 32-bit vDSO image `linux-gate.so.1`; object list includes note/time/getcpu/system-call/sigreturn pieces, with `-m32` and `BUILD_VDSO32` flags.
- Dependencies, integration, risks, study notes: includes the shared vDSO make fragment and, on x86_64, injects `fake_32bit_build.h` to emulate 32-bit kernel config; build-flag correctness is the main concern because ABI and structure sizes depend on it.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/fake_32bit_build.h`
- Purpose and key symbols: preprocessor shim that rewrites selected config macros so 32-bit vDSO code can be built while compiling inside a 64-bit kernel tree; defines `BUILD_VDSO32_64`.
- Dependencies, integration, risks, study notes: included only by the 32-bit vDSO build on x86_64; this is build-environment surgery, so hidden assumptions about config macros can easily leak into shared code.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/note.S`
- Purpose and key symbols: 32-bit vDSO note wrapper; it simply includes `common/note.S`.
- Dependencies, integration, risks, study notes: integration is entirely through the shared note implementation and the 32-bit linker script; negligible logic, but required for consistent PT_NOTE contents.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/sigreturn.S`
- Purpose and key symbols: 32-bit vDSO signal-return trampolines `__kernel_sigreturn` and `__kernel_rt_sigreturn`, with detailed DWARF CFI via `STARTPROC_SIGNAL_FRAME` and explicit landing-pad labels.
- Dependencies, integration, risks, study notes: uses `int $0x80` with syscall numbers from `asm/unistd_32.h`; comments document a current libgcc unwinder bug that forces byte-exact instruction sequences and a leading `nop`, making this file unusually fragile despite its small size.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/system_call.S`
- Purpose and key symbols: 32-bit vDSO fast syscall entry `__kernel_vsyscall`; selects `int $0x80`, `sysenter`, or `syscall` via `ALTERNATIVE`, preserves enough state for all return conventions, and exposes `int80_landing_pad`.
- Dependencies, integration, risks, study notes: tightly coupled to compat entry assembly and `do_fast_syscall_32` landing-pad expectations; comments show compatibility with historically broken Android Bionic inline sequences, so instruction ordering is ABI-significant.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/vclock_gettime.c`
- Purpose and key symbols: 32-bit wrapper that includes `common/vclock_gettime.c`.
- Dependencies, integration, risks, study notes: actual logic lives in the shared file; ABI behavior here is determined by `BUILD_VDSO32`/`BUILD_VDSO32_64` compile-time selection.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/vdso32.lds.S`
- Purpose and key symbols: 32-bit vDSO linker/version script; includes the shared layout, sets ELF entry to `__kernel_vsyscall`, and exports `__vdso_*` plus legacy `__kernel_*` syscall/sigreturn symbols under version nodes `LINUX_2.6` and `LINUX_2.5`.
- Dependencies, integration, risks, study notes: symbol-version choices define the userspace ABI surface for 32-bit libc and old binaries; changes here are externally visible even if code stays the same.

## `sources/bpf-next/arch/x86/entry/vdso/vdso32/vgetcpu.c`
- Purpose and key symbols: 32-bit wrapper that includes `common/vgetcpu.c`.
- Dependencies, integration, risks, study notes: the implementation is shared; this file exists to compile/export it in the 32-bit image.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/Makefile`
- Purpose and key symbols: build recipe for 64-bit and optional x32 vDSO images; object list includes note/time/getcpu/getrandom/ChaCha and optional SGX, with conversion rules from 64-bit `.o` to x32 ELF objects.
- Dependencies, integration, risks, study notes: depends on the shared vDSO make fragment and `objcopy -O elf32-x86-64` for x32; interesting study point is that x32 vDSO uses 64-bit code but x32 object format to reach 64-bit data.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/note.S`
- Purpose and key symbols: 64-bit vDSO note wrapper; includes `common/note.S`.
- Dependencies, integration, risks, study notes: simple inclusion point for shared note metadata.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vclock_gettime.c`
- Purpose and key symbols: 64-bit wrapper that includes `common/vclock_gettime.c`.
- Dependencies, integration, risks, study notes: exports the shared clock/time wrappers in the 64-bit image; ABI differences are selected by compile-time macros in the shared source.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vdso64.lds.S`
- Purpose and key symbols: 64-bit vDSO linker/version script; includes the shared layout and exports public `clock_gettime`, `gettimeofday`, `getcpu`, `time`, `clock_getres`, optional `__vdso_sgx_enter_enclave`, and `getrandom`.
- Dependencies, integration, risks, study notes: symbol exports define the primary x86_64 vDSO ABI; SGX export is conditional on `CONFIG_X86_SGX`, and local visibility hides everything else.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vdsox32.lds.S`
- Purpose and key symbols: x32 vDSO linker/version script; includes the shared layout and exports only `__vdso_*` symbols without legacy or public alias names.
- Dependencies, integration, risks, study notes: its smaller export set matches x32 ABI expectations; symbol-version stability matters because x32 has separate consumers from native x86_64.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vgetcpu.c`
- Purpose and key symbols: 64-bit wrapper that includes `common/vgetcpu.c`.
- Dependencies, integration, risks, study notes: shared implementation, 64-bit image integration only.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vgetrandom-chacha.S`
- Purpose and key symbols: stackless SSE2 ChaCha20 block generator `__arch_chacha20_blocks_nostack` for vDSO getrandom, using XMM registers and a fixed constant `"expand 32-byte k"`.
- Dependencies, integration, risks, study notes: called from generic `lib/vdso/getrandom.c` support; it avoids stack spills for secrecy/performance, updates the 64-bit counter in place, and explicitly zeroes sensitive vector registers before return, so register allocation and calling convention are the main study points.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vgetrandom.c`
- Purpose and key symbols: 64-bit vDSO `getrandom` wrapper; defines `__vdso_getrandom` and weak alias `getrandom`, delegating to the included generic `lib/vdso/getrandom.c`.
- Dependencies, integration, risks, study notes: depends on the generic library code plus the x86 ChaCha backend above; surface is tiny, but the function signature is ABI-visible and slightly nonstandard because of opaque state parameters.

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/vsgx.S`
- Purpose and key symbols: vDSO helper `__vdso_sgx_enter_enclave` for `EENTER`/`ERESUME`; validates `struct sgx_enclave_run`, issues `ENCLU`, records exit/exception state, and optionally calls a user-provided exit handler.
- Dependencies, integration, risks, study notes: uses the custom vDSO extable macro to turn enclave faults into structured exception returns; the code is ABI-critical because it hardcodes `sgx_enclave_run` offsets and user-callback stack alignment, and security-sensitive because it enters untrusted enclave/user handler transitions.

## `sources/bpf-next/arch/x86/entry/vdso/vma.c`
- Purpose and key symbols: kernel-side vDSO/VVAR mapping manager; key routines are `init_vdso_image`, `map_vdso`, `map_vdso_once`, `arch_setup_additional_pages`, `compat_arch_setup_additional_pages`, `fixup_vdso_exception`, and `arch_syscall_is_vdso_sigreturn`.
- Dependencies, integration, risks, study notes: integrates with MM special mappings, VVAR/vclock pages, ABI-specific `vdso*_image` objects, and ptrace/signal restart logic via sigreturn landing pads; risks are mapping-accounting correctness, remap IP fixups, and config-dependent image selection (`vdso64`, `vdso32`, `vdsox32`).

## `sources/bpf-next/arch/x86/entry/vsyscall/Makefile`
- Purpose and key symbols: build wiring for legacy 64-bit vsyscall support, producing `vsyscall_64.o` and `vsyscall_emu_64.o` when `CONFIG_X86_VSYSCALL_EMULATION` is enabled.
- Dependencies, integration, risks, study notes: gates all code for legacy fixed-address vsyscall emulation; config choice directly affects whether the compatibility path exists.

## `sources/bpf-next/arch/x86/entry/vsyscall/vsyscall_64.c`
- Purpose and key symbols: full legacy vsyscall emulation engine; manages modes `EMULATE/XONLY/NONE`, parses boot param `vsyscall=`, emulates `gettimeofday/time/getcpu` from fixed addresses, and exposes helpers for PF/GP handling plus pseudo-VMA accessors.
- Dependencies, integration, risks, study notes: integrates with page-fault/general-protection handlers, seccomp, signal delivery, fixmap page setup, and tracing; main risks are ABI compatibility vs security tradeoffs, special handling for `LASS`, and the fact that this emulates returns by manually advancing `RIP/RSP`.

## `sources/bpf-next/arch/x86/entry/vsyscall/vsyscall_emu_64.S`
- Purpose and key symbols: defines the actual 4KB `__vsyscall_page` object with three fixed-offset stubs for `gettimeofday`, `time`, and `getcpu`, each doing `mov $__NR_*, %rax; syscall; ret`.
- Dependencies, integration, risks, study notes: mapped by `map_vsyscall()` only in emulation mode and relied on by the C emulator’s address decoding (`1024`-byte spacing); layout is ABI, not just implementation detail.

## `sources/bpf-next/arch/x86/entry/vsyscall/vsyscall_trace.h`
- Purpose and key symbols: tracepoint definition for `emulate_vsyscall(nr)`.
- Dependencies, integration, risks, study notes: included by `vsyscall_64.c` with `CREATE_TRACE_POINTS`; simple instrumentation surface, but tracepoint naming is user-visible to tracing tools.

## `sources/bpf-next/arch/x86/events/Kconfig`
- Purpose and key symbols: Kconfig menu for x86 performance-monitoring features, including Intel uncore/RAPL/cstate and AMD power/uncore/BRS options.
- Dependencies, integration, risks, study notes: controls which perf PMU code and modules build under `arch/x86/events`; the main study value is dependency gating, especially `CONFIG_PERF_EVENTS_AMD_BRS` and `CONFIG_PERF_EVENTS_AMD_UNCORE`.

## `sources/bpf-next/arch/x86/events/Makefile`
- Purpose and key symbols: top-level object selection for x86 perf events; always builds `core.o/probe.o/utils.o`, conditionally adds `rapl.o`, `msr.o`, and vendor subdirs.
- Dependencies, integration, risks, study notes: integrates Kconfig choices into the final PMU object graph; vendor directories are split by CPU family support.

## `sources/bpf-next/arch/x86/events/amd/Makefile`
- Purpose and key symbols: AMD perf-event build composition; always includes `core.o` and `lbr.o` for AMD CPUs, optionally `brs.o`, `power.o`, `ibs.o`, `amd-uncore.o`, and `iommu.o`.
- Dependencies, integration, risks, study notes: maps AMD-specific Kconfig options to implementation files; useful for seeing which features are modularized separately versus folded into `core.o`.

## `sources/bpf-next/arch/x86/events/amd/brs.c`
- Purpose and key symbols: AMD Zen3 Branch Sampling (BRS) support; key pieces are feature detection `amd_brs_detect/init`, event validation `amd_brs_hw_config`, control paths `amd_brs_enable/disable`, sample extraction `amd_brs_drain`, context-switch poisoning, and low-power callback wiring.
- Dependencies, integration, risks, study notes: plugs into the generic x86 PMU via `x86_pmu.lbr_nr`, static calls, per-CPU `cpu_hw_events`, MSRs `MSR_AMD_DBG_EXTN_CFG` and `MSR_AMD_SAMP_BR_*`; important risks are weak period correlation, saturation semantics, lack of branch-type filtering, and contamination across tasks unless the buffer is poisoned.

## `sources/bpf-next/arch/x86/events/amd/core.c`
- Purpose and key symbols: main AMD PMU implementation for architectural counters, cache-event tables, event constraints, IRQ/NMI handling, perfmon v2 global control, NB sharing, LBR/BRS integration, sysfs attributes, and KVM virtualization toggles.
- Dependencies, integration, risks, study notes: depends on generic x86 perf infrastructure, APIC/NMI/MSR helpers, optional LBR/BRS backends, and topology/NB sharing across CPUs; study the constraint machinery (`pair_constraint`, NB owners), perfmon-v2 split (`PerfCntrGlobal*` MSRs), and overflow-window logic, since most AMD-specific scheduling/PMI behavior is encoded here.
