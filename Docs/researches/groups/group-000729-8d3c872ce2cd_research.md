## `sources/bpf-next/arch/arm64/include/asm/pgtable-prot.h`
Purpose: arm64 page-protection and software PTE-bit definitions. Key symbols include software bits like `PTE_WRITE`/`PTE_DIRTY`/`PTE_SPECIAL`, default protection templates (`PROT_*`, `PAGE_*`), LPA2-sensitive `PTE_MAYBE_SHARED`/`PHYS_MASK_SHIFT`, realm-sharing via `PROT_NS_SHARED`, and PIE permission tables `PIE_E0`/`PIE_E1` built from `pte_pi_index()`. Integration: consumed by generic page-table code and `pgtable.h`; risks are the overloaded encodings (`PTE_WRITE == PTE_DBM`, present-invalid vs valid), runtime feature dependence (`arm64_use_ng_mappings`, `lpa2_is_enabled()`, BTI), and the need to keep PIE comments/table entries aligned with real bit encodings.

## `sources/bpf-next/arch/arm64/include/asm/pgtable-types.h`
Purpose: strong typedef layer for page-table values and protection values. It defines `pte_t`/`pmd_t`/`pud_t`/`p4d_t`/`pgd_t` plus `pgprot_t`, with accessor/wrapper macros like `pte_val()` and `__pte()`, and pulls in folded generic headers based on `CONFIG_PGTABLE_LEVELS`. Study note: this file is mostly ABI/layout glue; any level-count mismatch changes available types and folding behavior at compile time.

## `sources/bpf-next/arch/arm64/include/asm/pgtable.h`
Purpose: main arm64 page-table manipulation layer. Important areas are PTE barrier emission for walker/speculation safety, PA<->PTE conversion including 52-bit PA handling, PTE permission/dirty/young helpers, `POR_EL0` pkey access checks, cache/MTE tag sync on executable or tagged mappings, swap-entry encoding, runtime folding for upper levels, and the public PTE API with optional `CONFIG_ARM64_CONTPTE` contiguous-entry management. Integration: this is the arch contract used by core MM; risks are subtle ordering rules, preserving hardware dirty/AF state during atomic updates, correct handling of present-invalid encodings, and the intentional but tricky leakage of `PTE_CONT` through getters.

## `sources/bpf-next/arch/arm64/include/asm/pkeys.h`
Purpose: arm64 protection-key allocation and VMA extraction helpers. Key pieces are `ARCH_VM_PKEY_FLAGS`, `arch_max_pkey() == 8`, `vma_pkey()`, allocation-map macros over `mm->context.pkey_allocation_map`, and `mm_pkey_alloc()`/`mm_pkey_free()`. Integration: ties VMA flags and POE-backed runtime permission checks together; risk is that execute-only uses EPAN/PAN3 instead of a real pkey (`execute_only_pkey()` returns `-1`), so callers must not assume x86-like semantics.

## `sources/bpf-next/arch/arm64/include/asm/pointer_auth.h`
Purpose: pointer-authentication key storage and key-switch plumbing. It defines user/kernel PAC key structs, key init/install helpers, prctl-facing prototypes, and `ptrauth_enable()` which flips SCTLR bits for enabled key classes. Integration: embedded in `thread_struct` and used on context switch/exec/suspend paths; study note: `ptrauth_keys_init_user()` seeds `apia` too, but `ptrauth_keys_install_user()` only installs `APIB/APDA/APDB/APGA`, so the APIA path is worth tracing in implementation code.

## `sources/bpf-next/arch/arm64/include/asm/por.h`
Purpose: tiny helper layer for Permission Overlay Extension register decoding. `POR_EL0_INIT` seeds key 0 as `POE_RWX`, and `por_elx_allows_read/write/exec()` extract a 4-bit permission slot with `POR_ELx_PERM_GET()`. Integration: used by `pgtable.h` access-permission checks; risk is entirely in keeping pkey slot numbering consistent with PTE PO-index encoding.

## `sources/bpf-next/arch/arm64/include/asm/preempt.h`
Purpose: arm64 preemption-count and reschedule-bit accessors over `thread_info`. Important symbols are `PREEMPT_NEED_RESCHED`, `preempt_count()`, `__preempt_count_add/sub()`, `__preempt_count_dec_and_test()`, `should_resched()`, and the `CONFIG_PREEMPT[_DYNAMIC]` dispatch macros. Risk: this depends on the exact split layout of `thread_info.preempt_count` vs `thread_info.preempt.{count,need_resched}`, and uses non-atomic read/write pairs with comments explaining why the reload path matters.

## `sources/bpf-next/arch/arm64/include/asm/probes.h`
Purpose: minimal arch-specific probe instruction metadata. It defines `probes_handler_t`, `arch_probe_insn`, and, under `CONFIG_KPROBES`, `kprobe_opcode_t` plus `arch_specific_insn` with XOL state (`xol_insn`, `xol_restore`). Integration: consumed by kprobes/uprobe plumbing; risk is ABI correctness of the copied instruction format.

## `sources/bpf-next/arch/arm64/include/asm/proc-fns.h`
Purpose: declarations for the lowest-level CPU idle/suspend/resume routines. Exposes `cpu_do_idle()`, `cpu_do_suspend()`, and `cpu_do_resume()`. Integration: these are assembly-facing arch hooks used by power-management and CPU bring-up code.

## `sources/bpf-next/arch/arm64/include/asm/processor.h`
Purpose: core arm64 task/thread architecture state definitions. Major content includes user VA sizing macros, `thread_struct` with FPSIMD/SVE/SME/MTE/PAuth/GCS fields, vector-length helpers, hardened-usercopy whitelist calculation, TLS selection, `start_thread*()` register initialization, TTBR0/TTBR1 address classification, prefetch helpers, and prctl glue for SVE/SME/PAC/tagged addresses. Risks: `thread_struct` layout is security- and ABI-sensitive, `arch_thread_struct_whitelist()` assumes zero padding in `uw`, and `start_thread_common()` requires the final-frame metadata invariants to already hold.

## `sources/bpf-next/arch/arm64/include/asm/ptdump.h`
Purpose: page-table dump data structures and optional debugfs registration hooks. Key structs are `addr_marker`, `ptdump_info`, `ptdump_prot_bits`, `ptdump_pg_level`, and `ptdump_pg_state`; non-`CONFIG_PTDUMP` builds get inline no-op stubs. Integration: used by arm64 page-table walkers/debugging; risk is mostly compile-time feature gating and keeping bit-decoding tables consistent with actual PTE formats.

## `sources/bpf-next/arch/arm64/include/asm/ptrace.h`
Purpose: architectural register-state definitions and ptrace/register helpers. Important pieces are EL init `PSTATE` constants, AArch32 CPSR definitions and compat conversions, `struct pt_regs` layout (including `orig_x0`, `syscallno`, `pmr`, and stackframe metadata), mode/IRQ helpers, register accessors, return-value helpers, and frame/IP/LR utilities. Risk: `pt_regs` is ABI-critical for tracing, signals, unwinding, and syscall entry, and compat sign-extension rules are easy to miss.

## `sources/bpf-next/arch/arm64/include/asm/pvclock-abi.h`
Purpose: ABI definition for paravirtual stolen-time data. It provides packed `struct pvclock_vcpu_stolen_time` with fixed 64-byte size/alignment padding per ARM DEN0057A. Integration: shared guest/hypervisor memory contract; risk is layout drift.

## `sources/bpf-next/arch/arm64/include/asm/resctrl.h`
Purpose: thin arm64 wrapper for MPAM-backed resctrl support. It simply includes `<linux/arm_mpam.h>`. Study note: all behavior lives outside this header.

## `sources/bpf-next/arch/arm64/include/asm/rqspinlock.h`
Purpose: arm64 override for `res_smp_cond_load_acquire()` used by rqspinlock slow paths. It supplies timeout-aware polling helpers that avoid indefinite WFE sleep when event-stream wakeups are unavailable, then includes generic rqspinlock code. Risk: two distinct behaviors exist depending on `arch_timer_evtstrm_available()`, so latency/fairness analysis must include both paths.

## `sources/bpf-next/arch/arm64/include/asm/rsi.h`
Purpose: higher-level Realm Services Interface helpers and presence detection. Key symbols are static key `rsi_present`, `is_realm_world()`, `arm64_rsi_is_protected()`, and range-state helpers that convert memory to protected/shared with different destroyed-page policies. Integration: bridges generic arm64 code to Realm services; risk is the loop in `rsi_set_memory_range()` trusting `top` monotonicity and rejecting malformed firmware replies with `-EINVAL`.

## `sources/bpf-next/arch/arm64/include/asm/rsi_cmds.h`
Purpose: inline SMC wrappers for specific RSI calls. It defines `enum ripas`, version/config/state getters, `rsi_set_addr_range_state()`, and attestation-token init/continue helpers with explicit challenge-size validation. Integration: concrete call layer over `rsi_smc.h`; risk is ABI rigidity and the comment requirement that attestation init/continue run on the same CPU.

## `sources/bpf-next/arch/arm64/include/asm/rsi_smc.h`
Purpose: canonical RSI ABI constants and SMC function IDs. It defines version encoding, result codes, all major RSI FIDs, destroyed-page flags/accept codes, and the 4K-aligned `struct realm_config`. Integration: base protocol contract for Realm-aware code; study note: the comments here are effectively the binary interface spec and must match firmware exactly.

## `sources/bpf-next/arch/arm64/include/asm/runtime-const.h`
Purpose: runtime code-patching infrastructure for embedding pointers/immediates into instruction streams. It emits placeholder instructions into dedicated sections (`runtime_ptr_*`, `runtime_shift_*`), then patches them via `runtime_const_fixup()` and performs PoU cache maintenance. Risk: forbidden in modules, endian-sensitive, and tightly coupled to exact instruction encodings (`movz/movk`, `lsr`).

## `sources/bpf-next/arch/arm64/include/asm/rwonce.h`
Purpose: LTO-specific override of `READ_ONCE()` to preserve dependency ordering using RCpc acquire loads. It uses `ALTERNATIVE` to prefer `ldapr*` over `ldar*` when `ARM64_HAS_LDAPR`, handles 1/2/4/8-byte cases in asm, and falls back to volatile loads for others. Risk: only active for `CONFIG_LTO` non-assembler non-vDSO builds, so memory-order behavior differs materially across build modes.

## `sources/bpf-next/arch/arm64/include/asm/scs.h`
Purpose: shadow call stack support in both assembly and C. Assembly macros manage `x18` save/restore/current-load; C side provides dynamic enablement for patched PAC->SCS unwinding and exposes `__pi_scs_patch()`. Risk: behavior is highly config-dependent (`CONFIG_SHADOW_CALL_STACK`, `CONFIG_UNWIND_PATCH_PAC_INTO_SCS`) and tied to unwind metadata rewriting.

## `sources/bpf-next/arch/arm64/include/asm/sdei.h`
Purpose: Software Delegated Exception Interface entry definitions. It declares per-CPU active-event pointers, firmware entry trampolines, handler abort/dispatch routines, and entry-point selection by conduit (`HVC`/`SMC`). Integration: used by SDEI firmware callback paths; risk is that handler state spans assembly, pt_regs setup, and per-CPU event bookkeeping.

## `sources/bpf-next/arch/arm64/include/asm/seccomp.h`
Purpose: seccomp architecture metadata for native and compat syscall spaces. It maps compat read/write/exit/sigreturn syscall numbers and defines `SECCOMP_ARCH_*` constants for audit. Integration: seccomp filter ABI surface; risk is only cross-ABI syscall-number correctness.

## `sources/bpf-next/arch/arm64/include/asm/sections.h`
Purpose: arm64-specific linker section markers. It exposes numerous text/data boundaries for alternatives, idmap/hyp text, trampolines, hibernate code, init/exit text, and provides `entry_tramp_text_size()`. Integration: used by patching, unwind, KVM/hyp, and memory-protection setup.

## `sources/bpf-next/arch/arm64/include/asm/semihost.h`
Purpose: minimal semihosting UART output helper. `smh_putc()` issues `hlt 0xf000` with operation `3` and a pointer to the byte. Integration: early console/debug output; risk is only valid in environments that implement the semihost ABI.

## `sources/bpf-next/arch/arm64/include/asm/set_memory.h`
Purpose: declarations for arm64 page attribute mutation APIs. It covers direct-map capability queries, valid/invalid transitions, direct-map noflush helpers, presence checks, and encrypted/decrypted toggles. Integration: used by core memory-attribute changes; study note: semantics of “noflush” and direct-map validity must be paired with the actual implementation/TLB rules elsewhere.

## `sources/bpf-next/arch/arm64/include/asm/setup.h`
Purpose: boot/setup declarations and a parser for `rodata=` debug modes. `arch_parse_debug_rodata()` mutates `rodata_enabled`/`rodata_full` for `on`, `off`, and `noalias`; globals `__fdt_pointer` and `boot_args` are shared with head code. Risk: only those three strings are accepted, so callers should not expect generic boolean parsing.

## `sources/bpf-next/arch/arm64/include/asm/shmparam.h`
Purpose: shared-memory alignment constants. It defines `COMPAT_SHMLBA` as `4 * PAGE_SIZE` for compat IPC and otherwise defers to generic `SHMLBA`. Integration: user ABI detail for SysV SHM alignment.

## `sources/bpf-next/arch/arm64/include/asm/signal.h`
Purpose: arm64-specific signal-address untagging rule. `arch_untagged_si_addr()` preserves the full tagged address for watchpoint `SIGTRAP/TRAP_BRKPT` but strips tags otherwise via `untagged_addr()`. Risk: this deliberately diverges by signal type for ABI compatibility.

## `sources/bpf-next/arch/arm64/include/asm/signal32.h`
Purpose: compat signal-frame ABI definitions and setup hooks. It defines `compat_sigcontext`, `compat_ucontext`, and compat signal-frame wrappers, plus frame-setup prototypes or `-ENOSYS` stubs when compat is off. Integration: 32-bit user ABI surface; risk is strict layout/alignment compatibility.

## `sources/bpf-next/arch/arm64/include/asm/simd.h`
Purpose: kernel-mode SIMD usability checks and scoped acquisition helpers. `may_use_simd()` gates on finalized CPU capabilities, FPSIMD support, and non-hardirq/non-NMI context; `DEFINE_LOCK_GUARD_1` and `scoped_ksimd()` wrap `kernel_neon_begin/end`. Risk: the positive result is explicitly only transient until the next preemption/softirq boundary.

## `sources/bpf-next/arch/arm64/include/asm/smp.h`
Purpose: SMP bring-up/shutdown and IPI definitions. It defines CPU boot-status/stuck-reason encodings, logical-map storage, IPI message types, secondary CPU entry data, wakeup hooks, die/park helpers, and stop/crash APIs. Risks: `secondary_data.status` encodes multiple meanings in one field, and `update_cpu_boot_status()` relies on a trailing `dsb(ishst)` for visibility.

## `sources/bpf-next/arch/arm64/include/asm/smp_plat.h`
Purpose: SMP platform helper data around MPIDR hashing and logical-index lookup. It exposes `struct mpidr_hash`, `mpidr_hash_size()`, and `get_logical_index()` as a linear search over `cpu_logical_map()`. Study note: lookup is simple but O(nr_cpu_ids), so large-system scalability depends on other indexing structures outside this header.

## `sources/bpf-next/arch/arm64/include/asm/sparsemem.h`
Purpose: sparsemem sizing policy for arm64. It derives `MAX_PHYSMEM_BITS` from runtime physical-address masking and fixes `SECTION_SIZE_BITS` per base page size to keep vmemmap and hugepage assumptions valid. Risk: comments make clear the section-size values are build constraints, not tunables.

## `sources/bpf-next/arch/arm64/include/asm/spectre.h`
Purpose: arch interface for Spectre/Meltdown mitigations. It defines mitigation-state enums, hypervisor-vector selection, per-CPU `bp_hardening_data`, inline branch-predictor hardening dispatch, and a large set of mitigation query/patch prototypes. Risk: enum order is coupled to `__bp_harden_hyp_vecs`, and alternative-capability gating means behavior can change after boot-time feature finalization.

## `sources/bpf-next/arch/arm64/include/asm/spinlock.h`
Purpose: arch spinlock wrapper selection. It includes qspinlock/qrwlock backends, defines `smp_mb__after_spinlock()`, and hardcodes `vcpu_is_preempted()` to `false`. Study note: the comment ties this stub to `osq_lock()` assumptions, so changing it has nonlocal consequences.

## `sources/bpf-next/arch/arm64/include/asm/spinlock_types.h`
Purpose: type-only include wrapper for qspinlock/qrwlock raw types. It errors on direct inclusion outside the expected include chain. Integration: protects include hygiene more than runtime behavior.

## `sources/bpf-next/arch/arm64/include/asm/stack_pointer.h`
Purpose: expose the current stack pointer to C as `current_stack_pointer`. Integration: low-level stack/unwind helpers depend on this register variable binding.

## `sources/bpf-next/arch/arm64/include/asm/stackprotector.h`
Purpose: boot-time stack-canary setup combined with pointer-auth enablement. `boot_init_stack_canary()` seeds `current->stack_canary`, maybe updates global `__stack_chk_guard`, then initializes/switches/enables kernel PAC. Risk: the comment is strict that it must only run from no-return, always-inlined paths.

## `sources/bpf-next/arch/arm64/include/asm/stacktrace.h`
Purpose: arm64 stack classification helpers and backtrace entry point. It provides `stackinfo_get_*()`/`on_*_stack()` helpers for task, IRQ, overflow, optional SDEI, and EFI stacks, plus per-CPU stack pointers. Integration: layered above the common unwind code; risk is that correctness depends on per-CPU stack-base bookkeeping being initialized and current.

## `sources/bpf-next/arch/arm64/include/asm/stacktrace/common.h`
Purpose: generic arm64 unwinder state machine. It defines `stack_info`, `unwind_state`, stack-membership tests, destructive stack-consumption rules, and `unwind_next_frame_record()` which validates alignment, stack residency, and reads the next `{fp,lr}` pair. Risk: once a stack is “consumed” it is intentionally hidden from future transitions, so the unwinder only supports monotonic nesting.

## `sources/bpf-next/arch/arm64/include/asm/stacktrace/frame.h`
Purpose: frame-record and frame-metadata format definition. It reserves meta types, defines `FRAME_META_TYPE_FINAL` and `FRAME_META_TYPE_PT_REGS`, and provides `struct frame_record` / `struct frame_record_meta`. Integration: shared contract between assembly entry code, `pt_regs`, and unwinder logic.

## `sources/bpf-next/arch/arm64/include/asm/stacktrace/nvhe.h`
Purpose: KVM nVHE hypervisor unwind support. It provides `kvm_nvhe_unwind_init()` and, for non-protected nVHE builds, declares per-CPU HYP overflow/stacktrace state and `kvm_nvhe_dump_backtrace()`. Risk: host-side unwinding is only possible when HYP memory is host-accessible; protected mode must dump via shared buffers elsewhere.

## `sources/bpf-next/arch/arm64/include/asm/stage2_pgtable.h`
Purpose: stage-2/KVM page-table sizing helpers. It encodes the “IPA bits minus 4” rule due to entry-level table concatenation, derives `kvm_stage2_levels()`, and defines `kvm_mmu_cache_min_pages()` as `levels - 1` because the entry level is preallocated. Risk: these formulas are architectural assumptions; breaking them mis-sizes stage-2 allocators.

## `sources/bpf-next/arch/arm64/include/asm/stat.h`
Purpose: compat-only arm64 `stat64` ABI layout. It defines the struct fields, padding, and `STAT64_HAS_BROKEN_ST_INO`. Integration: used by 32-bit compat syscalls; risk is exact userspace ABI compatibility.

## `sources/bpf-next/arch/arm64/include/asm/static_call.h`
Purpose: arm64 static-call trampoline code generation. The trampolines live in `.static_call.text`, start with BTI C, load the target from `.rodata`, and branch via `x16`; null/ret0 variants point at `__static_call_return0`. Risk: this is part of runtime patching/call ABI and depends on code/data section layout.

## `sources/bpf-next/arch/arm64/include/asm/string.h`
Purpose: arch string/memory routine declarations and sanitizer-specific remapping. It advertises optimized implementations for string/mem primitives, with KASAN-dependent macro replacement to non-instrumented `__mem*` functions and `__NO_FORTIFY` suppression. Risk: instrumented vs non-instrumented builds can silently change which implementation a caller gets.

## `sources/bpf-next/arch/arm64/include/asm/suspend.h`
Purpose: CPU suspend/hibernate state-layout contract. It defines `cpu_suspend_ctx`, `sleep_stack_data`, and declarations for suspend/resume/hibernation entry points. Risk: comments explicitly require the layout to stay synchronized with `mm/proc.S`, and the stack-allocated state must outlive the low-level suspend entry.

## `sources/bpf-next/arch/arm64/include/asm/sync_bitops.h`
Purpose: always-SMP-safe bitops aliases. It maps `sync_*bit` and `arch_sync_cmpxchg` to the SMP-capable implementations even on UP kernels, mainly for Xen/external concurrency cases. Integration: semantic wrapper only; risk is assuming plain `_set_bit` safety on UP where this header says not to.

## `sources/bpf-next/arch/arm64/include/asm/syscall.h`
Purpose: pt_regs-based syscall introspection/mutation helpers. It exposes syscall tables, get/set/rollback APIs, compat-aware return/error handling, argument extraction/injection, and audit-arch selection. Risk: `syscall_set_nr(..., -1)` must synthesize `-ENOSYS` immediately or the old `x0` argument would leak as the return value.

## `sources/bpf-next/arch/arm64/include/asm/syscall_wrapper.h`
Purpose: arm64 `SYSCALL_DEFINE*`/compat wrapper expansion. It maps `pt_regs` register slots to typed arguments, creates the arch entrypoints `__arm64_sys_*` / `__arm64_compat_sys_*`, and preserves metadata/error-injection/protection hooks from generic syscall machinery. Integration: this is the macro bridge from high-level syscall definitions to the arm64 calling convention.

## `sources/bpf-next/arch/arm64/include/asm/sysreg.h`
Purpose: foundational system-register/instruction encoding header. It defines system-register encodings, `mrs/msr` helpers (including synthetic `*_s` accessors), PSTATE modifiers, enormous sets of register/opcode constants, TLBI/AT/GIC/PIE/POE/GCS/SCTLR/MAIR field definitions, and helper macros like `sysreg_clear_set()`. Integration: nearly every low-level arm64 subsystem depends on it; risks are encoding/endian correctness, alternative-sensitive special cases (`write_sysreg_hcr`, `read_sysreg_par`), and the sheer breadth of shared constants that must stay aligned with the architecture.

## `sources/bpf-next/arch/arm64/include/asm/system_misc.h`
Purpose: declarations for fatal error and register-dump helpers. It exposes `die()`, `arm64_notify_die()`, and `__show_regs()`. Integration: trap/oops handling entry surface.

## `sources/bpf-next/arch/arm64/include/asm/text-patching.h`
Purpose: prototypes for runtime instruction read/write/copy/set/patch helpers. It covers single-instruction access, literal `u64` writes, bulk copy/set, and multi-address patching. Risk: users must pair these with the right text synchronization/cache rules defined elsewhere.

## `sources/bpf-next/arch/arm64/include/asm/thread_info.h`
Purpose: low-level per-task state required by entry code. It defines `struct thread_info` (flags, optional TTBR0, preempt union, optional SCS/MPAM, cpu id), saved PC/SP/FP helpers, `TIF_*` bit numbers, and init macros. Risk: layout is shared with assembly and `preempt.h`; bit positions are part of fast-path ABI and cannot drift casually.

## `sources/bpf-next/arch/arm64/include/asm/timex.h`
Purpose: arch cycle-counter selection. `get_cycles()` is bound to `arch_timer_read_counter()`, then generic timex support is included. Integration: scheduler/timekeeping delay code depends on this counter choice.

## `sources/bpf-next/arch/arm64/include/asm/tlb.h`
Purpose: arm64 `mmu_gather` integration and page-table page freeing hooks. It computes a TLBI level hint from `mmu_gather` bookkeeping, implements `tlb_flush()` over `__flush_tlb_range()`/`flush_tlb_mm()`, and routes freed page-table pages to `tlb_remove_ptdesc()`, skipping folded levels when runtime-disabled. Risk: bad cleared-level bookkeeping downgrades or misguides TLBI hinting.

## `sources/bpf-next/arch/arm64/include/asm/tlbbatch.h`
Purpose: per-batch arch state for deferred TLB shootdown. Today it only conditionally carries a `cpumask` used by erratum `4193714` SME DVMSync handling. Integration: paired with `arch_tlbbatch_*` in `tlbflush.h`.

## `sources/bpf-next/arch/arm64/include/asm/tlbflush.h`
Purpose: full arm64 TLB invalidation implementation. It defines raw `__tlbi`/user-TLBI helpers, TTL and range-operand encoding, erratum `4193714` DVMSync support, flush APIs for whole-MM/range/page/kernel, batch-flush support, notifier interactions, and PTE-change flush tests. Risks: barrier sequencing is critical, `TLBF_*` flags deliberately allow unsafe optimizations if misapplied, LPA2 plus TLB-range alignment rules are subtle, and `__pte_flags_need_flush()` only considers hardware-visible bits.

## `sources/bpf-next/arch/arm64/include/asm/topology.h`
Purpose: arm64 scheduler-topology hooks. It wires arch frequency/capacity/hw-pressure callbacks to `topology_*`, provides NUMA PCI-node helpers, and defines `arch_cpu_is_threaded()` from `MPIDR_MT_BITMASK`. Integration: scheduler accounting/topology update path.

## `sources/bpf-next/arch/arm64/include/asm/trans_pgd.h`
Purpose: interface for constructing transitional page tables/identity maps. `trans_pgd_info` supplies a caller-owned single-page zeroed allocator, and the APIs create copied PGDs, idmap a page, or copy EL2 vectors. Risk: the allocator contract is strict; failures return `-ENOMEM`, and outputs like `trans_ttbr0`/`t0sz` are low-level boot/runtime mapping inputs.

## `sources/bpf-next/arch/arm64/include/asm/traps.h`
Purpose: trap/fault helper declarations plus some inline syndrome handling. It exposes signal-injection helpers, BRK handlers, entry-text membership tests, RAS SError classification/severity logic, and `arm64_mops_reset_regs()` which reconstructs register state after MOPS faults based on ESR bits. Risks: `arm64_is_ras_serror()` warns if preemptible, and the MOPS register-rewrite path is architecturally delicate because it mutates GPRs and `pc` differently for copy/set, option A/B, forward/backward, and prologue/epilogue cases.
