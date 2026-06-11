## `sources/bpf-next/arch/arm64/include/asm/uaccess.h`
Purpose: arm64 user-memory access primitives, PAN/TTBR0 toggling, masked user pointers, inline `get_user`/`put_user`, bulk copy/clear hooks, and MTE-aware nofault helpers.

Important symbols/configuration: `access_ok()`, `uaccess_ttbr0_enable/disable()`, `uaccess_enable_privileged()/disable_privileged()`, `uaccess_mask_ptr()`, `__raw_get_user`, `__raw_put_user`, `raw_copy_{from,to}_user`, `user_access_begin/end`, `clear_user`; behavior is split heavily by `CONFIG_ARM64_SW_TTBR0_PAN`, `CONFIG_ARM64_TAGGED_ADDR_ABI`, MTE support, and asm-goto support.

Dependencies/integration: ties together exception-table fixups, sysreg access, thread flags, `current_thread_info()->ttbr0`, MTE tag control, KASAN checks, and arch copy routines supplied elsewhere. This header is on the hot path for syscalls, faults, compat handling, and emulation code.

Risks/study notes: correctness depends on never sleeping between TTBR0 enable/disable windows; macros explicitly pre-evaluate expressions to avoid that. Pointer masking clears bit 55 to block TTBR1/kernel reachability, so any change in VA layout assumptions is sensitive. Exception-table annotations are central: faults become `-EFAULT` or zero-filled loads rather than crashes.

## `sources/bpf-next/arch/arm64/include/asm/unistd.h`
Purpose: arm64 syscall ABI policy header, selecting legacy/compat syscall wants and including the 64-bit syscall table.

Important symbols/configuration: `CONFIG_COMPAT` gates old ARM/compat syscall expectations and private compat SVC numbers like `__ARM_NR_compat_cacheflush`; always exposes `__ARCH_WANT_SYS_CLONE`, `__ARCH_WANT_NEW_STAT`, and `NR_syscalls`.

Dependencies/integration: includes generated `asm/unistd_64.h`; consumed by syscall wrappers, vDSO fallback code, and libc-facing UAPI layers.

Risks/study notes: small header, but these `__ARCH_WANT_*` flags control generic syscall table generation and compat glue, so accidental changes are ABI-visible.

## `sources/bpf-next/arch/arm64/include/asm/unistd32.h`
Purpose: compat/AArch32 syscall-number shim.

Important symbols/configuration: includes `asm/unistd_32.h` and aliases `__NR_sync_file_range2` to `__NR_arm_sync_file_range`.

Dependencies/integration: used by compat code needing legacy 32-bit syscall numbering.

Risks/study notes: purely ABI glue; renumbering or removing the alias would break old userspace expectations.

## `sources/bpf-next/arch/arm64/include/asm/uprobes.h`
Purpose: arm64 architecture definitions for user-space probes.

Important symbols/configuration: `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`, `struct arch_uprobe`, empty `struct arch_uprobe_task`, and handlers `uprobe_brk_handler()` plus `uprobe_single_step_handler()` with a stubbed `DBG_HOOK_ERROR` fallback when `CONFIG_UPROBES` is off.

Dependencies/integration: depends on arm64 breakpoint encodings, debug monitors, and probe instruction decoding.

Risks/study notes: `arch_uprobe` stores both original instruction and execute-out-of-line copy plus `simulate`; consumers must honor endianness via `__le32`.

## `sources/bpf-next/arch/arm64/include/asm/vdso.h`
Purpose: vDSO image layout metadata for arm64 and compat vDSO blobs.

Important symbols/configuration: `__VDSO_PAGES`, `VDSO_SYMBOL(base, name)`, externs for `vdso_start/end` and `vdso32_start/end`.

Dependencies/integration: requires generated `vdso-offsets.h`; used by kernel code that maps or patches the vDSO.

Risks/study notes: `VDSO_SYMBOL` relies on generated symbol offsets; mismatch between built image and offsets would be fatal.

## `sources/bpf-next/arch/arm64/include/asm/vdso/clocksource.h`
Purpose: declares arm64-supported vDSO clock modes.

Important symbols/configuration: `VDSO_ARCH_CLOCKMODES` includes `VDSO_CLOCKMODE_ARCHTIMER` for 32/64-bit tasks and `VDSO_CLOCKMODE_ARCHTIMER_NOCOMPAT` for 64-bit only.

Dependencies/integration: included by generic vDSO timekeeping code.

Risks/study notes: ordering feeds shared enum expansion; changing it affects vDSO/kernel agreement.

## `sources/bpf-next/arch/arm64/include/asm/vdso/compat_barrier.h`
Purpose: compat-vDSO-only barrier definitions for 32-bit code.

Important symbols/configuration: compile-time rejection under `__arch64__`, custom `dmb()` macro, and remapped `smp_mb/rmb/wmb` to AArch32 barrier instructions.

Dependencies/integration: used only by compat vDSO sources to avoid pulling normal kernel barrier definitions.

Risks/study notes: header intentionally undefines existing barrier macros; inclusion outside compat vDSO would be incorrect.

## `sources/bpf-next/arch/arm64/include/asm/vdso/compat_gettimeofday.h`
Purpose: compat vDSO syscall fallbacks and arch timer access for 32-bit tasks.

Important symbols/configuration: fallback stubs for `gettimeofday`, `clock_gettime{,32}`, `clock_getres{,32}` using `swi #0`; `__arch_get_hw_counter()` uses `mrrc p15` with surrounding `isb`; `__arch_get_vdso_u_time_data()` hides relocation-heavy access; `vdso_clocksource_ok()` accepts only `VDSO_CLOCKMODE_ARCHTIMER`.

Dependencies/integration: depends on compat syscall numbers, 32-bit time structs, vDSO time data, and compat barrier definitions.

Risks/study notes: strong emphasis on speculation barriers and relocation codegen. Only `ARCHTIMER` is accepted, so mode races force syscall fallback rather than trying alternate hardware counters.

## `sources/bpf-next/arch/arm64/include/asm/vdso/getrandom.h`
Purpose: inline vDSO helper to invoke the `getrandom` syscall directly on arm64.

Important symbols/configuration: `getrandom_syscall()` binds arguments to `x0/x1/x2`, syscall number to `x8`, and executes `svc #0`.

Dependencies/integration: includes `asm/unistd.h`, `asm/vdso/vsyscall.h`, and `vdso/datapage.h`; intended for vDSO getrandom fast-path/fallback plumbing.

Risks/study notes: this is still a syscall trampoline, not a pure userspace RNG path.

## `sources/bpf-next/arch/arm64/include/asm/vdso/gettimeofday.h`
Purpose: native arm64 vDSO time syscall fallbacks and counter access, with compat inclusion for non-`__aarch64__` builds.

Important symbols/configuration: native fallback stubs use `svc #0`; `__arch_get_hw_counter()` returns `0` only for `VDSO_CLOCKMODE_NONE` and otherwise uses `__arch_counter_get_cntvct()`. GCC+64K-page special case defines `__arch_get_vdso_u_time_data()` with `OPTIMIZER_HIDE_VAR()` to dodge bad absolute relocations.

Dependencies/integration: couples arch timer, alternatives/sysregs, vDSO clocksource enums, and generated datapage structures.

Risks/study notes: relocation/codegen quirks matter here because vDSO is a tiny ELF image with strict mapping constraints.

## `sources/bpf-next/arch/arm64/include/asm/vdso/processor.h`
Purpose: minimal vDSO `cpu_relax()` implementation.

Important symbols/configuration: `cpu_relax()` emits `yield`.

Dependencies/integration: used by vDSO spin/retry loops.

Risks/study notes: intentionally tiny; memory clobber prevents over-optimization around retry loops.

## `sources/bpf-next/arch/arm64/include/asm/vdso/vsyscall.h`
Purpose: arm64 vDSO clock update hook and inclusion point for generic vDSO syscall helpers.

Important symbols/configuration: `VDSO_PRECISION_MASK`, `__arch_update_vdso_clock()` sets `vdso_clock.mask`.

Dependencies/integration: must be included before `asm-generic/vdso/vsyscall.h` so generic code sees arm64 overrides.

Risks/study notes: the precision mask is arch-specific ABI/data-layout policy for time interpolation.

## `sources/bpf-next/arch/arm64/include/asm/vectors.h`
Purpose: declarations and selector logic for exception vector tables and branch-history hardening trampolines.

Important symbols/configuration: extern vector symbols, enum `arm64_bp_harden_el1_vectors`, per-CPU `this_cpu_vector`, `TRAMP_VALIAS`, and `arm64_get_bp_hardening_vector()`.

Dependencies/integration: tied to `entry.S` array ordering, fixmap/trampoline mappings, and CPU capability checks like `ARM64_UNMAP_KERNEL_AT_EL0`.

Risks/study notes: enum order must stay synchronized with assembly arrays. Wrong slot math would redirect exception entry to the wrong mitigation/trampoline.

## `sources/bpf-next/arch/arm64/include/asm/vermagic.h`
Purpose: module vermagic architecture string.

Important symbols/configuration: `MODULE_ARCH_VERMAGIC` is `"aarch64"`.

Dependencies/integration: part of module loader ABI compatibility checks.

Risks/study notes: tiny but ABI-significant for module loading.

## `sources/bpf-next/arch/arm64/include/asm/virt.h`
Purpose: arm64 hypervisor/hyp-stub interface definitions and helpers for EL2/KVM mode state.

Important symbols/configuration: HVC stub numbers like `HVC_SET_VECTORS`, `HVC_SOFT_RESTART`, `HVC_FINALISE_EL2`; boot mode constants and flags; helpers such as `is_hyp_mode_available()`, `is_hyp_mode_mismatched()`, `is_kernel_in_hyp_mode()`, `has_vhe()`, `is_protected_kvm_enabled()`, `has_hvhe()`, `is_hyp_nvhe()`.

Dependencies/integration: depends on sysregs, cpufeatures, KVM static keys, bootloader-populated `__boot_cpu_mode`, and hyp assembly.

Risks/study notes: many helpers are written so the compiler can dead-strip VHE/NVHE-only code paths. Boot mode checks become subtle once pKVM is initialized because CPUs may later appear to boot at EL1.

## `sources/bpf-next/arch/arm64/include/asm/vmalloc.h`
Purpose: arm64 vmalloc huge-mapping policy hooks.

Important symbols/configuration: when `CONFIG_HAVE_ARCH_HUGE_VMAP` is set, provides `arch_vmap_pud_supported()`, always-true `arch_vmap_pmd_supported()`, PTE contiguous mapping sizing/unmapping helpers, and supported shift selection; always provides `arch_vmap_pgprot_tagged()`.

Dependencies/integration: relies on page table helpers like `pud_sect_supported()`, `pte_valid_cont()`, and tag-aware pgprot handling.

Risks/study notes: contiguous PTE optimization requires both VA and PA alignment; wrong sizing would corrupt mappings or TLB assumptions.

## `sources/bpf-next/arch/arm64/include/asm/vmap_stack.h`
Purpose: arm64 VMAP stack allocation helper with enforced alignment and tag reset.

Important symbols/configuration: `arch_alloc_vmap_stack()` calls `__vmalloc_node()` with `THREAD_ALIGN` and `THREADINFO_GFP`, then `kasan_reset_tag()`.

Dependencies/integration: ties stack allocation to KASAN/MTE tagging and uniform alignment required for overflow detection.

Risks/study notes: alignment is part of overflow-detection correctness, not just performance.

## `sources/bpf-next/arch/arm64/include/asm/vncr_mapping.h`
Purpose: constant byte offsets for system registers stored in a VNCR page.

Important symbols/configuration: large list of `VNCR_*` offsets spanning EL2/EL1 timer, trap, GIC, PMU, MPAM, and debug-related state.

Dependencies/integration: consumed by virtualization/KVM code that treats VNCR as a packed register page.

Risks/study notes: this is binary-layout ABI inside virtualization code. Offsets are byte displacements and must match architectural expectations exactly.

## `sources/bpf-next/arch/arm64/include/asm/word-at-a-time.h`
Purpose: arm64 word-at-a-time helpers for string scanning and safe unaligned kernel loads.

Important symbols/configuration: little-endian specialization defines `struct word_at_a_time`, `has_zero()`, `find_zero()`, `zero_bytemask()`; big-endian falls back to generic. `load_unaligned_zeropad()` uses an exception-table wrapped `ldr` under async MTE TCO disable/enable.

Dependencies/integration: used by optimized string routines and scanners; relies on extable macro support and MTE async controls.

Risks/study notes: `load_unaligned_zeropad()` intentionally tolerates page-crossing faults by zero-padding the missing tail, which is a subtle semantic contract.

## `sources/bpf-next/arch/arm64/include/asm/xen/events.h`
Purpose: arm64 Xen event/IPI hooks.

Important symbols/configuration: `enum ipi_vector` placeholder range, `xen_irqs_disabled()`, `xchg_xen_ulong()`, `xen_support_evtchn_rebind()`.

Dependencies/integration: wraps generic Xen logic with arm64 register/atomic helpers.

Risks/study notes: event-channel rebind is declared always supported here, so higher layers assume that capability unconditionally.

## `sources/bpf-next/arch/arm64/include/asm/xen/hypercall.h`
Purpose: arm64 Xen hypercall include shim.

Important symbols/configuration: direct include of `xen/arm/hypercall.h`.

Dependencies/integration: provides arch path expected by generic code.

Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm64/include/asm/xen/hypervisor.h`
Purpose: arm64 Xen hypervisor include shim.

Important symbols/configuration: direct include of `xen/arm/hypervisor.h`.

Dependencies/integration: compatibility include path.

Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm64/include/asm/xen/interface.h`
Purpose: arm64 Xen interface include shim.

Important symbols/configuration: direct include of `xen/arm/interface.h`.

Dependencies/integration: compatibility include path.

Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm64/include/asm/xen/page.h`
Purpose: Xen page helpers for arm64.

Important symbols/configuration: includes Xen ARM page definitions and defines `xen_kernel_unmapped_at_usr()` via `arm64_kernel_unmapped_at_el0()`.

Dependencies/integration: bridges Xen assumptions to arm64 KPTI/unmapped-at-EL0 state.

Risks/study notes: tiny adapter, but it exposes kernel/user mapping policy to Xen code.

## `sources/bpf-next/arch/arm64/include/asm/xen/swiotlb-xen.h`
Purpose: arm64 Xen SWIOTLB include shim.

Important symbols/configuration: direct include of `xen/arm/swiotlb-xen.h`.

Dependencies/integration: compatibility include path.

Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm64/include/asm/xen/xen-ops.h`
Purpose: arm64 Xen operations include shim.

Important symbols/configuration: direct include of `xen/arm/xen-ops.h`.

Dependencies/integration: compatibility include path.

Risks/study notes: no local logic.

## `sources/bpf-next/arch/arm64/include/uapi/asm/Kbuild`
Purpose: UAPI export/build manifest for arm64 asm headers.

Important symbols/configuration: exports `unistd_64.h` via `syscall-y`; reuses generic `kvm_para.h` via `generic-y`.

Dependencies/integration: consumed by kernel header installation/build system.

Risks/study notes: small but determines what userspace-visible headers get installed/generated.

## `sources/bpf-next/arch/arm64/include/uapi/asm/auxvec.h`
Purpose: arm64 ELF auxiliary vector constants.

Important symbols/configuration: defines `AT_SYSINFO_EHDR`, `AT_MINSIGSTKSZ`, `AT_VECTOR_SIZE_ARCH`.

Dependencies/integration: consumed by libc, loader, and signal-stack sizing logic.

Risks/study notes: these are UAPI ABI numbers; changing them is not viable.

## `sources/bpf-next/arch/arm64/include/uapi/asm/bitsperlong.h`
Purpose: UAPI word-size selection with compat-vDSO exception.

Important symbols/configuration: sets `__BITS_PER_LONG` to 32 only for `__KERNEL__ && !__aarch64__`, otherwise 64, then includes generic helpers.

Dependencies/integration: shared by kernel/UAPI consumers and compat vDSO builds.

Risks/study notes: the special case exists specifically so compat vDSO code sees 32-bit long semantics.

## `sources/bpf-next/arch/arm64/include/uapi/asm/bpf_perf_event.h`
Purpose: arm64 perf/BPF register type aliasing.

Important symbols/configuration: `typedef struct user_pt_regs bpf_user_pt_regs_t`.

Dependencies/integration: BPF perf event helpers consume ptrace register layout without duplicating it.

Risks/study notes: UAPI layout coupling means `user_pt_regs` compatibility matters to BPF tooling too.

## `sources/bpf-next/arch/arm64/include/uapi/asm/byteorder.h`
Purpose: arm64 endianness selection for UAPI.

Important symbols/configuration: includes big- or little-endian Linux byteorder headers based on `__AARCH64EB__`.

Dependencies/integration: foundational UAPI include for networking/filesystem/ioctl structures.

Risks/study notes: simple include switch, but pervasive.

## `sources/bpf-next/arch/arm64/include/uapi/asm/fcntl.h`
Purpose: arm64 open/fcntl flag definitions with AArch32-compatible values.

Important symbols/configuration: overrides `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`, then includes `asm-generic/fcntl.h`.

Dependencies/integration: UAPI for libc/syscall callers.

Risks/study notes: comment notes compat motivation; values are ABI and must stay stable.

## `sources/bpf-next/arch/arm64/include/uapi/asm/hwcap.h`
Purpose: arm64 userspace CPU capability bit definitions for `AT_HWCAP`, `AT_HWCAP2`, and `AT_HWCAP3`.

Important symbols/configuration: long bit lists covering FP/SIMD, crypto, SVE/SME, MTE, BTI, RNG, F8, GCS, POE, LS64, etc., with 64-bit-safe `1UL` use for high bits.

Dependencies/integration: kernel populates auxv, libc and JITs consume these bits for feature dispatch.

Risks/study notes: pure UAPI ABI surface. High-bit usage and split across HWCAP/HWCAP2/HWCAP3 are important for forward compatibility and userspace probing logic.

## `sources/bpf-next/arch/arm64/include/uapi/asm/kvm.h`
Purpose: primary arm64 KVM userspace ABI header.

Important symbols/configuration: register structs (`kvm_regs`, debug, PMU, event, MTE tag copy, counter offset), device/VGIC constants, vCPU feature bits, PSCI constants, hypercall exit flags, and the large register-ID encoding scheme for core regs, sysregs, timers, SVE, firmware pseudo-registers, and feature bitmaps.

Dependencies/integration: builds on ptrace/SVE context UAPI and generic KVM ioctl conventions. It defines the userspace-visible contract for VMMs like QEMU.

Risks/study notes: this is dense ABI territory. Notable footgun documented inline: `KVM_REG_ARM_TIMER_CVAL` and `..._CNT` are historically swapped and must remain that way. Offsets/encodings are source-level ABI, not just implementation detail.

## `sources/bpf-next/arch/arm64/include/uapi/asm/mman.h`
Purpose: arm64 memory-protection UAPI extensions.

Important symbols/configuration: `PROT_BTI`, `PROT_MTE`, and arm64-specific pkey mask overrides adding read/execute-disable bits.

Dependencies/integration: used by `mmap`/`mprotect` callers and libc constants.

Risks/study notes: these bits affect executable mapping semantics and memory-tagging behavior; they are externally visible ABI.

## `sources/bpf-next/arch/arm64/include/uapi/asm/param.h`
Purpose: arm64 basic system parameters.

Important symbols/configuration: `EXEC_PAGESIZE` fixed at 65536 plus generic params.

Dependencies/integration: visible to userspace headers and tools relying on execution-page assumptions.

Risks/study notes: notable because it advertises 64K exec page size even though runtime kernel page size may vary elsewhere in the ecosystem.

## `sources/bpf-next/arch/arm64/include/uapi/asm/perf_regs.h`
Purpose: arm64 perf sample register enumeration.

Important symbols/configuration: enum values for `X0`..`PC`, `PERF_REG_ARM64_MAX`, and pseudo/extended `PERF_REG_ARM64_VG` with `PERF_REG_EXTENDED_MASK`.

Dependencies/integration: perf userspace decoders and kernel perf register capture must agree on numbering.

Risks/study notes: enum numbering is ABI; note the gap to `VG = 46` for extended register compatibility.

## `sources/bpf-next/arch/arm64/include/uapi/asm/posix_types.h`
Purpose: arm64 legacy POSIX type glue.

Important symbols/configuration: defines old 16-bit UID/GID kernel types, then includes generic posix types.

Dependencies/integration: supports old ABI structures.

Risks/study notes: compatibility-only but externally visible.

## `sources/bpf-next/arch/arm64/include/uapi/asm/ptrace.h`
Purpose: arm64 ptrace/register-set UAPI for GP regs, FPSIMD, HW debug, SVE/SME/ZA/GCS, PAC masks/keys, and PSTATE bits.

Important symbols/configuration: `user_pt_regs`, `user_fpsimd_state`, `user_hwdebug_state`, `user_sve_header`, numerous `SVE_PT_*` and `ZA_PT_*` sizing/offset macros, ptrace request numbers like `PTRACE_PEEKMTETAGS`, and PSTATE/PSR bit definitions.

Dependencies/integration: foundational UAPI for ptrace, core dumps, signal frames, BPF perf aliasing, and KVM register mirroring.

Risks/study notes: many macros encode layout formulas rather than fixed structs because SVE/ZA are scalable. Endianness rules differ between FPSIMD `vregs[]` and SVE scalable register payloads; tools must respect that.

## `sources/bpf-next/arch/arm64/include/uapi/asm/setup.h`
Purpose: simple arm64 setup UAPI.

Important symbols/configuration: `COMMAND_LINE_SIZE` is 2048.

Dependencies/integration: bootloaders/tools can use this limit.

Risks/study notes: trivial but ABI-facing.

## `sources/bpf-next/arch/arm64/include/uapi/asm/sigcontext.h`
Purpose: arm64 signal-frame UAPI, including base `sigcontext` and extensible records for FPSIMD, ESR, POE, SVE, TPIDR2, FPMR, ZA, ZT, and GCS.

Important symbols/configuration: `struct sigcontext`, `_aarch64_ctx`, magic constants like `FPSIMD_MAGIC`, `SVE_MAGIC`, `ZA_MAGIC`, `GCS_MAGIC`, `extra_context`, and the large `SVE_SIG_*`, `ZA_SIG_*`, `ZT_SIG_*` layout macros.

Dependencies/integration: consumed by signal delivery/return, debuggers, crash tools, and any userspace that manually parses signal frames.

Risks/study notes: this is a carefully versioned extensible record format. Comments explicitly document which records must stay inside the 4K reserved area and how larger opt-in contexts are chained. Misparsing live-vs-nonlive SVE/ZA state is a common hazard.

## `sources/bpf-next/arch/arm64/include/uapi/asm/signal.h`
Purpose: arm64 signal UAPI additions.

Important symbols/configuration: `SA_RESTORER`, `MINSIGSTKSZ`, `SIGSTKSZ`, then generic signal definitions.

Dependencies/integration: libc and user programs consume these constants.

Risks/study notes: `MINSIGSTKSZ` is tied to expanding signal-frame content, especially scalable vector state.

## `sources/bpf-next/arch/arm64/include/uapi/asm/statfs.h`
Purpose: arm64 `statfs64` packing policy.

Important symbols/configuration: `ARCH_PACK_COMPAT_STATFS64` is `__attribute__((packed,aligned(4)))`, then generic statfs definitions.

Dependencies/integration: compat ABI layout control.

Risks/study notes: structure packing/alignment is externally visible and easy to break accidentally.

## `sources/bpf-next/arch/arm64/include/uapi/asm/sve_context.h`
Purpose: shared low-level SVE sizing/layout macros for other UAPI headers.

Important symbols/configuration: scalable vector bounds (`__SVE_VQ_MIN/MAX`, `__SVE_VL_MIN/MAX`), register counts, validity macros, and offset/size macros for Z/P/FFR payloads.

Dependencies/integration: included by ptrace and sigcontext headers; this is not meant for direct standalone userspace use.

Risks/study notes: `__SVE_VQ_MAX` is intentionally much larger than current hardware to preserve forward portability, so static allocations based on it can explode in size.

## `sources/bpf-next/arch/arm64/include/uapi/asm/ucontext.h`
Purpose: arm64 `ucontext` UAPI layout.

Important symbols/configuration: `struct ucontext` with `uc_flags`, `uc_link`, `uc_stack`, `uc_sigmask`, fixed extra unused space for glibc’s 1024-bit `sigset_t`, and trailing `sigcontext`.

Dependencies/integration: used by signal handlers, libc, and unwind/runtime machinery.

Risks/study notes: the explicit padding for glibc’s larger signal mask is ABI glue that must not be “cleaned up.”

## `sources/bpf-next/arch/arm64/include/uapi/asm/unistd.h`
Purpose: arm64 UAPI syscall-number include.

Important symbols/configuration: direct include of `asm/unistd_64.h`.

Dependencies/integration: installed userspace header.

Risks/study notes: thin wrapper only.

## `sources/bpf-next/arch/arm64/kernel/Makefile`
Purpose: build manifest and per-object compiler/instrumentation policy for `arch/arm64/kernel`.

Important symbols/configuration: object lists by `CONFIG_*`, special flags removing ftrace or stack protector on sensitive files, KASAN/KCOV disablement on hot/fragile units, and explicit dependencies for embedded `vdso*.so` into wrapper objects.

Dependencies/integration: feeds Kbuild for core arm64 kernel objects, compat support, KVM-adjacent pieces, vDSO wrapping, and subdirs like `probes/` and `pi/`.

Risks/study notes: many flags are correctness-driven, not just optimization. Example: `syscall.o` disables stack protector due to randomized kernel stack offset, and `entry-common.o` disables KCOV because noinstr is insufficient alone.

## `sources/bpf-next/arch/arm64/kernel/acpi.c`
Purpose: arm64 ACPI bootstrap, firmware table mapping, ACPI-vs-DT selection, EFI-backed ACPI memory attribute handling, APEI SEA claiming, and a few CPU/UID helpers.

Important symbols/configuration: `parse_acpi()` early param handling (`off/on/force/nospcr`), `dt_is_stub()`, `acpi_boot_table_init()`, `acpi_fadt_sanity_check()`, `acpi_psci_present()/use_hvc()`, `acpi_os_ioremap()`, `apei_claim_sea()`, `arch_reserve_mem_area()`, `acpi_get_cpu_uid()` and `get_cpu_for_acpi_id()`.

Dependencies/integration: couples ACPI core, FADT/MADT/SPCR/BGRT/FACS parsing, EFI memmap attributes, memblock, suspend signature capture, GHES/APEI, and arm64 DAIF/NMI semantics.

Risks/study notes: several security/correctness checks prevent AML or ACPI overrides from remapping kernel memory improperly. `acpi_os_ioremap()` carefully distinguishes EFI memory classes and rejects multi-region spans. Boot-time ACPI enablement depends on both command line and whether the DT is only a stub.

## `sources/bpf-next/arch/arm64/kernel/acpi_numa.c`
Purpose: parses ACPI SRAT GICC affinity to build CPU-to-node mappings for arm64 NUMA.

Important symbols/configuration: `acpi_early_node_map[]`, `acpi_numa_get_nid()`, `acpi_parse_gicc_pxm()`, `acpi_map_cpus_to_nodes()`, `acpi_numa_gicc_affinity_init()`.

Dependencies/integration: uses SRAT parsing, `get_cpu_for_acpi_id()`, PXM-to-node mapping, and NUMA node bitmaps.

Risks/study notes: code tolerates SRAT entries for non-possible CPUs by skipping them. Header-length validation in `acpi_numa_gicc_affinity_init()` is the main hard failure path.

## `sources/bpf-next/arch/arm64/kernel/acpi_parking_protocol.c`
Purpose: ACPI parking protocol implementation for secondary CPU bring-up.

Important symbols/configuration: mailbox structs, per-CPU `cpu_mailbox_entries`, setters/validators, and `acpi_parking_protocol_ops` with `cpu_init`, `cpu_prepare`, `cpu_boot`, `cpu_postboot`.

Dependencies/integration: wired into `cpu_ops.c`; uses `ioremap`, endian-stable mailbox writes, `secondary_entry`, and `arch_send_wakeup_ipi()`.

Risks/study notes: mailbox memory is mapped device-nGnRE even though spec prefers nGnRnE; comment argues the mismatch is harmless. Firmware must preset `cpu_id` to `~0U` and later clear `entry_point`; postboot warns if it does not.

## `sources/bpf-next/arch/arm64/kernel/alternative.c`
Purpose: runtime patching of alternative instruction sequences in kernel text, modules, and the vDSO.

Important symbols/configuration: `alt_instr` pointer helpers, `alternative_is_applied()`, `get_alt_insn()`, `patch_alternative()`, private `clean_dcache_range_nopatch()`, `__apply_alternatives()`, vDSO scanning via ELF sections, `apply_boot_alternatives()`, `apply_alternatives_all()`, `apply_alternatives_module()`, and exported `alt_cb_patch_nops()`.

Dependencies/integration: depends on cpufeature capability bitmaps, instruction decoder/rewriter helpers, stop_machine, cache maintenance, lm aliases, and `vdso_start`.

Risks/study notes: PC-relative instructions are rewritten carefully for new placement; literal-using instructions other than handled branch/adrp cases trigger `BUG()`. Early/noinstr constraints explain why cache maintenance is reimplemented locally and why stop-machine synchronization is extremely simple.

## `sources/bpf-next/arch/arm64/kernel/armv8_deprecated.c`
Purpose: runtime handling for deprecated/obsolete AArch32 instructions on arm64, with emulation, optional hardware enablement, and sysctl control.

Important symbols/configuration: `insn_emulation_mode`, `legacy_insn_status`, per-instruction descriptors, SWP/SWPB emulation with LL/SC loops, CP15 barrier emulation, `setend` emulation, sysctl handler `emulation_proc_handler()`, CPU-wide hardware toggling, `try_emulate_armv8_deprecated()`, and `armv8_deprecated_init()`.

Dependencies/integration: relies on compat mode detection, instruction decode helpers, uaccess windows, perf software events, tracepoints from `trace-events-emulation.h`, CPU hotplug, and sysctl registration.

Risks/study notes: SWP emulation deliberately retries only a bounded number of LL/SC loops before returning `-EAGAIN` and rescheduling, which avoids livelock. Mode changes race with traps, so trap handling treats `INSN_HW`/`INSN_EMULATE` conservatively to avoid spurious undef exceptions.

## `sources/bpf-next/arch/arm64/kernel/asm-offsets.c`
Purpose: build-time generator for numeric offsets/constants consumed by arm64 assembly.

Important symbols/configuration: `DEFINE()` emissions for task/thread fields, `pt_regs`, ftrace regs, KVM contexts, suspend data, SMCCC structs, trampoline alias, ptrauth keys, kexec fields, and various feature constants.

Dependencies/integration: includes many core headers solely to compute `offsetof()`/`sizeof()` values; output feeds generated asm-offset headers.

Risks/study notes: any C struct layout change affecting assembly paths must be reflected here. This file is a C-to-assembly ABI generator.

## `sources/bpf-next/arch/arm64/kernel/cacheinfo.c`
Purpose: cache topology detection and cacheinfo population for arm64.

Important symbols/configuration: `cache_line_size()`, `get_cache_type()`, `detect_cache_level()`, `early_cache_level()`, `init_cache_level()`, `populate_cache_leaves()`.

Dependencies/integration: uses `CLIDR_EL1`, ACPI or DT cache-level info, `cpu_cacheinfo`, and generic cacheinfo framework.

Risks/study notes: firmware may report external unified caches absent from CLIDR, so leaf counts can be extended beyond architected levels. Population assumes separate I/D caches need two leaves.

## `sources/bpf-next/arch/arm64/kernel/compat_alignment.c`
Purpose: fixes up 32-bit user misaligned access traps by decoding ARM/Thumb instructions and emulating affected LDRD/STRD/LDM/STM forms.

Important symbols/configuration: instruction-field macros, `do_alignment_ldrdstrd()`, `do_alignment_ldmstm()`, Thumb-to-ARM conversion helpers, `do_alignment_t32_to_handler()`, and top-level `do_compat_alignment_fixup()`.

Dependencies/integration: uses compat mode checks, `get_user`/`put_user`, perf alignment-fault events, and `arm64_skip_faulting_instruction()`.

Risks/study notes: only multiword instructions that still fault on modern cores are handled; ordinary word-sized unaligned accesses are intentionally ignored. Thumb decoding is selective and returns `BAD_INSTR` for unsupported forms, pushing them back to normal fault handling.

## `sources/bpf-next/arch/arm64/kernel/cpu-reset.S`
Purpose: low-level soft CPU restart entry in identity-mapped text.

Important symbols/configuration: `cpu_soft_restart(el2_switch, entry, arg0, arg1, arg2)` disables MMU via `INIT_SCTLR_EL1_MMU_OFF`, optionally issues `HVC_SOFT_RESTART`, then branches to the physical reset vector with arguments rearranged.

Dependencies/integration: depends on idmap execution, EL2 stub hypercall interface, and assembler helpers/macros.

Risks/study notes: must run with flat identity mapping and correct EL state assumptions. Misuse would jump to physical addresses with the MMU off.

## `sources/bpf-next/arch/arm64/kernel/cpu_errata.c`
Purpose: arm64 CPU erratum detection and capability table for runtime mitigations and traps.

Important symbols/configuration: target-CPU override plumbing, MIDR/revidr matching helpers, many erratum-specific match lists and predicates, enable hooks like `cpu_enable_trap_ctr_access()` and `cpu_enable_impdef_pmuv3_traps()`, and the final `arm64_errata[]` capability table.

Dependencies/integration: deeply tied to cpufeature framework, MIDR tables, KVM/EL2 state, static keys, trap bits in SCTLR/HACR, and mitigation helpers declared elsewhere.

Risks/study notes: this file is policy-heavy. Some entries are `WEAK_LOCAL_CPU_FEATURE` to permit late CPUs with per-CPU workarounds, while others are system-wide or local errata. Target-implementation override support means matching can operate on supplied MIDRs rather than current hardware, which matters for tooling or staged detection flows.

## `sources/bpf-next/arch/arm64/kernel/cpu_ops.c`
Purpose: selects and stores per-CPU bring-up operations based on DT `enable-method` or ACPI enable method.

Important symbols/configuration: static `cpu_ops[]`, supported-op tables for DT vs ACPI, `cpu_get_ops()`, `cpu_read_enable_method()`, `init_cpu_ops()`, `get_cpu_ops()`.

Dependencies/integration: bridges firmware description (`of_get_cpu_node`, `acpi_get_enable_method`) to concrete backends such as spin-table, PSCI, and ACPI parking protocol.

Risks/study notes: boot CPU is treated specially to suppress spurious warnings when firmware omits an enable method for CPU0. Unsupported method strings fail early with `-EOPNOTSUPP`, blocking secondary bring-up.
