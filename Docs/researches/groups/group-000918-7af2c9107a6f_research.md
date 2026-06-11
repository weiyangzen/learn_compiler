## `sources/bpf-next/arch/x86/include/asm/topology.h`
Purpose: x86 CPU/NUMA topology interface layer for scheduler, NUMA, APIC, PCI-root, and frequency-capacity code. It exposes logical/physical package/core/die identifiers via `cpu_data(cpu).topo.*`, topology domain enums (`TOPO_SMT_DOMAIN` through `TOPO_PKG_DOMAIN`), and system-wide sizing in `struct x86_topology_system x86_topo_system`.

Important symbols/configuration: `CONFIG_NUMA` gates CPU-to-node and node-to-cpumask mappings; `CONFIG_SMP` adds sibling/core/cluster/die cpumasks and SMT helpers; `CONFIG_X86_LOCAL_APIC` enables `topology_get_logical_id`; `CONFIG_SCHED_MC_PRIO` adds Intel ITMT priority hooks; `CONFIG_SMP && CONFIG_X86_64` adds hybrid/frequency capacity scaling state via static key `arch_scale_freq_key` and per-CPU `arch_freq_scale`. Many non-enabled paths compile to trivial stubs returning `0`, `1`, or `false`.

Dependencies/integration: depends on `linux/numa.h`, `linux/cpumask.h`, `asm/percpu.h`, `asm-generic/topology.h`, local APIC and scheduler infrastructure. This header is an ABI-like contract between architecture discovery code and generic scheduling/NUMA consumers.

Risks/study notes: lots of behavior is config-sensitive, so call sites must tolerate stubbed results on UP/non-NUMA builds. `topology_get_domain_shift()` treats SMT specially by returning `0`, while other domains index `dom_shifts[dom - 1]`; that offset convention is easy to misuse. The public macros are thin wrappers over `cpu_data()` fields, so field layout and initialization order matter.

## `sources/bpf-next/arch/x86/include/asm/trace/fpu.h`
Purpose: defines x86 FPU tracepoints around save/activation/deactivation/xstate validation events. It uses one `DECLARE_EVENT_CLASS(x86_fpu, ...)` and several `DEFINE_EVENT(...)` instances to avoid repeating payload layout.

Important symbols/configuration: payload includes `struct fpu *`, `load_fpu`, `xfeatures`, and `xcomp_bv`. `TP_fast_assign` only reads XSAVE header fields when `boot_cpu_has(X86_FEATURE_OSXSAVE)` is true.

Dependencies/integration: depends on Linux tracepoint infrastructure and on `struct fpu` / fpstate layout being available at inclusion sites. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` are set for trace code generation, then `trace/define_trace.h` is included outside the include guard as required by the tracepoint pattern.

Risks/study notes: `xfeatures` and `xcomp_bv` are not assigned in the non-OSXSAVE path here, so correctness relies on tracepoint codegen/usage expectations rather than explicit zeroing in this snippet. The trace payload directly references `fpu->fpstate->regs.xsave.header`, so any fpstate layout change is trace-ABI relevant.

## `sources/bpf-next/arch/x86/include/asm/trace/hyperv.h`
Purpose: defines x86 Hyper-V tracepoints for TLB flushes, nested guest mapping flushes, and IPI sends. It is a tracing-only observability surface, not control logic.

Important symbols/configuration: guarded by `IS_ENABLED(CONFIG_HYPERV)`. Events include `hyperv_mmu_flush_tlb_multi`, `hyperv_nested_flush_guest_mapping`, `hyperv_nested_flush_guest_mapping_range`, `hyperv_send_ipi_mask`, and `hyperv_send_ipi_one`.

Dependencies/integration: uses `cpumask_weight(cpus)`, `struct flush_tlb_info`, and Hyper-V MMU/IPI call sites elsewhere. The generated trace system is named `hyperv`.

Risks/study notes: this header captures counts and address ranges, not full cpumasks or per-address details, so it is intentionally summary-level. As with all trace headers, include-path macros and the out-of-guard `define_trace.h` inclusion are build-critical.

## `sources/bpf-next/arch/x86/include/asm/trace/irq_vectors.h`
Purpose: tracepoints for x86 local APIC interrupt-vector entry/exit and vector management lifecycle. It covers runtime interrupt handlers and vector allocation/configuration bookkeeping.

Important symbols/configuration: `CONFIG_X86_LOCAL_APIC` gates the entire body; `DEFINE_IRQ_VECTOR_EVENT(name)` generates paired `name_entry`/`name_exit` events from event class `x86_irq_vector`. Additional config gates cover `CONFIG_IRQ_WORK`, `CONFIG_SMP`, `CONFIG_X86_MCE_THRESHOLD`, `CONFIG_X86_MCE_AMD`, and `CONFIG_X86_THERMAL_VECTOR`. There are also management events such as `vector_config`, `vector_update`, `vector_clear`, `vector_alloc`, `vector_activate`, `vector_deactivate`, `vector_teardown`, and `vector_free_moved`.

Dependencies/integration: depends on tracepoint infrastructure plus APIC/IRQ vector allocator call sites. `TRACE_EVENT_PERF_PERM(irq_work_exit, ...)` explicitly blocks perf sampling of `irq_work_exit` to avoid recursive irq-work/perf loops.

Risks/study notes: this is heavily macro-generated, so symbol expansion order matters. Several allocation events normalize return values (`ret < 0` zeroes vector, `ret > 0` coerces ret to 0), which is easy to miss when interpreting traces. `TRACE_INCLUDE_PATH` is `.` here, unlike the trace subdirectory headers above.

## `sources/bpf-next/arch/x86/include/asm/trace_clock.h`
Purpose: registers an x86-specific trace clock backed by TSC when available.

Important symbols/configuration: under `CONFIG_X86_TSC`, declares `trace_clock_x86_tsc()` and adds one entry to `ARCH_TRACE_CLOCKS` with name `"x86-tsc"` and `.in_ns = 0`. Without TSC support, `ARCH_TRACE_CLOCKS` is empty.

Dependencies/integration: plugs into generic tracing clock registration tables. This is architecture-specific tracing configuration, not a standalone API.

Risks/study notes: `.in_ns = 0` signals raw-cycle semantics rather than nanoseconds, so consumers must not assume time-unit normalization. Availability is entirely compile-time gated.

## `sources/bpf-next/arch/x86/include/asm/trap_pf.h`
Purpose: defines the x86 page-fault error-code bit meanings in a single enum.

Important symbols/configuration: `enum x86_pf_error_code` names hardware-defined bits such as `X86_PF_PROT`, `X86_PF_WRITE`, `X86_PF_USER`, `X86_PF_INSTR`, `X86_PF_PK`, `X86_PF_SHSTK`, `X86_PF_SGX`, and `X86_PF_RMP`, all expressed with `BIT()`.

Dependencies/integration: used by trap handling, fault decoding, and any code that interprets x86 page-fault error codes.

Risks/study notes: this is effectively ABI/hardware-contract material; bit values must exactly match architecture definitions. High bits like `15` and `31` are easy to overlook if code assumes a compact low-bit mask.

## `sources/bpf-next/arch/x86/include/asm/trapnr.h`
Purpose: enumerates event-type codes used by FRED/VMX/SVM and the canonical x86 trap numbers.

Important symbols/configuration: `EVENT_TYPE_*` constants map virtualization/entry encodings; `X86_TRAP_*` constants assign exception vector numbers such as `DE`, `DB`, `NMI`, `GP`, `PF`, `VE`, `CP`, `VC`, and `IRET`.

Dependencies/integration: consumed by low-level entry/trap code, virtualization code, and debugging/reporting paths.

Risks/study notes: these constants are hard architectural definitions and should be treated as stable ABI. Comments distinguish subtly different software vs hardware exception classes, which matters for virtualization/event injection code.

## `sources/bpf-next/arch/x86/include/asm/traps.h`
Purpose: common x86 trap-handling declarations and a few inline helpers around exception state, debug traps, and IRQ-flag restoration.

Important symbols/configuration: on `CONFIG_X86_64`, declares entry/repair helpers like `sync_regs()`, `fixup_bad_iret()`, and `vc_switch_off_ist()`. `get_si_code()` maps debug register state to `TRAP_TRACE`, `TRAP_HWBKPT`, or `TRAP_BRKPT`. `CONFIG_X86_F00F_BUG` adds `handle_invalid_op`; `CONFIG_VMAP_STACK` adds `handle_stack_overflow`.

Dependencies/integration: depends on `pt_regs`, debug register bits (`DR_STEP`, `DR_TRAP*`), signal trap codes, page-fault bits, and local IRQ helpers. It is a front-door header for arch trap code and signal/reporting glue.

Risks/study notes: `cond_local_irq_enable/disable()` only act if saved `EFLAGS.IF` was set, so callers must pass the correct trap frame. Many declarations are `noinstr`/`notrace`, signaling that instrumentation would be unsafe in these paths.

## `sources/bpf-next/arch/x86/include/asm/tsc.h`
Purpose: x86 Time Stamp Counter access and lifecycle declarations. It provides the low-level `rdtsc()` and `rdtsc_ordered()` inline readers plus calibration/stability interfaces.

Important symbols/configuration: `rdtsc()` is unordered except for compiler placement; `rdtsc_ordered()` uses `ALTERNATIVE_2` to prefer `rdtscp`, fall back to `lfence; rdtsc`, else raw `rdtsc`. `get_cycles()` returns 0 if TSC is unavailable. `CONFIG_X86_TSC` gates TSC-adjust verification helpers and `tsc_async_resets`.

Dependencies/integration: depends on asm register-packing helpers, CPU feature checks, and MSR/processor headers. This header is foundational for sched clock, tracing clocks, delay/calibration, and any cycle-based timing.

Risks/study notes: the ordered/unordered distinction is critical; misuse can produce non-monotonic observations across CPUs. `rdtsc_ordered()` clobbers `ecx` because `rdtscp` writes `TSC_AUX`, which inline-asm users must preserve. Stability helpers are only declared here; call sites need to handle compile-time stubs.

## `sources/bpf-next/arch/x86/include/asm/uaccess.h`
Purpose: top-level x86 user-memory access API, combining SMAP enable/disable, access checking, instrumented scalar get/put helpers, unsafe fast paths, and atomic user cmpxchg helpers.

Important symbols/configuration: chooses `uaccess_32.h` or `uaccess_64.h`; defines `get_user`, `__get_user`, `put_user`, `__put_user`, `user_access_begin/end`, `arch_unsafe_get_user`, `arch_unsafe_put_user`, `unsafe_try_cmpxchg_user`, `unsafe_copy_to_user`, and nofault kernel accessors. Large parts are split on `CONFIG_CC_HAS_ASM_GOTO_OUTPUT`, `CONFIG_CC_HAS_ASM_GOTO_TIED_OUTPUT`, and `CONFIG_X86_32`. SMAP control uses `stac()/clac()` and `barrier_nospec()`.

Dependencies/integration: depends on exception-table macros, SMAP, TLB flush types, KASAN, instrumentation hooks, and compiler/asm feature support. This is a core boundary header between kernel and user address spaces.

Risks/study notes: nearly every macro encodes subtle calling-convention or fault-recovery behavior; incorrect use can silently drop access checks or mis-handle faults. The inline asm relies on architecture-specific register constraints and exception fixups, so compiler support macros materially change emitted code. `unsafe_*` helpers are only safe inside validated `user_access_begin/end` regions.

## `sources/bpf-next/arch/x86/include/asm/uaccess_32.h`
Purpose: 32-bit backing implementations for bulk user copies and clear-user operations.

Important symbols/configuration: declares `__copy_user_ll`, `__copy_from_user_ll_nocache_nozero`, and wraps them as `raw_copy_to_user()` / `raw_copy_from_user()`. Also declares `copy_from_user_inatomic_nontemporal`, `clear_user`, and `__clear_user`.

Dependencies/integration: included by `uaccess.h` on `CONFIG_X86_32`; uses page and asm primitives but leaves implementations elsewhere.

Risks/study notes: this file is intentionally thin; semantics largely depend on the declared low-level routines. The distinction between regular and nocache/nozero copy helpers suggests performance and fault-handling nuances outside this header.

## `sources/bpf-next/arch/x86/include/asm/uaccess_64.h`
Purpose: 64-bit backing for user-address validation, bulk user copies, nontemporal copy paths, optional address-tag masking, and clear-user.

Important symbols/configuration: `USER_PTR_MAX` and `valid_user_address()` define the top user address; `CONFIG_ADDRESS_MASKING` adds `untagged_addr()` and remote variants. `__access_ok()` has a small-constant fast path. `copy_user_generic()` uses `rep movsb` or `rep_movs_alternative` based on `X86_FEATURE_FSRM`; `__clear_user()` similarly selects `rep stosb` vs `rep_stos_alternative` via `X86_FEATURE_FSRS`.

Dependencies/integration: depends on alternatives patching, per-CPU state (`tlbstate_untag_mask`), runtime constants, KASAN, and SMAP. This header is the 64-bit data-plane behind the generic uaccess macros.

Risks/study notes: address-tag support is architecture-specific and easy to misunderstand; some paths tolerate tagged pointers, others explicitly mask them. `masked_user_access_begin()` avoids fencing by clamping the pointer, which is a different safety model than ordinary `access_ok()`. Copy helpers return remaining bytes, not copied bytes.

## `sources/bpf-next/arch/x86/include/asm/umip.h`
Purpose: minimal interface for UMIP exception fixup.

Important symbols/configuration: if `CONFIG_X86_UMIP` is enabled, `fixup_umip_exception(struct pt_regs *regs)` is declared; otherwise an inline stub returns `false`.

Dependencies/integration: depends only on `pt_regs`. Intended for trap/exception paths that may emulate or repair UMIP-triggered faults.

Risks/study notes: callers must handle the stubbed-out `false` path. This header conveys capability presence more than behavior.

## `sources/bpf-next/arch/x86/include/asm/unaccepted_memory.h`
Purpose: platform-specific memory acceptance helpers for confidential-guest environments.

Important symbols/configuration: `arch_accept_memory(start, end)` branches on `X86_FEATURE_TDX_GUEST` and `CC_ATTR_GUEST_SEV_SNP`, calling `tdx_accept_memory()` or `snp_accept_memory()`, else panicking. `efi_get_unaccepted_table()` returns the EFI unaccepted-memory table via `__va()` unless `efi.unaccepted` is invalid.

Dependencies/integration: depends on EFI, TDX, SEV-SNP, CPU feature detection, and confidential-computing platform attributes. This participates in early memory bring-up for guest memory that must be explicitly accepted.

Risks/study notes: the fallback is `panic()`, so unsupported platforms are fatal rather than silent no-ops. Address conversion of EFI table pointers uses direct virtual mapping assumptions visible only through `__va()` here.

## `sources/bpf-next/arch/x86/include/asm/unistd.h`
Purpose: x86 syscall-number and legacy syscall-capability aggregation header.

Important symbols/configuration: selects 32-bit vs 64-bit/x32/ia32 syscall tables with `CONFIG_X86_32`. Exposes `NR_syscalls`, `IA32_NR_syscalls`, and `X32_NR_syscalls` where relevant. A large set of `__ARCH_WANT_*` macros advertises legacy syscall support expectations to generic syscall code.

Dependencies/integration: depends on UAPI syscall number headers plus arch-specific generated syscall lists. It is build/configuration glue rather than runtime logic.

Risks/study notes: these macros affect syscall table composition and compat handling, so changes are ABI-sensitive. The 64-bit branch still includes compat IA32 and x32 syscall spaces, which is important when studying mixed-ABI support.

## `sources/bpf-next/arch/x86/include/asm/unwind.h`
Purpose: core x86 kernel stack-unwinding state and interfaces for ORC, frame-pointer, or minimal unwinders.

Important symbols/configuration: `struct unwind_state` is config-shaped: ORC stores `sp/bp/ip/regs`, frame-pointer mode stores `bp/orig_sp/next_bp`, and the fallback stores just `sp`. Public helpers include `unwind_start()`, `unwind_next_frame()`, `unwind_get_return_address()`, `unwind_get_entry_regs()`, and ORC module init hooks. `READ_ONCE_TASK_STACK` suppresses KASAN checks when reading another task’s stack.

Dependencies/integration: depends on scheduler task structs, ftrace graph tracing, rethook, ptrace/stacktrace types, and unwind backend configuration. This is the central contract between unwind backends and stack consumers.

Risks/study notes: return addresses may be rewritten by both ftrace graph and rethook, so `unwind_recover_ret_addr()` is required for truthful backtraces. Cross-CPU stack reads are explicitly treated as racy enough to bypass normal KASAN checking. `unwind_done()` is keyed on `STACK_TYPE_UNKNOWN`, not a separate boolean.

## `sources/bpf-next/arch/x86/include/asm/unwind_hints.h`
Purpose: defines ORC/objtool unwind hints for assembly and limited C use.

Important symbols/configuration: assembler macros include `UNWIND_HINT_END_OF_STACK`, `UNWIND_HINT_ENTRY`, `UNWIND_HINT_REGS`, `UNWIND_HINT_IRET_REGS`, `UNWIND_HINT_FUNC`, `UNWIND_HINT_SAVE`, and `UNWIND_HINT_RESTORE`. `UNWIND_HINT_REGS` maps specific base registers (`%rsp`, `%rbp`, `%rdi`, `%rdx`, `%r10`) to ORC register encodings and chooses full vs partial register-frame types.

Dependencies/integration: depends on `linux/objtool.h` and `orc_types.h`. Used by handwritten assembly so objtool/ORC can reconstruct stacks correctly.

Risks/study notes: unsupported base registers trigger assembler errors, so hint macros encode a strict ABI between entry assembly and the ORC unwinder. The `extra==0` path mutates `sp_offset` by `16*8`, a non-obvious convention worth tracing when reading entry code.

## `sources/bpf-next/arch/x86/include/asm/unwind_user.h`
Purpose: user-space stack-unwind helpers and initial frame templates for x86.

Important symbols/configuration: under `CONFIG_UNWIND_USER`, `unwind_user_word_size()` returns `0` for VM86, else `8` or `4` based on `user_64bit_mode(regs)`. Under `CONFIG_HAVE_UNWIND_USER_FP`, `ARCH_INIT_USER_FP_FRAME` and `ARCH_INIT_USER_FP_ENTRY_FRAME` provide frame-layout initializers, and `unwind_user_at_function_start()` delegates to `is_uprobe_at_func_entry()`.

Dependencies/integration: depends on `pt_regs` and uprobe support. It is a bridge between generic user unwinding and x86-specific calling/frame conventions.

Risks/study notes: VM86 is explicitly unsupported for unwinding. The macro initializers are layout-sensitive and effectively part of the unwind ABI for frame-pointer-based user unwinding.

## `sources/bpf-next/arch/x86/include/asm/uprobes.h`
Purpose: x86 architecture definitions for uprobes instruction decoding, execute-out-of-line (XOL), and per-task saved probe state.

Important symbols/configuration: defines `uprobe_opcode_t`, instruction size limits (`MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`), software-breakpoint opcode `0xcc`, and optimization flags. `struct arch_uprobe` stores original/ixol bytes plus variant-specific decode metadata for branches, default-parameter fixups, and push instructions. `struct arch_uprobe_task` stores saved scratch/trap state.

Dependencies/integration: depends on notifier types and probe execution code elsewhere. `is_uprobe_at_func_entry()` is declared when `CONFIG_UPROBES` and stubbed otherwise.

Risks/study notes: `struct arch_uprobe` is compact and union-heavy, so consumers must respect the active decode mode. The breakpoint encoding and instruction-length fields are architecture ABI facts for probe patching.

## `sources/bpf-next/arch/x86/include/asm/user.h`
Purpose: top-level exported user/core-dump register-state structures for x86, including extended xstate layout.

Important symbols/configuration: includes `user_32.h` or `user_64.h` for classic `struct user`, then defines `user_ymmh_regs`, `user_xstate_header`, and `user_xstateregs`. Comments describe how the structure matches XSAVE memory layout and how userspace should size it via `cpuid.(0xd,0).ebx`.

Dependencies/integration: used by ptrace, core dumps, and debuggers consuming `NT_X86_XSTATE`. It depends on architecture-specific register-layout headers and xstate hardware conventions.

Risks/study notes: this is highly ABI-sensitive; field order and size must match externally documented ptrace/core-note formats. The comments explicitly make userspace responsible for updating `header.xfeatures` when modifying state.

## `sources/bpf-next/arch/x86/include/asm/user32.h`
Purpose: IA32-compatible ptrace/core-dump data structures, likely for compat handling on x86 systems that need 32-bit user ABI representations.

Important symbols/configuration: defines `user_i387_ia32_struct`, `user32_fxsr_struct`, `user_regs_struct32`, and top-level `struct user32`. Field widths are explicitly `u32`/`int`/`unsigned short` shaped for 32-bit external layout.

Dependencies/integration: this is pure data-layout definition, consumed by ptrace/core-dump compat code.

Risks/study notes: structure packing and exact field order are ABI-critical. There are naming/layout differences versus `user_32.h`, so study which paths use `user32.h` versus the native 32-bit `struct user`.

## `sources/bpf-next/arch/x86/include/asm/user_32.h`
Purpose: native 32-bit `struct user` / FPU / register layouts used for ptrace and traditional core dumps.

Important symbols/configuration: defines `user_i387_struct`, `user_fxsr_struct`, `user_regs_struct`, and `struct user`. Extensive comments explain the historical core-file layout assumptions used by gdb and the meaning of the dumped segments.

Dependencies/integration: included through `asm/user.h` on `CONFIG_X86_32`. This is exported-format data, not kernel-internal execution logic.

Risks/study notes: comments make clear this is a legacy/stable external contract. `struct user_regs_struct` intentionally matches the old user-mode `pt_regs` layout rather than current internal kernel register layouts.

## `sources/bpf-next/arch/x86/include/asm/user_64.h`
Purpose: native 64-bit user/core-dump register and FPU layout definitions.

Important symbols/configuration: defines 64-bit `user_i387_struct`, `user_regs_struct`, and top-level `struct user`, including extra `error_code` and `fault_address` fields in the 64-bit `struct user`. The FPU struct matches AMD’s 64-bit FXSAVE-format interpretation.

Dependencies/integration: included through `asm/user.h` on non-32-bit builds. Consumed by ptrace, coredumps, and debugging tools.

Risks/study notes: again ABI-sensitive; any layout drift would break tooling. Segment/base register ordering is explicit and not interchangeable with internal `pt_regs` layout.

## `sources/bpf-next/arch/x86/include/asm/uv/bios.h`
Purpose: firmware interface definitions for SGI/HPE UV systems, including BIOS command IDs, system-table formats, topology objects, and wrapper function declarations.

Important symbols/configuration: `enum uv_bios_cmd` identifies BIOS calls; `struct uv_systab` describes the EFI runtime callback table and typed subentries; `uv_gam_parameters`, `uv_gam_range_entry`, `uv_arch_type_entry`, `uv_bios_hub_info`, and `uv_bios_port_info` model firmware-discovered topology. Numerous wrapper prototypes expose BIOS services such as serial-number info, frequency base, heap/object enumeration, topology retrieval, and VGA targeting.

Dependencies/integration: depends on EFI, RTC, errno values, sysfs kobject exposure, and UV platform code. `uv_systab` and `__efi_uv_runtime_lock` show this is tightly tied to EFI runtime services.

Risks/study notes: firmware table versions (`UV_SYSTAB_VERSION_*`) and entry typing are compatibility-critical. `struct uv_systab` uses a variadic EFI callback pointer and a flexible entry array, so offset interpretation must be exact.

## `sources/bpf-next/arch/x86/include/asm/uv/uv.h`
Purpose: top-level UV platform presence/type helpers.

Important symbols/configuration: defines `enum uv_system_type { UV_NONE, UV_LEGACY_APIC, UV_X2APIC }`. Under `CONFIG_X86_UV`, exposes `uv_systab_phys`, `get_uv_system_type()`, `is_early_uv_system()`, `is_uv_system()`, `is_uv_hubbed()`, and init hooks; otherwise provides stubs.

Dependencies/integration: depends on EFI for early-system-table detection. This header is the feature gate other UV code can cheaply include.

Risks/study notes: the helper `uv(int uvtype)` returns a bitmask and treats `0` as “any”, so it is a utility convention rather than a pure predicate. Non-UV builds compile away the entire platform.

## `sources/bpf-next/arch/x86/include/asm/uv/uv_geo.h`
Purpose: UV hardware geolocation/type layout definitions.

Important symbols/configuration: defines fixed-size `union geoid_u` and per-type substructures (`geo_node_s`, `geo_cpu_s`, `geo_mem_s`, etc.), plus constants like `GEO_TYPE_*` and `GEO_MAX_LEN`. Inline helpers `geo_rack()`, `geo_slot()`, and `geo_blade()` extract human-meaningful placement values.

Dependencies/integration: standalone data-layout header used by UV topology/location code.

Risks/study notes: `GEOID_SIZE` and union padding make this layout external-format sensitive. `geo_blade()` derives blade as `blade * 2 + slot`, a convention worth preserving when correlating with other UV numbering schemes.

## `sources/bpf-next/arch/x86/include/asm/uv/uv_hub.h`
Purpose: main SGI/HPE UV hub architecture header: address translation, per-hub/per-CPU topology state, MMR accessors, blade/pnode/socket conversions, and NMI support structures.

Important symbols/configuration: only active on `CONFIG_X86_64`. Key data structures are `struct uv_hub_info_s`, `struct uv_cpu_info_s`, `struct uv_gam_range_s`, `union uvh_apicid`, `struct uv_hub_nmi_s`, and `struct uv_cpu_nmi_s`. It defines UV generation tests (`is_uv2_hub()`, `is_uv4a_hub()`, etc.), address-conversion helpers (`uv_soc_phys_ram_to_gpa`, `uv_gpa_to_soc_phys_ram`, `uv_gpa_to_pnode`), MMR accessors for local/global 32/64-bit spaces, and numerous blade/node/cpu mapping helpers.

Dependencies/integration: depends on NUMA, percpu, IO/MMIO, IRQ vectors, IO APIC, UV BIOS data, and UV MMR definitions. This header is central to the UV platform’s runtime memory/topology/MMR model.

Risks/study notes: many helpers assume correctly initialized per-hub tables and will `BUG()` if a GAM range lookup fails. Address translation differs depending on `m_val`, remap settings, and hub generation, so reading these helpers carefully is necessary before reasoning about UV physical/global address semantics. The amount of inline platform logic here means subtle field corruption would have wide blast radius.

## `sources/bpf-next/arch/x86/include/asm/uv/uv_irq.h`
Purpose: UV-specific IRQ routing definitions and setup/teardown declarations.

Important symbols/configuration: defines `struct uv_IO_APIC_route_entry` bitfields matching a route entry layout and an affinity selector enum (`UV_AFFINITY_ALL`, `UV_AFFINITY_NODE`, `UV_AFFINITY_CPU`). Declares `uv_setup_irq()` and `uv_teardown_irq()`.

Dependencies/integration: ties UV platform code to IO-APIC style interrupt routing and UV interrupt management code elsewhere.

Risks/study notes: bitfield layouts are notoriously ABI/compiler-sensitive, though this kind of hardware-facing definition is common in kernel arch code. The comment suggests this struct exists only until/unless a generic equivalent is used.
