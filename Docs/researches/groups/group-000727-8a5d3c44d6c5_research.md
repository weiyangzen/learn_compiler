## `sources/bpf-next/arch/arm64/include/asm/atomic_lse.h`
Purpose: arm64 LSE-backed inline atomic primitives for `atomic_t`, `atomic64_t`, `cmpxchg`, and `cmpxchg128`. Key symbols: `ATOMIC_OP*`, `ATOMIC64_*`, `__CMPXCHG_CASE`, `__CMPXCHG128`, `__lse_atomic64_dec_if_positive`; all emit LSE instructions via `__LSE_PREAMBLE`. Depends on arch atomics/types and LSE feature plumbing; integrates as the fast-path implementation behind generic atomic APIs. Risks/study: memory-order variants are encoded in instruction suffixes/clobbers, so correctness is very suffix-sensitive; the 32-bit `__lse_atomic_sub_return##name()` macro calls unsuffixed `__lse_atomic_fetch_sub()`, which is visibly inconsistent with the other variants and worth checking closely.

## `sources/bpf-next/arch/arm64/include/asm/barrier.h`
Purpose: arch memory-barrier, event, speculation-control, and acquire/release load-store definitions. Key symbols: `sev/wfe/wfi`, `isb/dmb/dsb`, `spec_bar()`, `pmr_sync()`, `array_index_mask_nospec()`, `arch_counter_enforce_ordering()`, `__smp_store_release`, `__smp_load_acquire`, `smp_cond_load_*`. Depends on KASAN checks and alternative patching macros; integrates everywhere low-level ordering or speculation mitigation is needed. Risks/study: many paths are CPU-capability patched at runtime, and the typed acquire/release macros only handle 1/2/4/8-byte atomics.

## `sources/bpf-next/arch/arm64/include/asm/bitops.h`
Purpose: arm64 bitops wrapper that mostly delegates to asm-generic implementations. Key symbols: include gate `_LINUX_BITOPS_H`, imported builtin `ffs/fls/hweight`, atomic/lock/non-atomic/le helpers. Depends almost entirely on generic bitops headers; integration role is to select the arm64 bitops surface without custom logic. Risks/study: little arm64-specific behavior here, so relevant study is in the generic headers it pulls in.

## `sources/bpf-next/arch/arm64/include/asm/bitrev.h`
Purpose: bit-reversal helpers using the AArch64 `rbit` instruction. Key symbols: `__arch_bitrev32`, plus 16/8-bit wrappers derived from the 32-bit form. Depends only on integer types and inline asm; integrates into generic bit-reversal helpers as the arch-optimized implementation. Risks/study: 16/8-bit helpers rely on widening then shifting, so end result is correct only because `rbit` acts on the widened value first.

## `sources/bpf-next/arch/arm64/include/asm/boot.h`
Purpose: boot protocol alignment/size constants for DTB and kernel image placement. Key symbols: `MIN_FDT_ALIGN`, `MAX_FDT_SIZE`, `MIN_KIMG_ALIGN`. Depends on `linux/sizes.h`; integrates with boot loaders, EFI stub logic, and fixmap FDT mapping. Risks/study: these constants are protocol constraints, so consumers must not silently diverge.

## `sources/bpf-next/arch/arm64/include/asm/brk-imm.h`
Purpose: central registry of `BRK #imm16` values used by probes, kgdb, BUG/WARN, KASAN, UBSAN, and CFI traps. Key symbols: `KPROBES_BRK_IMM`, `BUG_BRK_IMM`, `KASAN_BRK_IMM`, `UBSAN_BRK_IMM`, `CFI_BRK_IMM_*`. Depends on `GENMASK`; integrates with exception decoding and trap generation. Risks/study: these imm ranges are ABI-like within the kernel trap ecosystem, so collisions matter.

## `sources/bpf-next/arch/arm64/include/asm/bug.h`
Purpose: arch `BUG()`/`WARN()` wiring through arm64 trap encoding. Key symbols: `__BUG_FLAGS`, `BUG()`, `__WARN_FLAGS`, `HAVE_ARCH_BUG`. Depends on `asm/asm-bug.h` for actual emitted sequence; integrates with generic bug handling. Risks/study: behavior is mostly defined by `ASM_BUG_FLAGS`, so this file is a thin but important arch binding.

## `sources/bpf-next/arch/arm64/include/asm/cache.h`
Purpose: cache geometry/alignment definitions and helpers for cache-type-derived behavior. Key symbols: `L1_CACHE_SHIFT/BYTES`, `ARCH_DMA_MINALIGN`, `arch_slab_minalign()`, `icache_is_aliasing()`, `cache_line_size_of_cpu()`, `arch_compact_of_hwid()`, `read_cpuid_effective_cachetype()`. Depends on CPUID/sysreg helpers, KASAN/MTE config, and cache flag state like `__icache_flags`; integrates with slab, DMA, and cache maintenance code. Risks/study: effective `CTR_EL0.IDC` is synthesized from `CLIDR_EL1`, so callers should prefer the helper over raw register reads.

## `sources/bpf-next/arch/arm64/include/asm/cacheflush.h`
Purpose: declarations and light wrappers for arm64 I/D-cache maintenance APIs. Key symbols: `caches_clean_inval_pou`, `dcache_*`, `flush_icache_range()`, `flush_dcache_folio()`, `icache_inval_all_pou()`. Depends on arch cache.S implementations, KGDB state, CPU capability patching, and SMP IPI helpers; integrates with text patching, pagecache/user mapping coherency, and EFI capsule flushing. Risks/study: `flush_icache_range()` intentionally special-cases KGDB to avoid deadlock, so debugger paths differ from normal SMP behavior.

## `sources/bpf-next/arch/arm64/include/asm/cfi.h`
Purpose: arm64-specific CFI hook surface for BPF call annotations. Key symbols: `__bpfcall` defined empty. Depends on consumers expecting the macro to exist; integration role is compatibility rather than logic. Risks/study: this file currently carries no enforcement by itself.

## `sources/bpf-next/arch/arm64/include/asm/checksum.h`
Purpose: arch checksum helpers for IPv4/IPv6 networking. Key symbols: `csum_ipv6_magic()` declaration, `csum_fold()`, `ip_fast_csum()`, `do_csum()`. Depends on network types and generic checksum fallbacks; integrates into IP stack fast paths. Risks/study: `ip_fast_csum()` assumes aligned access patterns and uses `__uint128_t` folding tricks, so portability is intentionally narrow.

## `sources/bpf-next/arch/arm64/include/asm/clocksource.h`
Purpose: arm64 clocksource wrapper. Key symbols: sole include of `asm/vdso/clocksource.h`. Depends on VDSO clocksource definitions; integrates by re-exporting the arch clocksource API. Risks/study: no local behavior here.

## `sources/bpf-next/arch/arm64/include/asm/cmpxchg.h`
Purpose: exchange/compare-exchange/wait primitives with LL/SC and LSE dual-path generation. Key symbols: `__XCHG_CASE`, `__CMPXCHG_CASE`, `arch_xchg*`, `arch_cmpxchg*`, `arch_cmpxchg128*`, `__cmpwait_relaxed`. Depends on `asm/lse.h`, barrier macros, and alternative patching via `ARM64_LSE_ATOMIC_INSN`; integrates as the core backend for generic atomic exchange APIs. Risks/study: memory ordering differs between LL/SC and LSE paths and is encoded by macro parameters; `__cmpwait` relies on `sevl/wfe/ldxr` loops, so wakeup/progress behavior is subtle.

## `sources/bpf-next/arch/arm64/include/asm/compat.h`
Purpose: 32-bit compat ABI types, structs, and task-state helpers on arm64. Key symbols: `compat_stat`, `compat_statfs`, `COMPAT_UTS_MACHINE`, `is_compat_task()`, `compat_arm_syscall()`. Depends on `CONFIG_COMPAT`, thread flags, and generic compat definitions; integrates with syscall dispatch, signal stacks, and compat ELF/stat handling. Risks/study: structure layout is endian-sensitive and ABI-frozen.

## `sources/bpf-next/arch/arm64/include/asm/compiler.h`
Purpose: compiler/inline-asm helpers for pointer-auth stripping and asm arch preamble injection. Key symbols: `ARM64_ASM_PREAMBLE`, `xpaclri()`, `ptrauth_strip_kernel_insn_pac()`, `ptrauth_strip_user_insn_pac()`, override of `__builtin_return_address`. Depends on pointer-auth config flags; integrates with stack unwinding and return-address inspection. Risks/study: overriding `__builtin_return_address` is invasive and only safe because the PAC stripping policy is explicit here.

## `sources/bpf-next/arch/arm64/include/asm/cpu.h`
Purpose: per-CPU architectural ID register snapshot structures and feature-init declarations. Key symbols: `struct cpuinfo_32bit`, `struct cpuinfo_arm64`, `DECLARE_PER_CPU(cpu_data)`, `cpuinfo_store_*`, `init_cpu_features()`, `update_cpu_features()`. Depends on sysreg collection code elsewhere; integrates with sysfs exposure and feature sanitization. Risks/study: the layout mirrors a large swath of ID registers, so additions track architecture evolution.

## `sources/bpf-next/arch/arm64/include/asm/cpu_ops.h`
Purpose: abstract CPU bring-up/hotplug backend interface. Key symbols: `struct cpu_operations` with `cpu_init/prepare/boot/postboot` and hotplug callbacks, plus `init_cpu_ops()` and `get_cpu_ops()`. Depends on DT/ACPI enable-method selection elsewhere; integrates as the platform hook layer for secondary CPU lifecycle. Risks/study: hotplug semantics differ by backend, so each callback’s failure contract matters.

## `sources/bpf-next/arch/arm64/include/asm/cpucaps.h`
Purpose: compile-time filter for whether a CPU capability can ever exist in this build. Key symbols: `cpucap_is_possible()` switching on `ARM64_*` caps and `CONFIG_*` options. Depends on `cpucap-defs.h` and config symbols; integrates as a fast guard before runtime capability checks. Risks/study: callers must pass a compile-time constant, enforced by `compiletime_assert`.

## `sources/bpf-next/arch/arm64/include/asm/cpufeature.h`
Purpose: main arm64 CPU feature framework: register field metadata, capability descriptors, sanitized register access, overrides, and many inline feature queries. Key symbols: `arm64_ftr_bits`, `arm64_ftr_reg`, `arm64_cpu_capabilities`, capability scope/type flags, `cpus_have_cap()`, `cpus_have_final_*()`, `read_sanitised_ftr_reg()`, many `system_supports_*()` helpers. Depends on alternatives, CPUID/sysreg definitions, cpucap plumbing, and late/boot capability finalization; integrates with almost every subsystem that gates behavior on architectural features or errata. Risks/study: calling `cpus_have_final_*()` before finalization BUGs by design, and the scope/conflict model is central to understanding heterogeneous CPU safety.

## `sources/bpf-next/arch/arm64/include/asm/cpuidle.h`
Purpose: cpuidle IRQ-context save/restore helpers, especially for pseudo-NMI systems using priority masking. Key symbols: `struct arm_cpuidle_irq_context`, `arm_cpuidle_save_irq_context`, `arm_cpuidle_restore_irq_context`. Depends on `CONFIG_ARM64_PSEUDO_NMI`, GIC PMR accessors, and `system_uses_irq_prio_masking()`; integrates around idle-state entry/exit. Risks/study: on non-pseudo-NMI builds the helpers collapse to no-ops, so callers must not assume saved state is populated.

## `sources/bpf-next/arch/arm64/include/asm/cputype.h`
Purpose: CPU identification constants and helpers for MIDR/MPIDR decoding and model matching. Key symbols: MPIDR affinity macros, MIDR field extractors, large implementor/part-number tables, `midr_range`, `MIDR_RANGE`, `midr_is_cpu_model_range()`, `read_cpuid_*`. Depends on sysreg access and architecture register formats; integrates with errata matching, feature quirks, and topology/cache identity logic. Risks/study: this is effectively an arm64 CPU model database, so new cores extend it frequently.

## `sources/bpf-next/arch/arm64/include/asm/crash_reserve.h`
Purpose: crashkernel reservation constraints for arm64. Key symbols: `CRASH_ALIGN`, `CRASH_ADDR_LOW_MAX`, `CRASH_ADDR_HIGH_MAX`. Depends on physical-address globals/macros from elsewhere; integrates with kdump memory reservation. Risks/study: `SZ_2M` alignment matches boot protocol expectations.

## `sources/bpf-next/arch/arm64/include/asm/current.h`
Purpose: obtain `current` from `sp_el0`. Key symbols: `get_current()`, macro `current`. Depends on the arm64 convention that `sp_el0` holds the current task pointer in kernel context; integrates everywhere `current` is used. Risks/study: the helper intentionally uses raw `mrs` rather than `read_sysreg()` so the compiler can cache the value.

## `sources/bpf-next/arch/arm64/include/asm/daifflags.h`
Purpose: full exception-mask save/restore/inherit helpers spanning DAIF and optional GIC PMR priority masking. Key symbols: `local_daif_mask/save/restore/inherit`, `DAIF_*` masks. Depends on tracing hooks, cpufeature queries, GIC PMR accessors, and `pt_regs`; integrates with interrupt/exception entry-exit code. Risks/study: restore logic has separate paths for “IRQs disabled but async errors allowed”, which is easy to misuse if callers assume DAIF alone represents state.

## `sources/bpf-next/arch/arm64/include/asm/dcc.h`
Purpose: low-level Debug Communications Channel access helpers. Key symbols: `__dcc_getstatus()`, `__dcc_getchar()`, `__dcc_putchar()`. Depends on debug sysregs and `isb()` ordering; integrates with early/debugger serial-like channels. Risks/study: the explicit ISBs are there to block speculative reordering around DCC accesses.

## `sources/bpf-next/arch/arm64/include/asm/debug-monitors.h`
Purpose: arch debug monitor definitions for breakpoints, single-step, BRK encodings, and user/kernel stepping control. Key symbols: `DBG_ESR_EVT_*`, `BREAK_INSTR_SIZE`, `BRK64_OPCODE_*`, stepping APIs like `kernel_enable_single_step()` and `try_handle_aarch32_break()`. Depends on BRK immediate assignments, ESR decoding, instruction-size constants, and ptrace/task types; integrates with kgdb, kprobes/uprobes, hw breakpoints, and ptrace stepping. Risks/study: AArch64 and compat AArch32 trap encodings coexist here.

## `sources/bpf-next/arch/arm64/include/asm/device.h`
Purpose: placeholder per-device arch-data structs. Key symbols: empty `struct dev_archdata` and `struct pdev_archdata`. Depends on generic device model hooks; integrates by satisfying type requirements without arm64-specific payload. Risks/study: intentionally empty.

## `sources/bpf-next/arch/arm64/include/asm/dmi.h`
Purpose: arm64 DMI memory mapping/allocation helpers. Key symbols: `dmi_early_remap/unmap`, `dmi_remap/unmap`, `dmi_alloc`. Depends on `ioremap_cache`, `iounmap`, and `kzalloc`; integrates with firmware table parsing where UEFI does not pre-map SMBIOS. Risks/study: mappings are cacheable by design per UEFI expectations noted in the comment.

## `sources/bpf-next/arch/arm64/include/asm/efi.h`
Purpose: arm64 EFI runtime/calling conventions, mappings, and stub-side placement rules. Key symbols: `efi_init()`, `arch_efi_call_virt`, runtime stack tracking via `efi_rt_stack_top`, `efi_get_max_initrd_addr()`, `efi_get_kimg_min_align()`, `efi_set_pgd()`, `efi_virtmap_load/unload()`. Depends on MMU, TLB, FPSIMD/NEON, cpufeatures, and boot alignment rules; integrates with EFI stub and runtime services execution. Risks/study: KASLR-disabled alignment handling is subtle, and EFI IRQ flag save/restore intentionally ignores Linux PMR-based masking.

## `sources/bpf-next/arch/arm64/include/asm/el2_setup.h`
Purpose: assembly macros to initialize/finalize EL2 state for kernel/KVM environments. Key symbols: `init_el2_hcr`, `init_el2_state`, `finalise_el2_state`, plus many sub-macros for timers, debug, GICv3/v5, FGT/FGT2, SVE/SME/GCS/MPAM setup. Depends on many sysreg encodings, feature fields, and whether code is NVHE or not; integrates into early EL2 bring-up. Risks/study: this is heavily feature-probed and full of architectural corner cases like VHE-only detection, trap disablement, and override-aware finalization.

## `sources/bpf-next/arch/arm64/include/asm/elf.h`
Purpose: arm64 ELF relocation constants, ELF personality/platform definitions, AUXV additions, and compat ELF hooks. Key symbols: `R_AARCH64_*`, `ELF_PLATFORM`, `ELF_ET_DYN_BASE`, `ARCH_DLINFO`, compat ELF settings, `arch_parse_elf_property()` parsing BTI GNU property. Depends on hwcap/cpufeature state and user/ptrace types; integrates with exec, core dumps, loader behavior, and BTI enablement. Risks/study: BTI handling is intentionally property-gated and only applied if the system supports BTI.

## `sources/bpf-next/arch/arm64/include/asm/entry-common.h`
Purpose: arm64 entry/exit helpers shared by exception paths. Key symbols: `ARCH_EXIT_TO_USER_MODE_WORK`, `arch_exit_to_user_mode_work()`, `arch_irqentry_exit_need_resched()`. Depends on MTE/FPSIMD thread flags, signal delivery, and system capability finalization; integrates with common kernel entry code. Risks/study: IRQ-exit rescheduling is blocked both for NMI-like paths and before cpufeature enablement finalizes.

## `sources/bpf-next/arch/arm64/include/asm/esr.h`
Purpose: exhaustive ESR/ISS/ISS2 definitions and helper predicates for arm64 exceptions. Key symbols: `ESR_ELx_EC_*`, fault status code macros, system-instruction decoding helpers, `esr_is_data_abort()`, `esr_is_cfi_brk()`, `esr_fsc_is_*()`. Depends on memory/sysreg/type macros and BRK immediate encodings; integrates with exception handlers, emulation, diagnostics, and sanitizers. Risks/study: this file is the decoder map for exception handling, and many helpers rely on exact bitfield interpretation.

## `sources/bpf-next/arch/arm64/include/asm/exception.h`
Purpose: top-level exception handler declarations and small helpers. Key symbols: `disr_to_esr()`, EL1/EL0 sync/irq/fiq/error handler prototypes, `do_*` exception routines, `panic_bad_stack()`. Depends on `esr.h`, `ptrace.h`, and interrupt annotations; integrates as the C-visible exception dispatch surface. Risks/study: `disr_to_esr()` shows how asynchronous error reporting is normalized into ESR-like form.

## `sources/bpf-next/arch/arm64/include/asm/exec.h`
Purpose: exec-time stack alignment hook declaration. Key symbols: `arch_align_stack()`. Depends on scheduler/task code elsewhere; integrates during exec/ELF setup. Risks/study: no local logic.

## `sources/bpf-next/arch/arm64/include/asm/extable.h`
Purpose: arm64 exception-table entry format and fixup hooks. Key symbols: `struct exception_table_entry` with relative offsets plus `type/data`, `ARCH_HAS_RELATIVE_EXTABLE`, `swap_ex_entry_fixup`, `fixup_exception()`, optional `ex_handler_bpf()`. Depends on `pt_regs` and BPF JIT config; integrates with fault-tolerant uaccess and BPF exception recovery. Risks/study: arm64 extables carry extra `type/data`, not just insn/fixup pairs.

## `sources/bpf-next/arch/arm64/include/asm/fixmap.h`
Purpose: compile-time fixed virtual-address slots, including permanent and early boot mappings. Key symbols: `enum fixed_addresses`, FDT window sizing via `MAX_FDT_SIZE`, `FIX_TEXT_POKE0`, `FIX_VNCR`, GHES slots, trampolines, boot-time map slots, `__set_fixmap()`. Depends on page-table constants, boot alignment, ACPI/KVM configs, and generic fixmap code; integrates with early boot mapping, text patching, and special per-CPU/per-feature windows. Risks/study: slot order defines virtual layout, so enum changes are ABI-like for early boot code.

## `sources/bpf-next/arch/arm64/include/asm/fpsimd.h`
Purpose: main arm64 FPSIMD/SVE/SME state management API and vector-length metadata. Key symbols: `cpu_fp_state`, `fpsimd_*`, `sve_*`, `sme_*`, `vl_info`, `cpacr_save_enable_kernel_sve/sme`, size calculators like `sve_state_size()` and `sme_state_size()`. Depends on ptrace/signal context formats, sysregs, per-CPU state, and CPU capability enable hooks; integrates with context switch, signal ABI, EFI runtime calls, and userspace VL control. Risks/study: behavior is highly config- and feature-dependent, especially around SVE/SME coexistence and effective state synchronization.

## `sources/bpf-next/arch/arm64/include/asm/fpsimdmacros.h`
Purpose: assembly macros for saving/restoring FPSIMD, SVE, and SME register state, including instruction encodings for old assemblers. Key symbols: `fpsimd_save/restore`, `_sve_*` and `_sme_*` encoding macros, `sve_load_vq`, `sme_load_vq`, `sve_save/load`, `sme_save_za/load_za`. Depends on assembler support helpers and sysreg conventions; integrates into low-level context-switch and exception assembly. Risks/study: this file hardcodes register-save layouts and fallback encodings, so it is central to ABI correctness for vector state.

## `sources/bpf-next/arch/arm64/include/asm/fpu.h`
Purpose: simple kernel-FPU wrapper layered on kernel NEON support. Key symbols: `kernel_fpu_available()`, `kernel_fpu_begin()`, `kernel_fpu_end()`. Depends on `cpu_has_neon()`, preemption state, and `kernel_neon_begin/end`; integrates with kernel code temporarily borrowing FP/NEON state. Risks/study: only safe in task context and explicitly BUGs otherwise.

## `sources/bpf-next/arch/arm64/include/asm/ftrace.h`
Purpose: arm64 ftrace ABI, instruction sizing, optional argument-register capture, and function-graph hooks. Key symbols: `MCOUNT_INSN_SIZE`, `__arch_ftrace_regs`, `ftrace_regs_get_*`, `ftrace_partial_regs()`, `ARCH_TRACE_IGNORE_COMPAT_SYSCALLS`, `arch_syscall_match_sym_name()`. Depends on instruction definitions, compat detection, and dynamic ftrace configs; integrates with tracing trampolines and syscall tracing. Risks/study: compat syscalls are intentionally ignored on arm64 due to table mismatches.

## `sources/bpf-next/arch/arm64/include/asm/futex.h`
Purpose: futex atomic operations on user memory using LL/SC or LSUI when available. Key symbols: `__llsc_futex_atomic_*`, `__lsui_futex_atomic_*`, `__lsui_cmpxchg32/64`, `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`. Depends on uaccess enabling/masking, LSUI feature plumbing, extable uaccess fixups, and futex op definitions; integrates with futex syscall internals. Risks/study: retry/error behavior is subtle (`-EAGAIN` used for contention/limit paths), and LSUI 32-bit cmpxchg emulates through a containing 64-bit CAS with alignment assumptions.

## `sources/bpf-next/arch/arm64/include/asm/gcs.h`
Purpose: arm64 Guarded Control Stack helpers for kernel/user operations. Key symbols: `gcsb_dsync()`, `gcsstr()`, `gcsss1/gcsss2`, `task_gcs_el0_enabled()`, `gcs_set_el0_mode()`, `push_user_gcs()`, `pop_user_gcs()`. Depends on `CONFIG_ARM64_GCS`, uaccess helpers, task thread fields, and dedicated sysregs; integrates with task setup, signal/clone paths, and shadow-stack user-mode management. Risks/study: comments explicitly note that software `get/pop_user_gcs()` does not enforce the same page-permission checks hardware consumption would.

## `sources/bpf-next/arch/arm64/include/asm/gpr-num.h`
Purpose: map register names to numbers for assembler and inline-asm consumers. Key symbols: `.L__gpr_num_xN/.wN` symbols or `__DEFINE_ASM_GPR_NUMS` string macro. Depends only on assembler preprocessing context; integrates where code generation wants register-number constants. Risks/study: utility header, but it avoids duplicating register-number tables.

## `sources/bpf-next/arch/arm64/include/asm/hardirq.h`
Purpose: hardirq/NMI arch helpers, including EL2-specific nested-NMI context tracking. Key symbols: `struct nmi_ctx`, per-CPU `nmi_contexts`, `arch_nmi_enter/exit`, `ack_bad_irq()`. Depends on HCR_EL2 access, hyp-mode detection, barriers, and generic hardirq infrastructure; integrates with IRQ/NMI entry code when the kernel runs in hyp mode. Risks/study: the `cnt/hcr` ordering is manually barrier-protected and easy to get wrong if modified.

## `sources/bpf-next/arch/arm64/include/asm/hugetlb.h`
Purpose: arm64 hugetlb hooks for cache/MTE flag clearing, huge PTE operations, and TLB flushing. Key symbols: `arch_clear_hugetlb_flags()`, `arch_make_huge_pte()`, `set_huge_pte_at()`, `huge_ptep_*`, `flush_hugetlb_tlb_range()`. Depends on cacheflush, MTE, page-table geometry, and generic hugetlb code; integrates with hugepage mapping/migration/protection changes. Risks/study: TLB flush stride chooses TTL hints based on mapping size, so page-size geometry matters.

## `sources/bpf-next/arch/arm64/include/asm/hw_breakpoint.h`
Purpose: hardware breakpoint/watchpoint control structures, encoders, and API declarations. Key symbols: `arch_hw_breakpoint_ctrl`, `arch_hw_breakpoint`, `encode_ctrl_reg()`, debug-register numbering/macros, `get_num_brps()`, `get_num_wrps()`. Depends on CPUID feature sanitization, hyp-mode detection, sysregs, and perf/breakpoint code elsewhere; integrates with perf HW breakpoints and ptrace stepping. Risks/study: EL2/hyp mode changes privilege encoding via `DBG_HMC_HYP`, so raw control values are context-sensitive.

## `sources/bpf-next/arch/arm64/include/asm/hwcap.h`
Purpose: userspace HWCAP bit definitions plus kernel-internal HWCAP numbering bridge. Key symbols: `COMPAT_HWCAP*`, `__khwcap_feature*`, included `asm/kernel-hwcap.h`, `ELF_HWCAP{,2,3}` macros. Depends on UAPI hwcap values and cpufeature-provided `cpu_get_elf_hwcap*`; integrates with ELF auxvec and kernel feature bitmaps. Risks/study: kernel HWCAP numbering is a dense internal namespace, not the raw userspace bit positions.

## `sources/bpf-next/arch/arm64/include/asm/hyp_image.h`
Purpose: namespace and linker-script helpers for KVM nVHE hyp image sections/symbols. Key symbols: `kvm_nvhe_sym()`, `HYP_SECTION_NAME`, `BEGIN_HYP_SECTION`, `HYP_SECTION`, `KVM_NVHE_ALIAS*`. Depends on whether code is built for `__KVM_NVHE_HYPERVISOR__` and linker-script context; integrates with separate hyp image layout and relocation tooling. Risks/study: section/symbol prefixing is the core isolation mechanism between hyp code and the main kernel namespace.

## `sources/bpf-next/arch/arm64/include/asm/hypervisor.h`
Purpose: arm64 hypervisor-service initialization surface. Key symbols: `kvm_init_hyp_services()`, `kvm_arm_hyp_service_available()`, `pkvm_init_hyp_services()`, `kvm_arch_init_hyp_services()`. Depends on Xen and optional pKVM guest support; integrates during hypervisor-service setup. Risks/study: the arch init helper currently only invokes pKVM guest initialization.

## `sources/bpf-next/arch/arm64/include/asm/image.h`
Purpose: arm64 kernel image header format and flag decoding helpers. Key symbols: `ARM64_IMAGE_MAGIC`, flag shifts/masks, `struct arm64_image_header`, `arm64_image_flag_field()`. Depends on little-endian fixed-width types; integrates with boot loaders and EFI stub image parsing. Risks/study: header fields are protocol data structures, so layout must stay exact.

## `sources/bpf-next/arch/arm64/include/asm/insn-def.h`
Purpose: small instruction-format constants shared by instruction tooling. Key symbols: `AARCH64_INSN_SIZE`, `AARCH64_BREAK_MON`, `AARCH64_BREAK_FAULT`. Depends on BRK immediate assignments; integrates with trap generation/decoding and generic instruction helpers. Risks/study: intentionally minimal but fundamental.

## `sources/bpf-next/arch/arm64/include/asm/insn.h`
Purpose: arm64 instruction classifier/encoder/decoder API plus many exact opcode predicates. Key symbols: large enums for hint/imm/register/branch/load-store/etc. categories, `aarch64_insn_is_*` predicate generators, `aarch64_insn_gen_*` builders, branch-offset extract/set helpers. Depends on `insn-def.h`, types, and out-of-line implementations elsewhere; integrates with ftrace, patching, probing, exception emulation, and static-branch/jump-label rewriting. Risks/study: this is the core machine-code toolbox, and many subsystems rely on these predicates matching encodings exactly.

## `sources/bpf-next/arch/arm64/include/asm/io.h`
Purpose: arm64 MMIO accessors, I/O barriers, write-combining copy helpers, and ioremap variants. Key symbols: `__raw_read*/write*`, `__iormb/__iowmb`, `__iowrite32_copy`, `__iowrite64_copy`, `ioremap*`, `ioremap_cache()`, `arm64_ioremap_prot_hook_register()`, `arm64_is_protected_mmio()`. Depends on barriers, alternatives, cpufeatures, memory/pgtable helpers, and RSI for Realm-aware MMIO; integrates with all device-driver MMIO and mapping code. Risks/study: raw accessors are native-endian, device loads may be patched to acquire forms for errata, and the copy helpers are explicitly tuned for contiguous WC stores plus `dgh()` hints.

## `sources/bpf-next/arch/arm64/include/asm/irq.h`
Purpose: arm64 IRQ hook declarations. Key symbols: `arch_trigger_cpumask_backtrace()`, `set_handle_irq()`, `set_handle_fiq()`, `nr_legacy_irqs()`. Depends on generic IRQ infrastructure; integrates with low-level IRQ dispatch registration and SMP backtrace triggering. Risks/study: no legacy IRQs are advertised.

## `sources/bpf-next/arch/arm64/include/asm/irq_work.h`
Purpose: trivial arch declaration that irq_work has an interrupt delivery mechanism. Key symbols: `arch_irq_work_has_interrupt()`. Depends on generic irq_work expectations; integrates as a capability boolean. Risks/study: no local complexity.

## `sources/bpf-next/arch/arm64/include/asm/irqflags.h`
Purpose: local IRQ enable/disable/save/restore for both DAIF-based and PMR-based masking. Key symbols: `arch_local_irq_enable/disable/save_flags/restore`, `arch_irqs_disabled*`, internal `__daif_*` and `__pmr_*` helpers. Depends on barriers, sysregs, GIC PMR state, and `system_uses_irq_prio_masking()`; integrates with generic `local_irq_*` APIs. Risks/study: saved “flags” mean different things in DAIF vs PMR mode, so code must use arch helpers consistently rather than interpret raw values generically.

## `sources/bpf-next/arch/arm64/include/asm/jump_label.h`
Purpose: arm64 static-key/jump-label asm glue. Key symbols: `JUMP_TABLE_ENTRY`, `ARCH_STATIC_BRANCH_ASM`, `arch_static_branch()`, `arch_static_branch_jump()`, `JUMP_LABEL_NOP_SIZE`. Depends on instruction size constants and generic static-key infrastructure; integrates with runtime branch patching. Risks/study: jump-table entries store relative offsets and a relocated key pointer, matching the arch patching machinery.

## `sources/bpf-next/arch/arm64/include/asm/kasan.h`
Purpose: arm64 KASAN arch hooks and init declarations. Key symbols: `arch_kasan_set/reset/get_tag`, `kasan_early_init()`, `kasan_init()`. Depends on arm64 memory tagging helpers (`mte-kasan.h`) and KASAN config; integrates with generic KASAN initialization and tag manipulation. Risks/study: on non-generic/non-SW-tags builds, only the generic `kasan_init()` stub remains here, so most behavior moves elsewhere.
