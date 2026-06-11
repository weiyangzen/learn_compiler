## `sources/bpf-next/arch/riscv/kernel/bugs.c`
- Purpose: tracks and exposes the RISC-V `ghostwrite` vulnerability state, and applies the only visible mitigation here by disabling the T-Head vector vendor extension before alternatives patching.
- Important symbols: `ghostwrite_state`, `ghostwrite_set_vulnerable()`, `ghostwrite_enable_mitigation()`, `ghostwrite_get_state()`, `cpu_show_ghostwrite()`.
- Dependencies: `CONFIG_RISCV_ISA_XTHEADVECTOR`, `cpu_mitigations_off()`, `disable_xtheadvector()`, sysfs CPU vulnerability reporting via `cpu_show_*`.
- Integration role: `cpufeature.c` calls `ghostwrite_enable_mitigation()` immediately after extension detection so later alternative patch decisions see the mitigated state.
- Risks: mitigation is timing-sensitive; comments say it must run after extension probing but before boot-time alternative patching. If called too late, alternatives may already assume `xtheadvector` is usable.
- Study notes: state defaults to zero-valued `UNAFFECTED`; output collapses unknown states to `Vulnerable`.

## `sources/bpf-next/arch/riscv/kernel/cacheinfo.c`
- Purpose: arch-side cache topology helpers for sysfs/cacheinfo, with DT and ACPI population paths plus optional vendor-private attribute groups.
- Important symbols: global `rv_cache_ops`, `riscv_set_cacheinfo_ops()`, `cache_get_priv_group()`, `get_cache_size()`, `get_cache_geometry()`, `populate_cache_leaves()`.
- Dependencies: generic cacheinfo core, `get_cpu_cacheinfo()`, device tree cache nodes, `acpi_get_cache_info()`, `init_of_cache_level()`.
- Integration role: fills `cpu_cacheinfo.info_list` and offers RISC-V-specific private attributes via vendor ops.
- Risks: `get_cacheinfo()` intentionally uses `raw_smp_processor_id()` and assumes homogeneous cache hierarchy per CPU UABI; comments note this is not generally valid for heterogeneous systems.
- Study notes: geometry packs `ways_of_associativity << 16 | coherency_line_size`; ACPI path trusts firmware-reported split levels and asserts bounds with `BUG_ON()`.

## `sources/bpf-next/arch/riscv/kernel/cfi.c`
- Purpose: decodes compiler-emitted CFI trap sequences at `ebreak` sites and reports kernel CFI failures with target/type metadata.
- Important symbols: `decode_cfi_insn()`, `handle_cfi_failure()`.
- Dependencies: `is_cfi_trap()`, `report_cfi_failure*()`, nofault instruction fetch helpers, RISC-V instruction decoders in `asm/insn.h`.
- Integration role: trap handling can call `handle_cfi_failure()` to distinguish intentional CFI traps from generic `ebreak`.
- Risks: tightly coupled to Clang’s emitted instruction sequence; if compiler lowering changes, decode can fail and fall back to `report_cfi_failure_noaddr()`.
- Study notes: expected type is recovered from the `beq` source register; indirect target is recovered from following `jalr`/`c.jalr`.

## `sources/bpf-next/arch/riscv/kernel/compat_signal.c`
- Purpose: 32-bit compat signal frame construction/restoration for RISC-V kernels handling compat tasks.
- Important symbols: `compat_sigcontext`, `compat_ucontext`, `compat_rt_sigframe`, `COMPAT_SYSCALL_DEFINE0(rt_sigreturn)`, `compat_setup_rt_frame()`, FP save/restore helpers.
- Dependencies: compat ABI structs, VDSO `rt_sigreturn`, altstack helpers, FPU state helpers, user copy/access APIs.
- Integration role: bridges generic signal delivery/return with the compat user ABI, including register marshalling and optional FP context save/restore.
- Risks: ABI layout is long-lived and extensibility-sensitive; comments explain padding placement. FP restore rejects nonzero reserved extension-state words, so future ABI extensions need coordinated updates.
- Study notes: handler always receives `siginfo` and `ucontext` regardless of `SA_SIGINFO`; `regs->ra` is pointed at compat VDSO `rt_sigreturn`.

## `sources/bpf-next/arch/riscv/kernel/compat_syscall_table.c`
- Purpose: builds the 32-bit compat syscall dispatch table and prototypes the compat syscall entry points.
- Important symbols: `compat_sys_call_table`, macro redefinitions around `__SYSCALL`, inclusion of `asm/syscall_table_32.h`.
- Dependencies: asm-generic syscall headers, RISC-V pt_regs-based syscall calling convention, compat syscall implementations.
- Integration role: provides indexed dispatch from compat syscall number to `__riscv_*` handlers.
- Risks: correctness depends on `syscall_table_32.h` entries matching the generated prototypes and table size `__NR_syscalls`.
- Study notes: all entries default to `__riscv_sys_ni_syscall` before the generated overrides.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/Makefile`
- Purpose: builds the 32-bit compat VDSO shared object, symbol export list, linker script, and generated offsets header.
- Important symbols/config: `compat_vdso-syms`, `COMPAT_CC_FLAGS`, `COMPAT_LD_FLAGS`, explicit ISA flag handling for toolchains lacking implicit `zicsr/zifencei`, `gen_compat_vdsosym`.
- Dependencies: host `CC/LD/NM/OBJCOPY`, shared VDSO assembly sources, helper script `gen_compat_vdso_offsets.sh`.
- Integration role: produces `compat_vdso.so`, stripped image, and `include/generated/compat_vdso-offsets.h` used by kernel code locating compat VDSO symbols.
- Risks: build is toolchain-sensitive; explicit ISA flags and disabled RISC-V attributes are workarounds for binutils/toolchain behavior.
- Study notes: only `rt_sigreturn`, `getcpu`, and `flush_icache` are exported as public compat VDSO symbols.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/compat_vdso.S`
- Purpose: compat wrapper selecting names/path for the 32-bit VDSO image while reusing common VDSO assembly.
- Important symbols: `vdso_start`, `vdso_end`, `__VDSO_PATH`.
- Dependencies: includes `../vdso/vdso.S`.
- Integration role: binds the generic VDSO embedding logic to the compat-specific `.so` artifact.
- Risks: almost all behavior lives in the included shared file, so local changes mainly affect naming/path resolution.
- Study notes: this is a thin indirection layer, not a standalone implementation.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/compat_vdso.lds.S`
- Purpose: compat wrapper around the common VDSO linker script.
- Important symbols/config: includes `../vdso/vdso.lds.S`.
- Dependencies: generic VDSO linker script logic.
- Integration role: lets the compat build reuse the standard section/export layout.
- Risks: compat-specific linker behavior must be expressed via preprocessor flags from the Makefile; this file itself contributes no policy.
- Study notes: `CPPFLAGS_compat_vdso.lds` defines `COMPAT_VDSO` in the Makefile, so the included script can branch on it.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/flush_icache.S`
- Purpose: compat wrapper reusing the common `flush_icache` VDSO implementation.
- Important symbols: inherited from included source.
- Dependencies: `../vdso/flush_icache.S`.
- Integration role: ensures the compat VDSO exports a 32-bit callable icache flush helper.
- Risks: ABI details are hidden in the shared implementation.
- Study notes: another zero-logic include shim.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/gen_compat_vdso_offsets.sh`
- Purpose: converts `nm` output from the compat VDSO debug image into C preprocessor `#define compat__vdso_*_offset` lines.
- Important symbols/config: sed pattern matching `__vdso_*`.
- Dependencies: `nm`, POSIX shell, stable symbol naming in the built `.so`.
- Integration role: generates offsets header consumed by kernel code that patches/maps compat VDSO symbols.
- Risks: parser is format-sensitive; unexpected `nm` output or symbol naming changes break generation.
- Study notes: leading zeros are normalized into hex constants with a `compat` prefix.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/getcpu.S`
- Purpose: compat wrapper reusing common VDSO `getcpu` implementation.
- Dependencies: `../vdso/getcpu.S`.
- Integration role: provides compat-userland `getcpu` without a syscall transition.
- Risks: behavior defined entirely in shared source.
- Study notes: include-only shim.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/note.S`
- Purpose: compat wrapper reusing common ELF note emission for the VDSO.
- Dependencies: `../vdso/note.S`.
- Integration role: contributes note metadata to the compat VDSO image.
- Risks: none local beyond include wiring.
- Study notes: include-only shim.

## `sources/bpf-next/arch/riscv/kernel/compat_vdso/rt_sigreturn.S`
- Purpose: compat wrapper reusing common VDSO `rt_sigreturn` trampoline implementation.
- Dependencies: `../vdso/rt_sigreturn.S`.
- Integration role: supplies the userspace return trampoline that `compat_signal.c` installs in `regs->ra`.
- Risks: ABI contract is strict; actual logic lives in shared source.
- Study notes: another include-only file.

## `sources/bpf-next/arch/riscv/kernel/copy-unaligned.S`
- Purpose: low-level unaligned copy primitives using either whole-register loads/stores or byte accesses in fixed 8-unit chunks.
- Important symbols: `__riscv_copy_words_unaligned`, `__riscv_copy_bytes_unaligned`.
- Dependencies: `SZREG`, `REG_L`, `REG_S`, standard calling convention.
- Integration role: optimized helper routines for code paths that must tolerate unaligned addresses and want predictable chunked copying.
- Risks: size is truncated down to a multiple of `8 * SZREG` or `8`, so callers must handle any tail bytes separately.
- Study notes: routines are straight-line unrolled loops; no overlap handling, so semantics are `memcpy`-like, not `memmove`.

## `sources/bpf-next/arch/riscv/kernel/copy-unaligned.h`
- Purpose: declarations for scalar and optional vectorized unaligned copy helpers.
- Important symbols/config: vector helper prototypes gated by `CONFIG_RISCV_PROBE_VECTOR_UNALIGNED_ACCESS`.
- Dependencies: `size_t`, optional vector implementations elsewhere.
- Integration role: shared interface for callers selecting scalar or vector probe/copy paths.
- Risks: header advertises vector entry points conditionally; callers must follow the same config gating.
- Study notes: only prototypes, no inline policy.

## `sources/bpf-next/arch/riscv/kernel/cpu-hotplug.c`
- Purpose: RISC-V CPU hotplug disable/offline/dead handling layered over `cpu_ops`.
- Important symbols: `cpu_has_hotplug()`, `__cpu_disable()`, `arch_cpuhp_cleanup_dead_cpu()`, `arch_cpu_idle_dead()`.
- Dependencies: `cpu_ops->cpu_stop/cpu_is_stopped`, topology/NUMA removal, IPI disable, IRQ migration, hotplug core.
- Integration role: architecture hooks used by generic CPU hotplug state machine.
- Risks: firmware stop verification is optional and advisory; cleanup warns but cannot recover if `cpu_is_stopped()` says the hart may still be running.
- Study notes: offlining marks CPU offline before firmware stop and migrates interrupts away.

## `sources/bpf-next/arch/riscv/kernel/cpu.c`
- Purpose: CPU/hart discovery, hartid validation, cached CPU ID registers, and `/proc/cpuinfo` rendering.
- Important symbols: hart lookup helpers, `riscv_get_marchid()`, `riscv_get_mvendorid()`, per-CPU `riscv_cpuinfo`, `cpuinfo_op`, `print_isa()`.
- Dependencies: DT/ACPI CPU enumeration, SBI or M-mode CSR access, ISA feature bitmaps from `cpufeature.c`, CPU hotplug callbacks.
- Integration role: centralizes physical hart mapping and user-visible CPU identity reporting.
- Risks: early DT validation supports both new `riscv,isa-base`/`riscv,isa-extensions` and deprecated `riscv,isa` via fallback flag; mixed firmware formats can fail boot-time validation.
- Study notes: `/proc/cpuinfo` prints both common-denominator `isa` and per-hart `hart isa`; vendor ISA extensions are appended with `print_vendor_isa()`.

## `sources/bpf-next/arch/riscv/kernel/cpu_ops.c`
- Purpose: selects the active CPU bringup/hotplug backend at boot.
- Important symbols: global `cpu_ops`, `cpu_set_ops()`, default `cpu_ops_spinwait`, optional `cpu_ops_sbi`.
- Dependencies: SBI extension probing for HSM, `CONFIG_RISCV_BOOT_SPINWAIT`.
- Integration role: one-time backend choice used by SMP and hotplug code.
- Risks: if HSM is unavailable, system falls back to spinwait semantics, which other files describe as less robust for discontiguous hart IDs.
- Study notes: `cpu_ops` is `__ro_after_init`, so backend selection is frozen after init.

## `sources/bpf-next/arch/riscv/kernel/cpu_ops_sbi.c`
- Purpose: SBI HSM-backed CPU start/stop/status implementation.
- Important symbols: `sbi_hsm_hart_start/stop/get_status`, `sbi_cpu_start()`, `sbi_cpu_stop()`, `sbi_cpu_is_stopped()`, `boot_data[NR_CPUS]`.
- Dependencies: SBI ecall interface, `secondary_start_sbi` entry, per-CPU hart mapping, `task_pt_regs()`.
- Integration role: used when `cpu_ops` selects the SBI backend for ordered secondary boot and CPU hotplug.
- Risks: boot data ordering relies on paired `smp_mb()` calls; wrong ordering would expose stale task/stack pointers to secondaries.
- Study notes: boot data is per logical CPU so parallel hotplug requests do not trample a single shared handoff area.

## `sources/bpf-next/arch/riscv/kernel/cpu_ops_spinwait.c`
- Purpose: legacy spinwait-based secondary CPU bringup backend.
- Important symbols: `__cpu_spinwait_stack_pointer[]`, `__cpu_spinwait_task_pointer[]`, `cpu_update_secondary_bootdata()`, `spinwait_cpu_start()`.
- Dependencies: boot protocol in `head.S`, hartid-to-cpu mapping.
- Integration role: main hart writes stack/task pointers into shared arrays; spinning secondaries poll them and continue boot.
- Risks: hartid is used as an array index; comments explicitly call out failure for discontiguous or large hart numbering and discourage this method for S-mode platforms.
- Study notes: no firmware call is needed; startup completion is entirely by shared-memory publication plus polling.

## `sources/bpf-next/arch/riscv/kernel/cpufeature.c`
- Purpose: full ISA extension discovery, validation, dependency resolution, hwcap computation, vendor-extension aggregation, vector setup, and runtime alternative patch gating.
- Important symbols: global `elf_hwcap`, `riscv_isa` bitmap, per-CPU `hart_isa`, huge `riscv_isa_ext[]` descriptor table, `riscv_fill_hwcap()`, `riscv_resolve_isa()`, `riscv_cpufeature_patch_func()`.
- Dependencies: DT/ACPI ISA data, SBI vendor IDs, vector setup, user CFI config, T-Head vendor extension helpers, ghostwrite mitigation, text patching, alternative framework.
- Integration role: one of the core RISC-V bringup files; many subsystems consume its bitmaps/hwcaps, and it drives early mitigation and vector sizing.
- Risks: behavior is highly order-sensitive. Validation callbacks can defer on dependencies, DT fallback may widen accepted firmware formats, and the T-Head special case strips ambiguous `v` exposure based on vendor/arch IDs. Alternative patching must happen after final feature state is settled.
- Study notes: common ISA across harts is intersected into `riscv_isa` and `elf_hwcap`; per-hart extras stay in `hart_isa`. `ghostwrite_enable_mitigation()` is intentionally called immediately after ext-list parsing so `xtheadvector` can be disabled before alternatives.

## `sources/bpf-next/arch/riscv/kernel/crash_dump.c`
- Purpose: reads old kernel memory pages for crash dump extraction.
- Important symbols: `copy_oldmem_page()`.
- Dependencies: `memremap()/memunmap()`, `copy_to_iter()`, PFN-to-phys translation.
- Integration role: crash dump and `/proc/vmcore` style readers use this to copy physical pages from the old kernel image.
- Risks: maps one page at a time and trusts caller-provided `offset/csize`; no explicit bound check beyond the page-sized remap.
- Study notes: returns copied byte count, not necessarily requested size.

## `sources/bpf-next/arch/riscv/kernel/crash_save_regs.S`
- Purpose: saves all GPRs plus key trap CSRs into a `pt_regs` image for crash handling.
- Important symbols: `riscv_crash_save_regs`.
- Dependencies: `pt_regs` offsets, CSR names.
- Integration role: used during panic/crash dump flow to snapshot the crashing CPU context.
- Risks: `PT_EPC` is set from `auipc t2,0`, i.e. current code location, not a trapped exception PC from hardware state.
- Study notes: saves `CSR_STATUS`, `CSR_TVAL`, and `CSR_CAUSE` explicitly after GPR spill.

## `sources/bpf-next/arch/riscv/kernel/efi-header.S`
- Purpose: macro that emits the PE/COFF EFI application header in the kernel image.
- Important symbols/config: `__EFI_PE_HEADER`, section table entries for `.text` and `.data`, `IMAGE_FILE_MACHINE_RISCV{32,64}` selection.
- Dependencies: linker-defined size symbols, PE constants, `CONFIG_64BIT`, Clang-specific size symbol handling.
- Integration role: included from `head.S` when `CONFIG_EFI` is enabled to make the kernel directly bootable as an EFI application.
- Risks: layout is ABI-sensitive; comments and symbol arithmetic imply tight coupling to linker script variables and stub entry point placement.
- Study notes: code/data sizes differ slightly for Clang because of alternative symbol availability.

## `sources/bpf-next/arch/riscv/kernel/efi.c`
- Purpose: maps EFI runtime regions with appropriate R/W/X permissions and adjusts them based on EFI memory attributes.
- Important symbols: `efimem_to_pgprot_map()`, `efi_create_mapping()`, `efi_set_mapping_permissions()`.
- Dependencies: EFI memory map attributes, page table helpers, `apply_to_page_range()`.
- Integration role: RISC-V backend for generic EFI runtime mapping setup.
- Risks: maps one page at a time; permission fixing assumes mappings came from `efi_create_mapping()` and are therefore page-granular.
- Study notes: only `EFI_RUNTIME_SERVICES_CODE` can remain executable; non-runtime code and XP-marked regions lose execute permission.

## `sources/bpf-next/arch/riscv/kernel/entry.S`
- Purpose: main trap/interrupt entry, context save/restore, exception dispatch, syscall return path, IRQ-stack switching, and integer context switch assembly.
- Important symbols: `handle_exception`, `ret_from_exception`, `__switch_to`, `call_on_irq_stack`, `excp_vect_table`, `new_vmalloc_check`, shadow-stack save/restore macros.
- Dependencies: CSR trap state, `thread_info`/`pt_regs` layouts, alternative patching, vector preemption hooks, shadow call stack, bad-stack handler, trap C functions.
- Integration role: central low-level entry path for almost every asynchronous control transfer on RISC-V Linux.
- Risks: extremely stateful. Correctness depends on CSR_SCRATCH conventions, stack-pointer bookkeeping, `new_vmalloc` retry logic, reservation clearing before return, and optional vector/shadow-stack features. Small ordering bugs here are catastrophic.
- Study notes: the `new_vmalloc_check` fast path can resolve kernel page faults by observing a per-CPU pending bit, optionally doing `sfence.vma`, and `sret`-retrying without full trap processing.

## `sources/bpf-next/arch/riscv/kernel/fpu.S`
- Purpose: saves/restores full floating-point task state and provides indexed FP register get/set helpers used by misaligned emulation or debug paths.
- Important symbols: `__fstate_save`, `__fstate_restore`, `put_f32_reg/get_f32_reg`, `put_f64_reg/get_f64_reg`.
- Dependencies: task thread FPU offsets, `CSR_STATUS` `SR_FS`, FCSR access.
- Integration role: core FPU context switching and low-level register access support.
- Risks: helper jump-table logic depends on `.option norvc` to keep constant offsets; enabling compressed instructions would break indexed dispatch.
- Study notes: get/set helpers are only built under `CONFIG_RISCV_SCALAR_MISALIGNED`.

## `sources/bpf-next/arch/riscv/kernel/ftrace.c`
- Purpose: RISC-V dynamic ftrace backend for patching callsites, handling direct calls, function graph tracer integration, and call-ops mode.
- Important symbols: `ftrace_arch_code_modify_prepare/post_process`, `__ftrace_modify_call()`, `ftrace_make_call()`, `ftrace_make_nop()`, `ftrace_init_nop()`, `ftrace_update_ftrace_func()`, `prepare_ftrace_return()`.
- Dependencies: text patching, instruction encoders (`to_auipc_t0`, `to_jalr_t0`), icache flushing, stop-machine/generic ftrace core.
- Integration role: translates generic ftrace enable/disable/update requests into RISC-V instruction patching.
- Risks: patch validation checks only the expected AUIPC in some paths; long-range targets fall back to `FTRACE_ADDR`. Ordering of `ftrace_call_dest` update relies on `smp_wmb()` plus IPI sync.
- Study notes: callsite PC math differs when `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS` is enabled because literal ops pointers sit before the entry instructions.

## `sources/bpf-next/arch/riscv/kernel/head.S`
- Purpose: kernel image header, early boot entry for boot CPU and secondaries, MMU relocation, spinwait boot lottery, M-mode register/PMP reset, and early trap vector setup.
- Important symbols: `_start`, `_start_kernel`, `relocate_enable_mmu`, `secondary_start_sbi`, `.Lsecondary_start_common`, `.Lsetup_trap_vector`, `reset_regs`.
- Dependencies: boot protocol constants, EFI PE header macro, page table setup, SBI, shadow call stack, optional built-in DTB, vector/FPU CSR state.
- Integration role: first executed architecture code after firmware transfers control.
- Risks: heavily config-dependent and sequencing-critical. Boot paths diverge for EFI, M-mode, MMU, SBI, SMP, and spinwait. Secondary handoff consumes boot data published by CPU ops.
- Study notes: spinwait boot uses a hart lottery and shared stack/task arrays; both boot and secondary paths may attempt SBI FWFT shadow-stack enable and disable user CFI BCFI on failure.

## `sources/bpf-next/arch/riscv/kernel/head.h`
- Purpose: small interface for early boot code shared with C sources.
- Important symbols: `hart_lottery`, `setup_vm()`, optional spinwait boot arrays.
- Dependencies: `CONFIG_RISCV_BOOT_SPINWAIT`.
- Integration role: bridges `head.S` and C helpers such as VM setup and spinwait data publication.
- Risks: none local.
- Study notes: the declared arrays are indexed by hartid in spinwait mode, matching the warning in `cpu_ops_spinwait.c`.

## `sources/bpf-next/arch/riscv/kernel/hibernate-asm.S`
- Purpose: low-level resume/restore assembly for hibernation image restoration.
- Important symbols: `__hibernate_cpu_resume`, `hibernate_restore_image`, `hibernate_core_restore_code`.
- Dependencies: saved SATP values, page-copy macro, suspend context restore helpers, exported globals from `hibernate.c`.
- Integration role: executes from safe memory while original image pages are being copied back over the live kernel.
- Risks: self-relocation assumptions are strict; restore code must run from a page that will not be overwritten mid-copy.
- Study notes: restore flow switches to temporary page tables, copies each page from the PBE list, then jumps to `__hibernate_cpu_resume()` to restore CPU state.

## `sources/bpf-next/arch/riscv/kernel/hibernate.c`
- Purpose: high-level RISC-V hibernation suspend/resume support, including header save/restore, temporary page-table construction, and relocated restore-code setup.
- Important symbols: `sleep_cpu`, `resume_pg_dir`, `hibernate_cpu_context`, `resume_hdr`, `arch_hibernation_header_save/restore()`, `swsusp_arch_suspend()`, `swsusp_arch_resume()`.
- Dependencies: suspend core, CPU bringup/freezing, SATP/CSR save helpers, safe-page allocator, page table walking helpers, cache/TLB flushing.
- Integration role: arch backend for swsusp/hibernate on RISC-V.
- Risks: restores require same-kernel build identity via `uts_version`, same known hart, and a carefully crafted executable/writable temporary linear map. Temporary mapping code walks multiple page-table levels manually; mistakes here would break resume or corrupt memory.
- Study notes: the header stores `hartid`, `saved_satp`, and `__hibernate_cpu_resume` address. Resume maps the entire linear region writable+executable, then separately ensures the final resume function remains mapped across SATP switch.

## `sources/bpf-next/arch/riscv/kernel/image-vars.h`
- Purpose: linker-script aliases exposing selected kernel symbols to the EFI stub namespace.
- Important symbols: `__efistub__start`, `__efistub__start_kernel`, `__efistub__end`, `__efistub__edata`, `__efistub___init_text_end`, optional `__efistub_sysfb_primary_display`.
- Dependencies: included only from linker script context under `CONFIG_EFI`.
- Integration role: lets the EFI stub access position-independent-safe kernel/stub symbols without colliding with kernel namespace.
- Risks: comments warn only data or position-independent-safe text symbols should be aliased.
- Study notes: this is pure linker metadata, not C/assembly code flow.

## `sources/bpf-next/arch/riscv/kernel/irq.c`
- Purpose: IRQ controller node accessors, optional per-CPU IRQ/shadow-call stacks, and IRQ subsystem initialization.
- Important symbols: `riscv_set_intc_hwnode_fn()`, `riscv_get_hart_index()`, `irq_shadow_call_stack_ptr`, `irq_stack_ptr`, `init_IRQ()`, `do_softirq_own_stack()`.
- Dependencies: OF/fwnode APIs, SCS, IRQ stack allocators, IRQ chip init, SBI IPI init.
- Integration role: sets up per-CPU interrupt execution context and starts the interrupt-controller stack.
- Risks: hart-index interpretation depends on optional DT property `riscv,hart-indexes`; absent property falls back to logical index, which may be wrong if firmware intended different routing IDs.
- Study notes: with `CONFIG_VMAP_STACK`, IRQ stacks are separately vmalloc’d; otherwise they are static per-CPU arrays.

## `sources/bpf-next/arch/riscv/kernel/jump_label.c`
- Purpose: architecture backend for static keys/jump labels by patching a 4-byte `nop` into a `jal` or back.
- Important symbols: `arch_jump_label_transform_queue()`, `arch_jump_label_transform_apply()`, `RISCV_INSN_JAL`.
- Dependencies: text patching, icache flush, early boot IRQ state.
- Integration role: generic jump-label core queues/apply calls into these routines to enable or disable branch patch sites.
- Risks: direct `jal` offset range is limited to ±524288 bytes; out-of-range sites trigger a warning and early return.
- Study notes: patching happens under `text_mutex` or with `riscv_patch_in_stop_machine` during early boot.

## `sources/bpf-next/arch/riscv/kernel/kernel_mode_fpu.c`
- Purpose: exported helpers for temporary in-kernel FPU usage.
- Important symbols: `kernel_fpu_begin()`, `kernel_fpu_end()`.
- Dependencies: preemption control, task FPU state save/restore, `CSR_SSTATUS` `SR_FS`.
- Integration role: allows subsystems to borrow FP registers without corrupting task state.
- Risks: caller pairing is mandatory; misuse can corrupt live FPU state or leave preemption disabled.
- Study notes: implementation is simple and conservative: always save current task state, set `SR_FS`, then restore on exit.

## `sources/bpf-next/arch/riscv/kernel/kernel_mode_vector.c`
- Purpose: exported helpers and bookkeeping for in-kernel vector-register usage, including preemptive vector-context nesting support.
- Important symbols: `get_cpu_vector_context()`, `put_cpu_vector_context()`, `kernel_vector_begin()`, `kernel_vector_end()`, preemptive helpers like `riscv_v_context_nesting_start/end()`.
- Dependencies: vector state save/restore helpers, task thread flags, softirq/preempt control, optional `CONFIG_RISCV_ISA_V_PREEMPTIVE`.
- Integration role: equivalent of kernel-mode SIMD borrowing for RISC-V vector state, with extra machinery to survive preemption/traps.
- Risks: flags and nesting depth are subtle. Preemptive mode has separate kernel/user vector ownership transfer and dirty/restore bits; mismatched begin/end or wrong interrupt context would be dangerous.
- Study notes: if preemptive support is unavailable, code falls back to exclusive CPU-context ownership plus full task vector save.

## `sources/bpf-next/arch/riscv/kernel/kexec_elf.c`
- Purpose: kexec_file loader for ELF-format kernels.
- Important symbols: `riscv_kexec_elf_load()`, `elf_find_pbase()`, `elf_kexec_load()`, `elf_kexec_ops`.
- Dependencies: generic ELF parsing, `arch_kexec_locate_mem_hole()`, `kexec_add_buffer()`, `load_extra_segments()`.
- Integration role: chooses placement for ELF load segments, copies them into the image, then adds initrd/cmdline/FDT extras.
- Risks: assumes lowest physical and virtual addresses can define a consistent relocation base; alignment is hardcoded to `PMD_SIZE` for current boot protocol.
- Study notes: `image->start` becomes entry virtual offset rebased onto the chosen physical base.

## `sources/bpf-next/arch/riscv/kernel/kexec_image.c`
- Purpose: kexec_file loader for raw RISC-V `Image` format.
- Important symbols: `image_probe()`, `image_load()`, `image_kexec_ops`.
- Dependencies: `struct riscv_image_header`, endianness helpers, `kexec_add_buffer()`, `load_extra_segments()`.
- Integration role: simpler alternative to ELF loader when the kernel is packaged as a bootable `Image`.
- Risks: header validation is intentionally minimal here: checks size, `magic2` for newer header versions, endianness, and `image_size`.
- Study notes: alignment uses the image header’s `text_offset`, matching boot protocol placement expectations.

## `sources/bpf-next/arch/riscv/kernel/kexec_relocate.S`
- Purpose: relocation trampoline for kexec and a simpler no-relocate path for crash kernels.
- Important symbols: `riscv_kexec_relocate`, `riscv_kexec_norelocate`, `riscv_kexec_relocate_size`.
- Dependencies: kexec indirection entry encoding bits, physical-address execution after SATP disable, `fence.i`.
- Integration role: copied into control memory and executed during `machine_kexec()` to copy pages and jump to the new kernel.
- Risks: hand-parses relocation entry tags in low bits and relies on physical execution after SATP changes; any mismatch with generic kimage entry encoding is fatal.
- Study notes: `riscv_kexec_relocate` sets `stvec` to the physical address of its main loop before disabling paging so control flow remains valid.

## `sources/bpf-next/arch/riscv/kernel/kgdb.c`
- Purpose: KGDB backend for breakpoint detection, software single-step emulation, GDB register marshalling, and exception integration.
- Important symbols: `get_step_address()`, `do_single_step()`, `undo_single_step()`, `dbg_reg_def[]`, `kgdb_arch_handle_exception()`, `kgdb_riscv_notify()`, `arch_kgdb_ops`.
- Dependencies: instruction decoder helpers, die notifier chain, nofault kernel memory access, icache flushing, generic KGDB core.
- Integration role: lets GDB debug the kernel on RISC-V despite lack of architectural single-step here by planting temporary breakpoints.
- Risks: step-address decoding is instruction-pattern-based and must handle compressed and standard branches/jumps precisely. Only kernel-mode traps are handled.
- Study notes: breakpoint instruction bytes depend on `CONFIG_RISCV_ISA_C`: compressed `c.ebreak` if available, otherwise 32-bit `ebreak`.

## `sources/bpf-next/arch/riscv/kernel/machine_kexec.c`
- Purpose: machine-side kexec preparation, shutdown, crash shutdown, and final transfer to the new kernel.
- Important symbols: `machine_kexec_prepare()`, `machine_shutdown()`, `machine_crash_shutdown()`, `machine_kexec()`.
- Dependencies: FDT validation, relocation stub symbols, SMP stop helpers, icache flush, executable control page setup.
- Integration role: final bridge between loaded `kimage` and actual reboot into the next kernel.
- Risks: non-crash kexec depends on relocation code fitting inside one control page and being made executable; crash path skips relocation and jumps directly.
- Study notes: preparation scans image segments to find the DTB by `fdt_check_header()` and caches its physical address in `image->arch.fdt_addr`.

## `sources/bpf-next/arch/riscv/kernel/machine_kexec_file.c`
- Purpose: shared helpers for kexec_file loaders, crash dump ELF header generation, purgatory relocations, and extra segment loading.
- Important symbols: `kexec_file_loaders[]`, `arch_kexec_apply_relocations_add()`, `load_extra_segments()`, crash-only `prepare_elf_headers()` and `setup_kdump_cmdline()`.
- Dependencies: ELF relocation types, purgatory symbol patching, device-tree setup, crash memory walkers, generic kexec buffer allocation.
- Integration role: common backend used by both ELF and raw Image file loaders.
- Risks: relocation application is architecture-specific and incomplete by design; unsupported relocation types fail the load. Immediate encoding macros must exactly match RISC-V relocation semantics.
- Study notes: for crash kernels, it prepends `elfcorehdr=<addr>` to the command line and excludes the crashkernel range from generated ELF headers.

## `sources/bpf-next/arch/riscv/kernel/mcount-dyn.S`
- Purpose: dynamic ftrace call trampoline implementation, including full `ftrace_regs` save/restore and optional direct-call fast path.
- Important symbols: `ftrace_caller`, `ftrace_call`, optional `ftrace_caller_direct`, `ftrace_stub_direct_tramp`, stack layout macros.
- Dependencies: dynamic ftrace ABI, `FREGS_*` offsets, optional CALL_OPS and direct-call configs.
- Integration role: actual runtime target of patched ftrace callsites.
- Risks: stack/register layout must stay in sync with `struct ftrace_regs`; CALL_OPS mode depends on literals stored before the callsite and precise `t0` semantics.
- Study notes: in non-CALL_OPS mode the selected tracing function is loaded from `ftrace_call_dest`.

## `sources/bpf-next/arch/riscv/kernel/mcount.S`
- Purpose: static ftrace `_mcount` stubs and function graph return trampoline when dynamic ftrace is not in use.
- Important symbols: `ftrace_stub`, `_mcount`, `return_to_handler`, optional `ftrace_stub_graph`.
- Dependencies: generic ftrace globals, frame-pointer conventions, `prepare_ftrace_return()`.
- Integration role: compiler-inserted function tracing entry point for non-dynamic configurations and function graph return interception.
- Risks: function graph logic assumes frame-pointer based return-address discovery; comments note psABI complications for varargs and explain the fallback test.
- Study notes: under `CONFIG_DYNAMIC_FTRACE`, `_mcount` is aliased to `ftrace_stub`.

## `sources/bpf-next/arch/riscv/kernel/module-sections.c`
- Purpose: pre-sizes and manages module `.plt`, `.got`, and `.got.plt` sections for relocations requiring veneers/indirection.
- Important symbols: `module_emit_got_entry()`, `module_emit_plt_entry()`, `module_frob_arch_sections()`.
- Dependencies: module loader arch section metadata, relocation sorting, emitted PLT/GOT entry constructors from elsewhere.
- Integration role: prepares module memory layout before relocation application in `module.c`.
- Risks: logic depends on sorted relocation copies so duplicate PLT/GOT needs become adjacent. Missing `.plt/.got/.got.plt` sections abort module load.
- Study notes: section sizes reserve one extra entry; duplicates are deduplicated by comparing `(type, symbol, addend)`.

## `sources/bpf-next/arch/riscv/kernel/module.c`
- Purpose: applies RISC-V ELF relocations to kernel modules, supports relocation accumulation cases, optional PLT/GOT generation, and final alternatives patching.
- Important symbols: many `apply_r_riscv_*_rela()` handlers, `reloc_handlers[]`, `apply_relocate_add()`, `module_finalize()`.
- Dependencies: ELF relocation semantics, optional `CONFIG_MODULE_SECTIONS`, hash table/list helpers, module alternatives.
- Integration role: core architecture-specific module linker/relocator.
- Risks: this is another correctness-critical file. PC-relative HI20/LO12 pairing logic scans relocation sections to find the matching HI20 entry; wrong pairing breaks codegen. TLS and dynamic-linking relocations are explicitly unsupported and fail.
- Study notes: ADD/SUB/SET/ULEB128 relocations may be accumulated per target location in a temporary hash table so overflow can be checked before final store.

## `sources/bpf-next/arch/riscv/kernel/paravirt.c`
- Purpose: paravirtual steal-time support via SBI STA shared-memory interface.
- Important symbols: `steal_acc`, early param `no-steal-acc`, per-CPU `steal_time`, `pv_time_cpu_online()`, `pv_time_steal_clock()`, `pv_time_init()`.
- Dependencies: SBI v2.0+ STA extension, cpuhotplug state registration, static calls/keys, per-CPU shared memory.
- Integration role: installs a paravirt steal-clock provider and optional rq accounting enablement.
- Risks: shared-memory reading relies on a sequence counter protocol; stale or odd sequence values trigger retry loops. If the SBI shmem setup fails on online/offline, accounting is unavailable.
- Study notes: `pv_time_init()` enables `paravirt_steal_enabled` unconditionally when STA is present, and `paravirt_steal_rq_enabled` unless booted with `no-steal-acc`.

## `sources/bpf-next/arch/riscv/kernel/patch.c`
- Purpose: low-level text patching primitives for kernel/core/module text, including fixmap-based writable mappings and stop-machine coordination.
- Important symbols: `patch_insn_write()`, `patch_text_nosync()`, `patch_text()`, `patch_text_set_nosync()`, `riscv_patch_in_stop_machine`.
- Dependencies: fixmap, vmalloc-to-page for strict module RWX, icache flushing, stop_machine, `text_mutex`.
- Integration role: shared backend used by ftrace, jump labels, kprobes, alternatives, and other runtime text modifiers.
- Risks: only two pages can be patched at once in the MMU path, so callers depend on chunking logic. Locking is subtle because stop-machine callers do not hold `text_mutex` in the executing context, hence the special flag.
- Study notes: waiting CPUs in `patch_text_cb()` spin until the writer completes, then locally flush icache to observe the patch.

## `sources/bpf-next/arch/riscv/kernel/perf_callchain.c`
- Purpose: perf callchain collection for user and kernel contexts.
- Important symbols: `perf_callchain_user()`, `perf_callchain_kernel()`, helper `fill_callchain()`.
- Dependencies: stack walkers `arch_stack_walk_user()` and `walk_stackframe()`, perf core.
- Integration role: feeds sampled PCs into perf when `PERF_SAMPLE_CALLCHAIN` is requested.
- Risks: user callchains require frame pointers in the program and C library; guest callchains are explicitly unsupported.
- Study notes: comments document the `perf record --call-graph fp` expectation on RISC-V.

## `sources/bpf-next/arch/riscv/kernel/perf_regs.c`
- Purpose: exposes pt_regs values to perf sample register capture.
- Important symbols: `perf_reg_value()`, `perf_reg_validate()`, `perf_reg_abi()`, `perf_get_regs_user()`.
- Dependencies: perf register ABI enums, pt_regs layout.
- Integration role: architecture backend for `PERF_SAMPLE_REGS_USER`.
- Risks: only validates mask shape, not per-register availability beyond array bounds.
- Study notes: ABI is hardwired by XLEN: 64-bit kernels report `PERF_SAMPLE_REGS_ABI_64`, else 32.

## `sources/bpf-next/arch/riscv/kernel/pi/Makefile`
- Purpose: builds the position-independent early-boot helper objects used before the full kernel is relocated/initialized.
- Important symbols/config: PIE flags, LTO disablement, `--prefix-symbols=__pi_`, `.init.pi` section prefixing, copied-in libfdt/string/ctype sources.
- Dependencies: shared libfdt and lib helpers, objcopy-based symbol/section rewriting.
- Integration role: produces self-contained early helpers for DT parsing, command line extraction, KASLR seed retrieval, and SATP mode decisions.
- Risks: early code intentionally disables fortify, stack protector, unwind info, and exports; these objects must remain freestanding-safe.
- Study notes: all exported helpers are prefixed `__pi_` by objcopy rather than in source.

## `sources/bpf-next/arch/riscv/kernel/pi/archrandom_early.c`
- Purpose: early KASLR seed retrieval from the `zkr` entropy CSR path, before normal feature infrastructure is available.
- Important symbols: `get_kaslr_seed_zkr()`.
- Dependencies: early DT ISA-extension matching, `csr_seed_long()`, locally redefined macros to neuter unavailable infrastructure from `asm/archrandom.h`.
- Integration role: supplements DT `kaslr-seed` with hardware entropy if every CPU advertises `zkr`.
- Risks: intentionally lies to included helpers about feature plumbing; only the direct CSR path is usable here.
- Study notes: returns zero unless all enabled CPU nodes report `zkr` and the CSR read succeeds.

## `sources/bpf-next/arch/riscv/kernel/pi/cmdline_early.c`
- Purpose: extracts an early command line from `/chosen/bootargs` plus `CONFIG_CMDLINE`, and interprets options affecting paging mode or KASLR.
- Important symbols: `get_early_cmdline()`, `set_satp_mode_from_cmdline()`, `set_nokaslr_from_cmdline()`.
- Dependencies: libfdt, `CONFIG_CMDLINE_{FORCE,EXTEND}`, `SATP_MODE_*` constants.
- Integration role: lets very early boot code choose SATP mode or disable KASLR before the full kernel command line path exists.
- Risks: option parsing is string-substring based; `no4lvl`, `no5lvl`, and `nokaslr` are not tokenized.
- Study notes: `CONFIG_CMDLINE_FALLBACK` behavior is represented by appending built-in cmdline when DT bootargs are absent.

## `sources/bpf-next/arch/riscv/kernel/pi/fdt_early.c`
- Purpose: early DT parsing helpers for KASLR seed extraction, CPU ISA-extension presence checks, and MMU mode discovery.
- Important symbols: `get_kaslr_seed()`, `fdt_early_match_extension_isa()`, `set_satp_mode_from_fdt()`, `isa_string_contains()`.
- Dependencies: libfdt, simple DT node-name/status parsing, fallback parsing of deprecated `riscv,isa`.
- Integration role: used in the pre-init PIE phase where normal OF code is unavailable.
- Risks: string parsing is deliberately lightweight and only handles the visible ISA formatting rules here. It checks the first enabled CPU for `mmu-type`, not all CPUs.
- Study notes: `get_kaslr_seed()` zeroes the DT property in place after reading, preventing later accidental reuse.

## `sources/bpf-next/arch/riscv/kernel/pi/pi.h`
- Purpose: declarations for the prefixed early PIE helper functions.
- Important symbols: prototypes for KASLR seed, SATP mode, and ISA-matching helpers.
- Dependencies: none beyond basic types.
- Integration role: shared header for the `pi/` sources so functions can be referenced before objcopy prefixes them.
- Risks: comments note the declarations exist partly to satisfy LLVM warnings.
- Study notes: this header describes the pre-objcopy symbol names, not the final `__pi_*` names.

## `sources/bpf-next/arch/riscv/kernel/probes/Makefile`
- Purpose: builds kprobes/uprobes/rethook objects and strips ftrace instrumentation from sensitive probe files.
- Important symbols/config: object lists for `CONFIG_KPROBES`, `CONFIG_UPROBES`, `CONFIG_RETHOOK`, `CFLAGS_REMOVE_*`.
- Dependencies: probe subsystem configs.
- Integration role: wires the RISC-V probes implementation into the kernel build.
- Risks: files involved in probing/trampolines must avoid self-instrumentation; hence explicit `CC_FLAGS_FTRACE` removal.
- Study notes: `decode-insn.o` and `simulate-insn.o` are shared by kprobes and uprobes.

## `sources/bpf-next/arch/riscv/kernel/probes/decode-insn.c`
- Purpose: classifies probe target instructions as rejected, simulated, or slot-executable for kprobes.
- Important symbols: `riscv_probe_decode_insn()`.
- Dependencies: instruction classification macros from local headers, simulation handlers.
- Integration role: first-stage decoder used when preparing a kprobe.
- Risks: unsupported instruction classes are hard rejected; several compressed instructions are still marked rejected with TODO comments.
- Study notes: branches/jumps/`auipc` are simulated rather than executed from a copied slot.

## `sources/bpf-next/arch/riscv/kernel/probes/decode-insn.h`
- Purpose: interface for probe instruction decoding.
- Important symbols: `enum probe_insn`, `riscv_probe_decode_insn()`.
- Dependencies: `probe_opcode_t`, `arch_probe_insn`.
- Integration role: shared contract between kprobe prep and the decoder.
- Risks: none local.
- Study notes: `INSN_GOOD_NO_SLOT` means “supported, but simulate instead of executing in slot.”

## `sources/bpf-next/arch/riscv/kernel/probes/kprobes.c`
- Purpose: full kprobes backend: preparation, breakpoint planting/removal, single-step slot execution, simulation, reentry handling, and blacklist population.
- Important symbols: `arch_prepare_kprobe()`, `arch_arm_kprobe()`, `arch_disarm_kprobe()`, `kprobe_breakpoint_handler()`, `kprobe_single_step_handler()`, `kprobe_fault_handler()`.
- Dependencies: text patching, instruction-length helpers, kprobe slots, extable fixups, per-CPU current probe state.
- Integration role: architecture trap-time engine behind generic kprobes.
- Risks: local IRQ state is manipulated to avoid stepping into interrupt handlers between breakpoint return and out-of-line execution. Reentry states are subtle and unexpected recursive states lead to `BUG()`.
- Study notes: slot execution appends a 32-bit `BUG` instruction after the copied instruction to trap when single-step completes.

## `sources/bpf-next/arch/riscv/kernel/probes/rethook.c`
- Purpose: architecture adapter from generic rethook to RISC-V register state.
- Important symbols: `arch_rethook_trampoline_callback()`, `arch_rethook_prepare()`.
- Dependencies: generic `rethook_trampoline_handler()`, pt_regs frame/RA layout.
- Integration role: captures original return address/frame and redirects `ra` to the trampoline.
- Risks: frame tracking assumes `regs->s0` is the relevant frame pointer.
- Study notes: callback returns the address the trampoline should finally jump to.

## `sources/bpf-next/arch/riscv/kernel/probes/rethook.h`
- Purpose: declarations for the RISC-V rethook trampoline helpers.
- Important symbols: `arch_rethook_trampoline_callback()`, `arch_rethook_prepare()`.
- Dependencies: pt_regs/rethook types from includers.
- Integration role: shared interface between C and assembly trampoline pieces.
- Risks: none local.
- Study notes: minimal header.

## `sources/bpf-next/arch/riscv/kernel/probes/rethook_trampoline.S`
- Purpose: assembly trampoline entered on hooked function return, saving full integer register state, invoking the C callback, then resuming at the returned address.
- Important symbols: `arch_rethook_trampoline`, save/restore macros.
- Dependencies: `pt_regs` layout, callback symbol from `rethook.c`.
- Integration role: runtime control-transfer point installed into `regs->ra` by `arch_rethook_prepare()`.
- Risks: only `ra` is replaced after callback; all other registers are restored from the saved frame. Stack layout must match `pt_regs`.
- Study notes: this is effectively a synthetic trap frame built on the task stack for return-hook processing.
