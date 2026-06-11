## `sources/bpf-next/arch/arm64/kernel/cpufeature.c`
Purpose: central arm64 CPU feature registry/sanitizer. It snapshots boot CPU ID registers, derives system-wide “safe” values for heterogeneous systems, maps those to internal capabilities (`system_cpucaps`) and exported user ABI HWCAP bits (`elf_hwcap`), and gates late CPU onlining.

Important symbols/configuration:
- Register field tables: `ftr_id_*`, `ftr_ctr`, `ftr_dczid`, `ftr_mpamidr`, etc. encode per-field visibility, strictness, and safe-value policy.
- Register metadata: `arm64_ftr_regs[]`, `get_arm64_ftr_reg*()`, `init_cpu_ftr_reg()`, `update_cpu_ftr_reg()`, `read_sanitised_ftr_reg()`.
- Capability plumbing: `arm64_features[]`, `arm64_elf_hwcaps[]`, `compat_elf_hwcaps[]`, `cpucap_ptrs[]`, `update_cpu_capabilities()`, `enable_cpu_capabilities()`, `verify_local_cpu_caps()`.
- Boot/system setup stages: `init_cpu_features()`, `setup_boot_cpu_features()`, `setup_system_features()`, `setup_user_features()`.
- Config-heavy paths: `CONFIG_COMPAT`, `CONFIG_ARM64_SVE/SME/MTE/BTI/GCS/POE/PSEUDO_NMI/PTR_AUTH/KVM/HW_PERF_EVENTS/HW_AFDBM`.

Dependencies:
- Consumes per-CPU register snapshots from `cpuinfo.c`.
- Drives alternative patching and static-key decisions via cpucaps.
- Exposes sanitized register values used by KVM, userspace MRS emulation, `/proc` HWCAP consumers, and subsystems like SVE/SME/MTE/MPAM.
- Touches firmware/hypervisor-facing logic: GIC SRE, KPTI, nested virt, pKVM, MPAM, pseudo-NMI.

Integration role:
- This is the policy layer between raw hardware ID registers and the rest of the arm64 kernel. Other code should avoid raw register assumptions and query sanitized values/caps instead.

Risks:
- Table ordering is critical: `arm64_ftr_regs[]` must stay sorted for `bsearch()`, and per-register field entries must be descending/non-overlapping; `sort_ftr_regs()` only checks at boot.
- Wrong `FTR_*` policy/visibility can silently over-advertise ABI features or unnecessarily taint/park CPUs.
- 32-bit EL0 mismatch handling is complex: `allow_mismatched_32bit_el0`, `cpu_32bit_el0_mask`, sysfs exposure, and CPU hot-unplug restrictions interact.
- Late CPU verification is strict; misclassified optional/permitted capabilities can kill hotplugged CPUs or panic.

Study notes:
- Read this in layers: field tables -> `init/update/check` register flow -> cpucap matching/enablement -> HWCAP export.
- `FTR_VISIBLE` vs `user_mask` vs HWCAP generation is the key ABI boundary.
- `arm64_features[]` is effectively the arm64 feature matrix and worth indexing separately.

## `sources/bpf-next/arch/arm64/kernel/cpuinfo.c`
Purpose: records raw CPU register state into `struct cpuinfo_arm64`, exposes user-readable CPU info, and feeds the feature-sanitization pipeline.

Important symbols/configuration:
- Storage: per-CPU `cpu_data`, boot snapshot `boot_cpu_data`.
- Register capture: `__cpuinfo_store_cpu()`, `__cpuinfo_store_cpu_32bit()`, `cpuinfo_store_boot_cpu()`, `cpuinfo_store_cpu()`.
- Output ABI: `/proc/cpuinfo` via `cpuinfo_op` and `c_show()`.
- Sysfs per-CPU register export: `regs/identification/*` via `cpuid_cpu_online()`, `cpuinfo_regs_init()`.
- HWCAP string tables: `hwcap_str[]`, `compat_hwcap_str[]`, `compat_hwcap2_str[]`.

Dependencies:
- Uses `read_cpuid*()` helpers, timer frequency, and `system_supports_sme()` / feature predicates from `cpufeature.c`.
- Calls `init_cpu_features()` for boot CPU and `update_cpu_features()` for later CPUs.
- Reads global HWCAP state via `cpu_have_feature()` and compat HWCAP globals.

Integration role:
- Supplies the raw inputs consumed by `cpufeature.c`; also exposes the post-sanitization result to userspace through `/proc/cpuinfo` feature strings.

Risks:
- `reg_ctr` intentionally stores `read_cpuid_effective_cachetype()` rather than raw CTR_EL0; mixing raw/effective values elsewhere would create false mismatches.
- `/proc/cpuinfo` “Features” is derived from HWCAP state, not per-CPU raw registers.
- Sysfs `regs` exposure only appears for online CPUs and only after hotplug callbacks succeed.

Study notes:
- Compare `__cpuinfo_store_cpu()` fields against the `init_cpu_features()` calls in `cpufeature.c`; the file pair forms the raw-to-sanitized pipeline.
- `boot_cpu_data` is copied, not referenced, because boot CPU may later hotplug.

## `sources/bpf-next/arch/arm64/kernel/crash_dump.c`
Purpose: minimal arm64 kdump helpers for reading old memory and the ELF core header from the crashed kernel.

Important symbols/configuration:
- `copy_oldmem_page()`: maps old physical memory with `memremap(..., MEMREMAP_WB)`, copies through `copy_to_iter()`, unmaps.
- `elfcorehdr_read()`: reads crash kernel ELF core header via `phys_to_virt()` and advances `*ppos`.

Dependencies:
- Generic crash dump interfaces (`linux/crash_dump.h`, `iov_iter`).
- Address conversion helpers from `asm/memory.h`.

Integration role:
- Backend used by kdump/kexec readers when exposing crashed-kernel memory and core metadata.

Risks:
- `copy_oldmem_page()` returns the copied byte count, not a strict success/failure code.
- `elfcorehdr_read()` assumes the header physical address is directly virtually accessible in the crash kernel.

Study notes:
- Very small file; the main arm64-specific choice is remapping pages rather than assuming direct mapping for arbitrary oldmem pages.

## `sources/bpf-next/arch/arm64/kernel/debug-monitors.c`
Purpose: implements arm64 self-hosted debug monitor control, single-step support, and BRK/BKPT exception dispatch.

Important symbols/configuration:
- Architecture/version probe: `debug_monitors_arch()` reads sanitized `ID_AA64DFR0_EL1.DebugVer`.
- MDSCR control: `mdscr_read()`, `mdscr_write()`, per-CPU `mde_ref_count`/`kde_ref_count`, `enable_debug_monitors()`, `disable_debug_monitors()`.
- Init hooks: debugfs `debug_enabled`, early param `nodebugmon`, CPU hotplug `clear_os_lock()`.
- Exception handlers: `do_el0_softstep()`, `do_el1_softstep()`, `do_el0_brk64()`, `do_el1_brk64()`, `try_handle_aarch32_break()`.
- User/kernel stepping API: `user_*single_step()`, `kernel_*single_step()`.

Dependencies:
- Consumes sanitized feature registers from `cpufeature.c`.
- Integrates with ptrace, uprobes, kprobes, kretprobes, KGDB, KASAN, UBSAN, CFI, and generic trap delivery.
- Used by the EL0/EL1 exception paths in `entry-common.c`.

Integration role:
- Dispatch point for software breakpoints and single-step state transitions once low-level exception entry has decoded ESR.

Risks:
- Refcounted enable/disable paths rely on non-preemptible context.
- `disable_debug_monitors()` builds a bitmask by complementing bits; easy to misread, though intentional.
- Userspace AArch32 breakpoint decoding uses `get_user()` from faulting PC and only handles architected breakpoint encodings.

Study notes:
- `call_el1_break_hook()` is the key kernel BRK multiplexer.
- Step-state helpers manipulate saved SPSR.SS rather than only live hardware state.

## `sources/bpf-next/arch/arm64/kernel/efi-header.S`
Purpose: emits the PE/COFF/UEFI header embedded at the front of the arm64 kernel image.

Important symbols/configuration:
- `efi_signature_nop`: either emits the fake `"MZ"` opcode (`ccmp`) under `CONFIG_EFI` or an ordinary `nop`.
- `__EFI_PE_HEADER`: constructs PE headers, optional header, section table, debug directory, and BTI metadata.
- Config-sensitive payloads: `CONFIG_EFI`, `CONFIG_DEBUG_EFI`, `CONFIG_ARM64_BTI_KERNEL`.

Dependencies:
- Relies on linker symbols like `__initdata_begin`, `_end`, `__efistub_efi_pe_entry`, `__pecoff_data_size`.
- Pulls constants from PE/COFF headers and arm64 image layout macros.

Integration role:
- Makes the Image bootable by UEFI firmware and optionally advertises debug/BTI properties to loaders and tools.

Risks:
- Offsets/sizes are hand-assembled; linker layout changes can break bootability or tool compatibility.
- Debug directory emission is split between header and `.init.rodata` because PE RVAs require section coverage.

Study notes:
- This file is mostly ABI/format glue. The comments around `MZ` and debug table placement are the non-obvious parts.

## `sources/bpf-next/arch/arm64/kernel/efi-rt-wrapper.S`
Purpose: assembly wrapper around EFI runtime calls that switches to a dedicated EFI runtime stack, preserves callee-saved state, and detects forbidden `x18` corruption.

Important symbols/configuration:
- Entry wrapper: `__efi_rt_asm_wrapper`.
- Recovery stub after firmware fault fixup: `__efi_rt_asm_recover`.
- `efi_rt_stack_top` and tail call to `efi_handle_corrupted_x18`.

Dependencies:
- Used by EFI runtime code in `efi.c`.
- Respects AAPCS/x18 platform-register contract; conditionally restores shadow call stack state under `CONFIG_SHADOW_CALL_STACK`.

Integration role:
- Hardens firmware calls against bad stack usage and x18 clobbering, while giving exception fixup code a known recovery point.

Risks:
- Assumes EFI runtime services take at most 5 arguments; valid today, but the wrapper is tightly ABI-coupled.
- Recovery path depends on the stack-frame layout and recorded task SP in the EFI runtime stack footer.

Study notes:
- The `x18` corruption handling is the key arm64-specific hardening detail.
- Compare with `efi_runtime_fixup_exception()` in `efi.c` to understand the recover path.

## `sources/bpf-next/arch/arm64/kernel/efi.c`
Purpose: arm64 EFI runtime support: runtime-region mappings, runtime-call setup/teardown, firmware exception fixup, and EFI runtime stack allocation.

Important symbols/configuration:
- Mapping policy: `region_is_misaligned()`, `create_mapping_protection()`, `efi_create_mapping()`, `efi_set_mapping_permissions()`.
- Runtime-call context management: `arch_efi_call_virt_setup()`, `arch_efi_call_virt_teardown()`.
- Fault handling: `efi_runtime_fixup_exception()`, `efi_handle_corrupted_x18()`.
- Init: `arm64_efi_rt_init()`, `efi_rt_stack_top`.
- Small policy helper: `efi_poweroff_required()`.

Dependencies:
- EFI core (`efi_mm`, `efi_virtmap_load/unload`, flags).
- Arm64 MMU/page attribute helpers, BTI support (`system_supports_bti_kernel()`), FPSIMD wrappers, vmap stacks, migration control for kthreads.

Integration role:
- Bridges generic EFI runtime handling to arm64 page attributes, TTBR0/user access state, BTI, and exception recovery.

Risks:
- Misaligned runtime regions force weaker permissions and page mappings; `code_is_misaligned` is sticky across descriptors.
- Runtime exception fixup disables EFI runtime services globally after fault and rewrites the return path to the recovery stub.
- `arch_efi_call_virt_setup()` has a split path for migratable kthreads vs ordinary callers; both must preserve CPU affinity/MM context assumptions.

Study notes:
- Mapping creation and later permission tightening are separate phases.
- The setup/teardown path is mostly about temporary address-space and FP/SIMD ownership correctness around firmware code.

## `sources/bpf-next/arch/arm64/kernel/elfcore.c`
Purpose: extends ELF core dumps with arm64 MTE tag data for VMAs that have `VM_MTE`.

Important symbols/configuration:
- Iteration helper: `for_each_mte_vma`.
- Size/computation: `mte_vma_tag_dump_size()`, `elf_core_extra_phdrs()`, `elf_core_extra_data_size()`.
- Output: `elf_core_write_extra_phdrs()`, `elf_core_write_extra_data()`.
- Tag extraction: `mte_dump_tag_range()`.

Dependencies:
- Requires `system_supports_mte()` from cpufeature state and MTE helpers (`mte_allocate_tag_storage()`, `mte_save_page_tags()`, `page_mte_tagged()`).
- Hooks into generic coredump code via extra program headers of type `PT_AARCH64_MEMTAG_MTE`.

Integration role:
- Adds arm64-specific core-file sections so postmortem tools can reconstruct allocation tags alongside memory bytes.

Risks:
- Tag dumping skips zero-page equivalents and untagged pages by emitting zero-filled gaps; tooling must understand this.
- Depends on `dump_size` page alignment and uses one tag-storage buffer reused across pages.

Study notes:
- The file is conceptually simple: count MTE VMAs, emit extra phdrs, then dump per-page tag storage.

## `sources/bpf-next/arch/arm64/kernel/entry-common.c`
Purpose: C half of arm64 exception handling after low-level assembly saves registers. It manages irq/context tracking, user/kernel mode transitions, and ESR-based dispatch for EL0/EL1 sync/IRQ/FIQ/error paths.

Important symbols/configuration:
- Entry/exit state helpers: `arm64_enter_from_kernel_mode()`, `arm64_exit_to_kernel_mode()`, `arm64_enter_from_user_mode()`, `arm64_exit_to_user_mode()`.
- Debug/NMI helpers: `arm64_enter_el1_dbg()`, `arm64_exit_el1_dbg()`, `debug_exception_enter/exit()`.
- EL1 dispatchers: `el1h_64_sync_handler()`, `el1h_64_irq_handler()`, `el1h_64_fiq_handler()`, `el1h_64_error_handler()`.
- EL0 dispatchers: `el0t_64_sync_handler()` and compat `el0t_32_sync_handler()`.
- Syscall/FPSIMD boundary logic: `fpsimd_syscall_enter()`, `fpsimd_syscall_exit()`.
- Special handling: Cortex-A76 erratum 1463225 workaround, SDEI event entry.

Dependencies:
- Consumes low-level register frames from `entry.S`.
- Calls into many subsystem handlers: abort/undef/syscall/debug/FPSIMD/SVE/SME/BTI/GCS/MOPS/SDEI.
- Uses cpufeature-driven hooks like `system_supports_sve/sme`, speculative hardening, MTE, PAN.

Integration role:
- Main policy dispatcher between raw exception class (`ESR_ELx_EC`) and subsystem-specific handler functions, while preserving entry/exit invariants.

Risks:
- `noinstr` constraints are strict; regular instrumented code is unsafe before state helpers finish.
- Ordering matters around DAIF restore, preemption, debug entry, and user-mode exit prep.
- Syscall entry/exit has subtle SME/SVE lazy-state rules via `fpsimd_last_state.to_save`.

Study notes:
- Read alongside `entry.S`: assembly gets to `*_handler()`, this file classifies ESR and invokes real handlers.
- EL0 and EL1 flows deliberately differ for lockdep/RCU/debug semantics.

## `sources/bpf-next/arch/arm64/kernel/entry-fpsimd.S`
Purpose: assembly save/restore primitives for FPSIMD, SVE, and SME architectural state.

Important symbols/configuration:
- Base FPSIMD: `fpsimd_save_state`, `fpsimd_load_state`.
- SVE (`CONFIG_ARM64_SVE`): `sve_save_state`, `sve_load_state`, `sve_get_vl`, `sve_set_vq`, `sve_flush_live`.
- SME (`CONFIG_ARM64_SME`): `sme_get_vl`, `sme_set_vq`, `sme_save_state`, `sme_load_state`.

Dependencies:
- Macro-heavy implementation from `asm/fpsimdmacros.h`.
- Called by higher-level FPSIMD/SVE/SME management code, including syscall transition code in `entry-common.c`.

Integration role:
- These are the lowest-level ABI-preserving state movers used during context switch, signal handling, and lazy vector-state management.

Risks:
- Buffer format/layout is implicit in macros and callers; assembly and C structure definitions must stay aligned.
- `sve_flush_live()` assumes VQ already configured by caller.

Study notes:
- Very thin wrappers; most semantics live in macros and callers rather than this file itself.

## `sources/bpf-next/arch/arm64/kernel/entry-ftrace.S`
Purpose: arm64 assembly trampolines for function tracing, dynamic ftrace with args/direct calls, and function graph tracing.

Important symbols/configuration:
- Main dynamic ftrace entry: `ftrace_caller`.
- Direct-call support: `ftrace_caller_direct`, `ftrace_stub_direct_tramp`.
- Legacy/static tracing path: `_mcount`, alternate `ftrace_caller`, `ftrace_graph_caller`.
- Function graph return hook: `return_to_handler`.
- Config split: `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_FUNCTION_GRAPH_TRACER`.

Dependencies:
- Uses `struct ftrace_regs` layout offsets (`FREGS_*`), function-trace ops structures, and generic ftrace/graph callbacks.
- Must respect arm64 ABI and shadow call stack (`x18`) expectations.

Integration role:
- Converts compiler-inserted patch sites or `_mcount` calls into runtime tracing callbacks while preserving original register/stack semantics closely enough for tracing and backtraces.

Risks:
- Highly ABI-sensitive: callsite LR/PC/SP frame construction must match patch-site conventions exactly.
- Direct-call path intentionally bypasses full save/restore in the early fast path.
- Backtrace correctness is best-effort until synthetic frame records are established.

Study notes:
- There are effectively two implementations in one file: modern patchable-entry ftrace-with-args and older `_mcount`-style tracing.
- The comments are unusually valuable here; they explain calling convention assumptions better than the code alone.

## `sources/bpf-next/arch/arm64/kernel/entry.S`
Purpose: low-level arm64 exception vectors, exception entry/exit register save-restore, KPTI trampolines, context switch glue, IRQ-stack switching, and SDEI assembly entry paths.

Important symbols/configuration:
- Core macros: `kernel_ventry`, `kernel_entry`, `kernel_exit`, plus helpers for SSBD, MTE async faults, pointer auth, SW PAN, pseudo-NMI PMR save/restore.
- Vector tables: `vectors`, trampoline vectors `tramp_vectors`, EL1 hardening vectors `__bp_harden_el1_vectors`.
- Per-exception stubs generated by `entry_handler`.
- Return paths: `ret_to_kernel`, `ret_to_user`.
- Context switch: `cpu_switch_to`, `ret_from_fork`, `call_on_irq_stack`.
- Optional SDEI assembly machinery under `CONFIG_ARM_SDE_INTERFACE`.

Dependencies:
- Calls C handlers in `entry-common.c`.
- Uses alternatives/static patching extensively for mitigations and optional features: KPTI, PAN, MTE, SSBD, BTI/BHB, pseudo-NMI, pointer auth, Qualcomm/Cavium errata.
- Depends on layout constants from `asm-offsets.h` and task/thread metadata.

Integration role:
- This is the architectural boundary between hardware exceptions and the C kernel. It establishes `pt_regs`, sanitizes architectural state, manages privilege/address-space transitions, and returns with `eret`.

Risks:
- Extremely ordering-sensitive: many steps must occur before any normal C code or after the final memory access.
- Macro-generated code hides complexity; small changes can affect all vector slots or overflow slot size constraints (`.org ... + 128`).
- KPTI/trampoline, SW PAN, pointer-auth key install, and MTE handling all interleave on user entry/exit.
- Stack overflow path (`__bad_stack`) and overflow stack assumptions are critical to post-corruption survivability.

Study notes:
- Read in three passes: vector slot generation (`kernel_ventry`), register frame construction (`kernel_entry/exit`), then special subsystems (KPTI trampolines, `cpu_switch_to`, SDEI).
- Pair with `entry-common.c`; assembly handles mechanics, C handles policy/dispatch.
