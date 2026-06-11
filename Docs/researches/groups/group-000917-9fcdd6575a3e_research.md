## `sources/bpf-next/arch/x86/include/asm/processor.h`
- Core x86 CPU/thread/TSS header. Defines `cpuinfo_topology`, `cpuinfo_x86`, `x86_hw_tss`, `thread_struct`, per-CPU TSS/IRQ stack state, boot CPU globals, CR3 helpers, prefetch helpers, stack-top macros, mitigation enums, and many early CPU init / context-switch declarations.
- Heavy integration hub for entry code, scheduler, MMU, FPU, paravirt, syscall entry, and mitigation code; configuration splits are extensive (`CONFIG_X86_32/64`, `CONFIG_PARAVIRT_XXL`, `CONFIG_CPU_SUP_AMD`, `CONFIG_X86_USER_SHADOW_STACK`). Risk/study points: layout-sensitive structs (`__randomize_layout`, packed TSS), ABI-like stack/TSS offsets used by assembly, and subtle semantics around `sp0`, `current_top_of_stack()`, I/O bitmap limits, and mitigation helpers such as `weak_wrmsr_fence()`.

## `sources/bpf-next/arch/x86/include/asm/prom.h`
- Small x86 OpenFirmware/device-tree bridge. Declares DT state like `of_ioapic`, `initial_dtb`, `add_dtb()`, `x86_of_pci_init()`, and `x86_flattree_get_config()`, with stubbed no-op fallbacks when `CONFIG_OF` is off.
- Depends on OF, PCI, IRQ, and setup headers; integration role is early boot DT ingestion and PCI/IOAPIC hookup. Main risk is config-dependent behavior: callers must tolerate hard no-ops and `of_ioapic` being a macro constant when OF support is disabled.

## `sources/bpf-next/arch/x86/include/asm/proto.h`
- Miscellaneous x86 entry/arch prototypes: syscall entry symbols, NX configuration, reboot-force flag, and `do_arch_prctl_64()`.
- Integration is primarily entry assembly/C linkage; many declarations are instruction boundary markers used elsewhere for stack-gap or syscall-gap checks. Risk: symbol presence is config-gated (`CONFIG_X86_64`, `CONFIG_X86_32`, `CONFIG_IA32_EMULATION`), with compat entry points becoming `NULL` macros when absent.

## `sources/bpf-next/arch/x86/include/asm/pti.h`
- Tiny Page Table Isolation interface. Declares `pti_init()`, `pti_check_boottime_disable()`, and `pti_finalize()` under `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`.
- Integration role is early boot / MMU mitigation orchestration. Risk is asymmetric stubbing: only `pti_check_boottime_disable()` gets a no-op fallback here, so users of the other symbols must already be behind matching config guards.

## `sources/bpf-next/arch/x86/include/asm/ptrace.h`
- Defines x86 `struct pt_regs` for 32-bit and 64-bit/FRED, plus helpers for mode detection, register access, syscall-gap detection, kernel-stack reads, and kernel argument extraction.
- Depends on segment constants, `asm/proto.h`, and paravirt state; used by ptrace, signal handling, tracing, exception entry, kprobes/ftrace. High-risk details: struct layout is entry-ABI-sensitive, FRED overlays (`fred_cs`, `fred_ss`) change semantics of CS/SS slots, and helpers like `regs_get_kernel_stack_nth()` rely on fault-safe reads.

## `sources/bpf-next/arch/x86/include/asm/purgatory.h`
- Minimal declaration wrapper for `purgatory()`, pulling in Linux purgatory support for kexec/kdump handoff code.
- Integration role is binary handoff code invoked outside normal kernel flow. Risk/study note: symbol is assembly- and boot-path-oriented, so call sites must respect purgatory’s special execution environment.

## `sources/bpf-next/arch/x86/include/asm/pvclock-abi.h`
- Hypervisor/guest ABI header for paravirtual clock structures `pvclock_vcpu_time_info` and `pvclock_wall_clock`, plus flag bits like `PVCLOCK_TSC_STABLE_BIT`.
- Explicitly ABI-frozen for Xen/KVM; all structs are packed and size-sensitive. Primary risk is any layout change breaking guest/hypervisor compatibility; study the versioning protocol comments because readers must do stable double-reads.

## `sources/bpf-next/arch/x86/include/asm/pvclock.h`
- Higher-level pvclock helpers: read/version helpers, delta scaling, wallclock conversion, watchdog touch, and CPU0 vsyscall-time mapping access.
- Depends on `pvclock-abi.h` and clocksource infrastructure; used by Xen/KVM timekeeping fast paths. Risk is concurrency/order correctness: `pvclock_read_begin()`/`pvclock_read_retry()` rely on `virt_rmb()`, and `pvclock_scale_delta()` uses arch-specific inline asm that is performance- and correctness-critical.

## `sources/bpf-next/arch/x86/include/asm/qrwlock.h`
- x86 qrwlock wrapper that simply selects generic queued rwlock types/implementation.
- Integration role is arch binding rather than custom logic. Study note: any x86-specific behavior lives in included generic code, so this file mainly establishes the include contract.

## `sources/bpf-next/arch/x86/include/asm/qspinlock.h`
- x86 queued spinlock frontend. Adds `_Q_PENDING_LOOPS`, defines `queued_fetch_set_pending_acquire()` via `GEN_BINARY_RMWcc`, and then includes the generic qspinlock implementation.
- Depends on jump labels, cpufeatures, paravirt, and `rmwcc.h`; integration is core locking. Risk is atomic instruction semantics and config interaction with paravirt; the pending-bit acquire path is a hot-path correctness/performance point.

## `sources/bpf-next/arch/x86/include/asm/qspinlock_paravirt.h`
- Paravirtual queued-spin unlock support. Declares slowpath unlock and provides an optimized 64-bit assembly thunk/body for `__pv_queued_spin_unlock`, with 32-bit falling back to a normal thunk declaration.
- Tight integration with IBT, thunk generation, and `.spinlock.text` placement. Risk: assembly/ABI coupling is high; comments document exact register contracts and generated C equivalent, which are essential study material.

## `sources/bpf-next/arch/x86/include/asm/realmode.h`
- Describes real-mode/trampoline metadata: `real_mode_header`, `trampoline_header`, trampoline blob pointers, setup globals, and allocation helpers like `real_mode_size_needed()`.
- Used by SMP bring-up, ACPI wake, reboot, SEV-ES wakeup, and early boot relocation. Risks are hard layout coupling to `realmode/rm/*.S`, config-sensitive field presence, and the physical/virtual translation assumptions in `set_real_mode_mem()`.

## `sources/bpf-next/arch/x86/include/asm/reboot.h`
- Defines x86 reboot/shutdown abstraction `machine_ops`, restart constants `MRR_BIOS`/`MRR_APM`, and crash/NMI shootdown interfaces.
- Integration spans generic reboot, real-mode reboot assembly, and crash paths. Risk: comments note exact dispatch matching with `reboot.S`; callback signatures and emergency/crash flows are sensitive to execution context.

## `sources/bpf-next/arch/x86/include/asm/reboot_fixups.h`
- Single-purpose declaration for `mach_reboot_fixups()`.
- Integration role is platform-specific reboot quirk adjustment. Study note: behavior is elsewhere; this header only exposes the hook point.

## `sources/bpf-next/arch/x86/include/asm/resctrl.h`
- x86 resource control/monitoring interface for Intel RDT/resctrl. Defines per-CPU `resctrl_pqr_state`, static keys, task/CPU closid+rmid setters, scheduler fast path `__resctrl_sched_in()`, and encode/decode helpers.
- Depends on jump labels, percpu, scheduler state, and MSR access; integration is scheduler hot path plus resctrl FS enablement. Risks: static-key gating must keep the hot path cheap, MSR writes always update both RMID and CLOSID, and callers must respect preemption-disabled requirements.

## `sources/bpf-next/arch/x86/include/asm/rmwcc.h`
- Macro toolkit for generating inline asm read-modify-write operations that return condition codes, e.g. `GEN_BINARY_RMWcc`.
- Used by bitops, spinlocks, and other atomic paths. Risk/study note: macro expansion and operand/clobber details are subtle; mistakes propagate widely because many arch atomics build on this abstraction.

## `sources/bpf-next/arch/x86/include/asm/rqspinlock.h`
- Paravirt-aware resilient queued/TAS spinlock glue. Declares `virt_spin_lock_key`, chooses `rqspinlock_t`, and provides `resilient_virt_spin_lock_enabled()` / `resilient_virt_spin_lock()`.
- Integration is optional spinlock virtualization path; generic implementation is included afterward. Risk is config layering: semantics differ depending on both `CONFIG_PARAVIRT` and `CONFIG_QUEUED_SPINLOCKS`.

## `sources/bpf-next/arch/x86/include/asm/runtime-const.h`
- Runtime text-constant infrastructure for patching pointer/immediate sites at init time. Provides assembler/C emitters, section naming conventions, and fixup helpers.
- Integration role is early text patching before RO text enforcement. Risks: forbidden in modules, relies on special sections and exact instruction encodings, and only supports init-time patching while text is writable and not yet executed.

## `sources/bpf-next/arch/x86/include/asm/seccomp.h`
- x86 seccomp arch-number mapping. Defines native/compat audit arch IDs, syscall-count constants, and a few syscall-number aliases such as `__NR_seccomp_sigreturn`.
- Integration is seccomp filter dispatch/caching across x86-64, ia32, and compat. Risk: x32 is explicitly treated as out-of-range for syscall-cache purposes, so filters must handle it in BPF rather than cached lookup assumptions.

## `sources/bpf-next/arch/x86/include/asm/sections.h`
- Declares key linker-section boundaries like `__relocate_kernel_*`, `__brk_*`, `__end_rodata_aligned`, `_brk_start/_brk_end`.
- Integration is early boot relocation, BRK allocator, and kernel memory layout logic. Risk is pure linker/assembly contract: symbol names and meanings are fixed outside this header.

## `sources/bpf-next/arch/x86/include/asm/segment.h`
- Central x86 segmentation/GDT/IDT constants and helpers. Defines GDT layouts for 32- vs 64-bit, selector values, CPUNODE encoding, early IDT handler sizing, and load/save helpers for segment registers.
- Deeply integrated with boot, entry, vdso, TLS, Xen PV, and exception handling. Risks: many constants are ABI/hardware-defined, `alternative_io()` changes cpunode read behavior (`lsl` vs `rdpid`), and segment-load helpers rely on exception-table fixups for fault tolerance.

## `sources/bpf-next/arch/x86/include/asm/serial.h`
- Default legacy UART definition header. Exposes `BASE_BAUD`, standard COM flag macros, and `SERIAL_PORT_DFNS` entries for ttyS0-ttyS3.
- Integration is static serial port enumeration for 8250-style drivers. Risk/study note: assumptions are intentionally legacy-specific, including 1.8432 MHz clocking and the COM4 flag quirk.

## `sources/bpf-next/arch/x86/include/asm/set_memory.h`
- Declares x86 page-attribute mutation APIs for cacheability, RW/X, presence, globality, and encryption state, plus deprecated `struct page` wrappers.
- Depends on page tables and generic set_memory interfaces; integration is executable permissions, direct-map changes, device mappings, and AMD memory encryption. Risks: header explicitly warns it does not coordinate aliases/callers or restore defaults on free; misuse can create coherence or aliasing bugs.

## `sources/bpf-next/arch/x86/include/asm/setup.h`
- Main early x86 setup header. Defines command-line size/constants, boot parameter sizing, KASLR helpers, BRK reservation/allocation, startup entry prototypes, and platform early-setup hooks.
- Integration spans decompressor/bootloader handoff, early exception setup, memory layout, and architecture startup. Risks: early-boot assumptions are strict, several helpers depend on `_SETUP` / assembler context, and `RESERVE_BRK` is a linker-section contract, not a normal allocator.

## `sources/bpf-next/arch/x86/include/asm/setup_arch.h`
- Placeholder architecture hook header; content is only a comment saying generic code takes no action.
- Integration role is compatibility with code expecting an arch setup hook include. Study note: absence of declarations is the point here.

## `sources/bpf-next/arch/x86/include/asm/setup_data.h`
- Defines additional setup-data payloads: `pci_setup_rom` and `efi_setup_data`.
- Integration is boot/kexec external ABI for passing ROM and EFI metadata. Risk is ABI stability: these structs sit on top of `struct setup_data` and contain flexible/raw-address fields.

## `sources/bpf-next/arch/x86/include/asm/sev-common.h`
- Shared AMD SEV/SNP GHCB protocol constants and packed structs used by both guest and hypervisor, including MSR request/response encodings, PSC descriptors, termination reasons, and `sev_config`.
- Strong ABI file for confidential-computing plumbing. Risks: bit encodings and packed layouts must match GHCB/SNP specs exactly; comments around PSC count vs stack usage are important operational constraints.

## `sources/bpf-next/arch/x86/include/asm/sev.h`
- Large AMD SEV/SEV-ES/SEV-SNP interface header. Defines emulation/result types, SNP guest message formats, secrets page, SVSM call structs, page-validation helpers, and many guest/host APIs with config-gated stubs.
- Depends on `sev-common.h`, `set_memory.h`, `svm.h`, instruction decoding, and CoCo support; integration spans #VC handling, GHCB protocol, encrypted/shared memory transitions, attestation, secure TSC, kexec, and host RMP operations. High-risk areas: hardware instruction wrappers (`pvalidate`, `rmpadjust`), packed firmware-defined layouts, extensive config fallback behavior, and many flows that mix encryption state, page tables, and hypervisor protocol.

## `sources/bpf-next/arch/x86/include/asm/sgx.h`
- Intel SGX architecture/software header. Defines CPUID constants, ENCLS leaf IDs, SGX architectural structs (`sgx_secs`, `sgx_tcs`, `sgx_secinfo`, `sgx_pcmd`, `sgx_sigstruct`), return codes, and a few Linux-facing helper declarations.
- Integration is enclave management and KVM virtualization support. Risks: most structs are hardware-defined, packed, alignment-sensitive, and partially reserved; comments explicitly separate architectural from software definitions, which is useful when studying what can vs cannot be changed.

## `sources/bpf-next/arch/x86/include/asm/shared/io.h`
- Boot/shared inline port-I/O primitives generated by `BUILDIO`, exposing `inb/inw/inl` and `outb/outw/outl`.
- Integration role is low-level port access in code that cannot use fuller kernel wrappers. Risk/study note: pure inline asm, no ordering or policy beyond the instruction itself.

## `sources/bpf-next/arch/x86/include/asm/shared/msr.h`
- Minimal shared MSR helpers for boot code: `struct msr`, `raw_rdmsr()`, and `raw_wrmsr()`.
- Purpose is explicit separation from full kernel `rdmsr()/wrmsr()` because trace/exception infrastructure is unavailable early. Risk is lack of fault handling; callers must know the MSR is safe.

## `sources/bpf-next/arch/x86/include/asm/shared/tdx.h`
- Shared Intel TDX ABI/constants for guest and host: TDCALL/TDVMCALL leaf IDs, TD attributes, metadata field IDs, register exposure masks, page-size enums, and `tdx_module_args`.
- Integration spans both kernel guest support and host module interactions. Risks: ABI/bitfield stability is critical, and `_tdx_hypercall()` / `hcall_func()` encode conventions that higher layers must honor exactly.

## `sources/bpf-next/arch/x86/include/asm/shmparam.h`
- Single constant header defining `SHMLBA` as `PAGE_SIZE`.
- Integration is SysV SHM attach alignment on x86. Study note: intentionally trivial, but user/kernel ABI visible.

## `sources/bpf-next/arch/x86/include/asm/shstk.h`
- x86 user shadow-stack interface. Defines `thread_shstk` and exposes allocation, signal-setup, push/pop, feature-reset, and `prctl` helpers under `CONFIG_X86_USER_SHADOW_STACK`, with stub fallbacks otherwise.
- Integration touches task lifecycle, signal delivery, and CET feature control. Risk is config-dependent API shape and error behavior (`-EINVAL`, `-ENOTSUPP`) that callers must handle.

## `sources/bpf-next/arch/x86/include/asm/sigcontext.h`
- Legacy wrapper that just includes `uapi/asm/sigcontext.h`.
- Integration role is compatibility for in-kernel includes. Study note: the real definitions live in UAPI, not here.

## `sources/bpf-next/arch/x86/include/asm/sigframe.h`
- Defines x86 signal frame layouts for ia32, x86-64, and x32 ABIs: `sigframe_ia32`, `rt_sigframe_ia32`, `rt_sigframe`, `ucontext_x32`, `rt_sigframe_x32`.
- Integration is signal delivery/return ABI. Risks: layout is user-visible and tightly tied to compat emulation and FP-state placement; comments explain intentional preserved padding/offsets for legacy apps.

## `sources/bpf-next/arch/x86/include/asm/sighandling.h`
- Signal-delivery helper declarations plus `FIX_EFLAGS` mask and `prevent_single_step_upon_eretu()`.
- Integration spans signal frame construction and FRED-specific single-step behavior on sigreturn. Risk: FRED `swevent` manipulation is subtle debugger-facing behavior; callers must invoke it before restoring original state.

## `sources/bpf-next/arch/x86/include/asm/signal.h`
- x86 signal-set and ABI flag header. Defines `_NSIG`, arch word sizing, `sigset_t`, private `SA_IA32_ABI`/`SA_X32_ABI`, and optimized 32-bit inline bitops for signal sets.
- Integration is low-level signal mask handling and signal-frame ABI tagging. Risk: 32-bit inline asm bitops bypass generic code and depend on exact word sizing; compat ABI flags are kernel-internal but frame-significant.

## `sources/bpf-next/arch/x86/include/asm/simd.h`
- Very small policy header: `may_use_simd()` just delegates to `irq_fpu_usable()`.
- Integration role is a safe/cheap gate for SIMD usage in kernel code. Study note: policy is intentionally narrow; actual FPU/SIMD state handling is elsewhere.

## `sources/bpf-next/arch/x86/include/asm/smap.h`
- SMAP/LASS access-control helpers. Defines assembler and C forms of `clac/stac`, LASS-specific variants, and `smap_save()/smap_restore()`.
- Integration is uaccess and low-half access control. Risks: comments distinguish SMAP vs LASS semantics; using the wrong helper can either over-permit or fail to permit the needed access pattern.

## `sources/bpf-next/arch/x86/include/asm/smp.h`
- Core SMP interface for x86. Declares per-CPU topology masks and CPU numbers, `smp_ops`, numerous bring-up/teardown/IPI functions, shared-cache mask helpers, and boot control constants.
- Integration spans scheduler IPIs, CPU hotplug, AP boot, NMI selftest, cache writeback broadcast, and paravirt. Risks: many operations are indirect through `smp_ops`, and behavior splits sharply between SMP and UP builds.

## `sources/bpf-next/arch/x86/include/asm/softirq_stack.h`
- Chooses x86-64-specific IRQ stack support or generic softirq stack support depending on config.
- Integration is stack management abstraction only. Study note: the interesting behavior is delegated entirely to included headers.

## `sources/bpf-next/arch/x86/include/asm/sparsemem.h`
- Defines x86 `SECTION_SIZE_BITS` and `MAX_PHYSMEM_BITS` for sparse memory, with distinctions for PAE and 5-level paging.
- Integration role is memory model sizing. Risk: `MAX_PHYSMEM_BITS` on 64-bit depends on runtime `pgtable_l5_enabled()`, so study both compile-time and runtime dimensions.

## `sources/bpf-next/arch/x86/include/asm/spec-ctrl.h`
- Speculation-control interface. Declares guest/host SPEC_CTRL switching, AMD LS_CFG support, TIF<->SPEC_CTRL conversion helpers, and direct bare-metal update helper `__update_spec_ctrl()`.
- Integration covers context switch, virtualization, SMT mitigations, and current-thread speculation flags. Risk: bit translations must stay aligned with `thread_info.h` constants and MSR definitions; misuse in noinstr or guest contexts would be hazardous.

## `sources/bpf-next/arch/x86/include/asm/special_insns.h`
- Consolidated low-level special-instruction wrappers: CR reads/writes, PKRU, `wbinvd/wbnoinvd`, cache flush ops, shadow-stack write, `serialize`, `movdir64b`, `enqcmds`, and `tile_release`.
- Integration spans MMU, cache/TLB management, protection keys, CET, DMA submission, and architecture feature usage. High risk: many helpers are raw hardware instructions with minimal safety net, several use `alternative()` patching, and comments document non-obvious ordering/privilege constraints.

## `sources/bpf-next/arch/x86/include/asm/spinlock.h`
- Top-level x86 spinlock include. Sets `SPIN_THRESHOLD`, then selects qspinlock and qrwlock implementations.
- Integration role is arch lock policy, not implementation detail. Study note: old ticket-lock comment remains as context, but actual code now routes through queued lock headers.

## `sources/bpf-next/arch/x86/include/asm/spinlock_types.h`
- Type-only header importing generic qspinlock/qrwlock types for x86.
- Integration is structural: code including x86 spinlock types gets generic definitions with x86 naming.

## `sources/bpf-next/arch/x86/include/asm/stackprotector.h`
- x86 stack-canary support. Declares per-CPU `__stack_chk_guard` and provides `boot_init_stack_canary()` / `cpu_init_stack_canary()`.
- Integration is early boot and idle-task initialization. Risk: comments matter here; `boot_init_stack_canary()` must run in non-returning / non-tail-call-optimized contexts or the freshly changed canary can be checked incorrectly.

## `sources/bpf-next/arch/x86/include/asm/stacktrace.h`
- Stack classification and walking support. Defines `stack_type`, `stack_info`, frame-pointer/stack-pointer helpers, `stack_frame` types, and declarations to identify task/entry/exception stacks.
- Integration is debugging, unwinding, NMI/exception diagnostics, and safe stack-bound checks. Risks: behavior varies with `CONFIG_FRAME_POINTER`, and helpers must understand multiple stack classes including CPU entry areas.

## `sources/bpf-next/arch/x86/include/asm/static_call.h`
- x86 static-call trampoline definition and early-update support. Emits special `.static_call.text` trampolines with recognizable signatures and provides `static_call_update_early()`.
- Integration is objtool/static-call patching and text rewriting. Risks: section placement, 8-byte trampoline format, and `__static_call_fixup()` expectations are all tightly coupled to tooling and early patching order.

## `sources/bpf-next/arch/x86/include/asm/string.h`
- Thin selector for `string_32.h` vs `string_64.h`, plus always-inline `rep movsb`/`rep stosb` helpers `__inline_memcpy()` and `__inline_memset()`.
- Integration is arch string primitive exposure. Risk: inline asm helpers provide raw semantics and may bypass richer fortify/instrumentation decisions in some call paths.

## `sources/bpf-next/arch/x86/include/asm/string_32.h`
- 32-bit arch string/memory declarations plus inline implementations for memcpy/memset variants and memset16/32.
- Integration is core libc-like primitives on i386 kernels. Risks: mixture of builtin redirections, fortify conditionals, and hand-written asm paths makes instrumentation and constant-size optimization behavior nontrivial.

## `sources/bpf-next/arch/x86/include/asm/string_64.h`
- 64-bit arch string/memory declarations with inline `memset16/32/64` and optional `memcpy_flushcache()`.
- Integration is core primitive selection for x86-64, with KMSAN and flushcache-specific branches. Risk: behavior changes under sanitizer configs, and `memcpy_flushcache()` uses non-temporal instructions for certain constant sizes.

## `sources/bpf-next/arch/x86/include/asm/suspend.h`
- Common suspend/hibernate include that selects 32-/64-bit saved-context definitions and exposes low-level restore symbols and `restore_image()`.
- Integration is hibernation/suspend assembly handoff. Risk: several symbols are `__visible` assembly interfaces, so naming/layout stability matters.

## `sources/bpf-next/arch/x86/include/asm/suspend_32.h`
- Defines 32-bit `saved_context` with control regs, MSRs, descriptor tables, task registers, and GS, plus restore code symbols.
- Integration is low-level suspend/hibernate state save/restore. Risks: packed layout and comment-driven assumptions about which segment registers are already in `pt_regs`.

## `sources/bpf-next/arch/x86/include/asm/suspend_64.h`
- Defines 64-bit `saved_context`, including full `pt_regs`, segment selectors, FS/GS bases, control regs, MSRs, descriptors, and EFER.
- Integration is ACPI wakeup and hibernation restore. Risks: packed layout is explicitly constrained to avoid unaligned members; comments say assembly and `cpu.c` save/restore code must be checked if it changes.

## `sources/bpf-next/arch/x86/include/asm/svm.h`
- Major AMD SVM/SEV virtualization ABI header. Defines VMCB intercept bits, control/save-area structs, GHCB/VMSA layouts, AVIC constants, SEV feature bits, and GHCB accessor generators.
- Integration spans KVM SVM, SEV-ES/SNP, Hyper-V enlightenments, and guest-host state exchange. High-risk file: nearly everything is hardware/firmware ABI, with many packed structs, fixed offsets, build-time size assertions, and generated accessors over GHCB validity bitmaps.

## `sources/bpf-next/arch/x86/include/asm/switch_to.h`
- Task-switch interface. Declares `__switch_to_asm()`, `__switch_to()`, fork return helpers, inactive/fork frame layouts, and small helpers for task-stack updates and kthread frame setup.
- Integration is scheduler core, fork/clone setup, and SYSENTER/Xen stack handling. Risk: `inactive_task_frame` order must match assembly exactly; `update_task_stack()` behavior differs for 32-bit, FRED, and Xen PV.

## `sources/bpf-next/arch/x86/include/asm/sync_bitops.h`
- Atomic, ordered bit operation helpers built on lock-prefixed instructions and `rmwcc.h`.
- Integration is generic synchronization/locking primitives. Risk: comments distinguish “atomic and ordered” from full barrier guarantees for some operations; callers must choose the right semantic level.

## `sources/bpf-next/arch/x86/include/asm/sync_core.h`
- Provides instruction-stream synchronization via `sync_core()`, `iret_to_self()`, and `sync_core_before_usermode()`.
- Integration is text patching and return-to-user correctness after code modification. Risk: semantics depend on PTI, `SERIALIZE` availability, and the fallback `iret` path, which intentionally trades performance for broad correctness.

## `sources/bpf-next/arch/x86/include/asm/syscall.h`
- x86 syscall register accessors and ABI mapping. Exposes syscall tables and dispatch prototypes, plus helpers for nr/error/return-value/argument get/set across x86-32, x86-64, and ia32 compat.
- Integration is tracing, seccomp, audit, ptrace, and syscall entry code. Risks: compat handling depends on `TS_COMPAT` and `TS_I386_REGS_POKED`; 64-bit and compat argument register orders differ materially.

## `sources/bpf-next/arch/x86/include/asm/syscall_wrapper.h`
- x86-specific `SYSCALL_DEFINE*` plumbing. Generates pt_regs-based stubs for native, ia32 compat, and x32 compat ABIs, handling register decoding, sign extension, and conditional syscall availability.
- Integration is syscall declaration codegen across the entire arch. Risk: macro complexity is high, ABI register mapping differs by personality, and symbol naming conventions are essential for `COND_SYSCALL()` and tooling.

## `sources/bpf-next/arch/x86/include/asm/syscalls.h`
- Very small arch syscall declaration header, currently only exposing `ksys_ioperm()`.
- Integration role is arch-specific syscall prototype collection. Study note: this subset is intentionally sparse.

## `sources/bpf-next/arch/x86/include/asm/tdx.h`
- Intel TDX guest/host kernel interface. Defines software error encodings, `ve_info`, guest initialization/VE helpers, KVM hypercall entry, and host-side SEAMCALL wrappers plus TD/VP state structures and page/key helpers.
- Depends on shared TDX ABI, page tables, MCE, and CPU metadata; integration spans TDX guest exception handling and host TD lifecycle. Risks: strong config bifurcation (`CONFIG_INTEL_TDX_GUEST/HOST`), retry logic around entropy errors, and KeyID/physical-address composition via `boot_cpu_data.x86_phys_bits`.

## `sources/bpf-next/arch/x86/include/asm/tdx_global_metadata.h`
- Auto-generated TDX system metadata structs describing module/system capabilities (`tdx_sys_info*` family).
- Integration is host TDX initialization/introspection. Risk: generated ABI-like layout should be treated as externally defined metadata schema, not hand-edited kernel structure design.

## `sources/bpf-next/arch/x86/include/asm/text-patching.h`
- x86 live text patching interface. Declares early/normal poke APIs, batched SMP patching hooks, instruction opcode constants, displacement generation helpers, and INT3 emulation helpers for patched control-flow instructions.
- Integration is jump labels, static calls, alternatives, ftrace-like patching, and kgdb. Risks: patching requires strict instruction-size/ordering rules, UP comments call out NMI/MCE hazards, and emulation helpers directly manipulate `pt_regs` stack/IP state.

## `sources/bpf-next/arch/x86/include/asm/thermal.h`
- Thermal vector hook header. Declares init/interrupt helpers when `CONFIG_X86_THERMAL_VECTOR` is enabled, else provides no-op stubs.
- Integration is CPU thermal interrupt support. Risk is mostly config awareness: not all symbols get fallback definitions (`x86_thermal_enabled()` / `intel_thermal_interrupt()` only exist in enabled builds here).

## `sources/bpf-next/arch/x86/include/asm/thread_info.h`
- Low-level per-thread state and TIF/status definitions. Defines `TOP_OF_KERNEL_STACK_PADDING`, `thread_info`, x86-specific TIF bits, context-switch work masks, stack-frame validation helper, and compat status flags like `TS_COMPAT`.
- Integration is entry/exit paths, scheduler, syscall ABI selection, speculation control, and ptrace. Risks: TIF numbering must stay aligned with assembly/users, stack-padding comments describe real entry corner cases, and `arch_within_stack_frames()` intentionally disables KMSAN checks due to raw stack walks.

## `sources/bpf-next/arch/x86/include/asm/time.h`
- Small x86 time-init declaration header exposing `hpet_time_init()`, `pit_timer_init()`, and `global_clock_event`.
- Integration is timer source initialization during boot. Study note: actual policy/selection lives elsewhere.

## `sources/bpf-next/arch/x86/include/asm/timer.h`
- Scheduler-clock and cycle-to-ns conversion declarations. Defines `native_sched_clock()`, paravirt sched clock override, and `struct cyc2ns_data`.
- Integration is timekeeping fast paths and CPU frequency recalibration. Risk: `cyc2ns_data` continuity comment matters; dynamic frequency changes depend on offset+multiplicative form, not a simple scale.

## `sources/bpf-next/arch/x86/include/asm/timex.h`
- Provides entropy/timing helper `random_get_entropy()` and defines `CLOCK_TICK_RATE`.
- Integration is random/timing code that prefers TSC when available. Risk: runtime and config both gate TSC use; fallback path is explicit.

## `sources/bpf-next/arch/x86/include/asm/tlb.h`
- x86 TLB helper frontend. Defines `tlb_flush()` for `mmu_gather`, raw `invlpg`, and INVLPGB/TLBSYNC wrappers plus convenience flush helpers for PCID/global cases.
- Integration is MM unmap batching and hardware TLB invalidation. Risks: INVLPGB support is config/feature-gated, address/flag encoding is low-level, and some helpers require non-migration/preemption guards for correctness.

## `sources/bpf-next/arch/x86/include/asm/tlbbatch.h`
- Defines `arch_tlbflush_unmap_batch`, carrying a CPU mask and `unmapped_pages` flag for deferred TLB flush batching.
- Integration is mm unmap batching and remote-flush aggregation. Study note: the data model is intentionally minimal; semantics come from `tlbflush.h` users.

## `sources/bpf-next/arch/x86/include/asm/tlbflush.h`
- Main x86 TLB management header. Defines CR4 shadow helpers, per-CPU `tlb_state`, lazy-TLB entry, flush APIs, global-ASID helpers for broadcast TLB flush, `flush_tlb_info`, mm TLB generation logic, batching hooks, PTE/PMD flush-necessity checks, and LAM-related state updates.
- Integration spans context switch, PCID/ASID management, INVPCID/INVLPGB usage, MMU notifier interaction, lazy kernel-thread switching, and page-table update correctness. High-risk study areas: `tlb_state` invariants around `loaded_mm`, generation tracking vs actual flushes, broadcast/global ASID transitions, and the nuanced `pte_flags_need_flush()` logic that decides whether permission changes require invalidation.
