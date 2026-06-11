## `sources/bpf-next/arch/powerpc/kvm/test-guest-state-buffer.c`
KUnit coverage for the PowerPC KVM guest-state-buffer API: buffer allocation/reset, element encoding/iteration/parsing, bitmap handling, message ops, and one real `H_GUEST_GET_STATE` hostwide-counter path. Key symbols are `kvmppc_gsb_*`, `kvmppc_gse_*`, `kvmppc_gsp_*`, `kvmppc_gsbm_*`, and custom `kvmppc_gs_msg_ops` instances used to exercise fill/refresh contracts. Risks visible in the test itself: `test1_fill_info()` writes the process-table payload with `KVMPPC_GSID_PARTITION_TABLE`, so that path may be misidentified, and `test_gs_msg()` / `test_gs_hostwide_msg()` allocate `gsb` but never free it.

## `sources/bpf-next/arch/powerpc/kvm/timing.c`
Implements per-vCPU exit-timing statistics, debugfs exposure, and reset support under `CONFIG_KVM_EXIT_TIMING`. Important entry points are `kvmppc_init_timing_stats()`, `kvmppc_update_timing_stats()`, `add_exit_timing()`, and `kvmppc_create_vcpu_debugfs_e500()`, with data stored in `vcpu->arch.*timing*` arrays and rendered through `seq_file`. Integration is with KVM exit accounting and debugfs; risks are unlocked reads in `kvmppc_exit_timing_show()` and the `sum_squared` display being scaled linearly by `tb_ticks_per_usec`, which is not dimensionally a true squared-time conversion.

## `sources/bpf-next/arch/powerpc/kvm/timing.h`
Header gate for exit-timing support: real declarations under `CONFIG_KVM_EXIT_TIMING`, no-op stubs otherwise, plus inline wrappers for exit-type tagging and stat accounting. `kvmppc_account_exit_stat()` is intentionally compile-time constrained via `BUILD_BUG_ON(!__builtin_constant_p(type))`, so callers must pass a constant exit code. Integration-wise it bridges fast-path exit sites with both timing collection and `vcpu->stat` counters; study the switch cases because only listed exit types are counted here.

## `sources/bpf-next/arch/powerpc/kvm/tm.S`
Low-level transactional-memory save/restore for KVM guests, built only with `CONFIG_PPC_TRANSACTIONAL_MEM`. Core routines are `__kvmppc_save_tm` and `__kvmppc_restore_tm`, with PR-KVM C-callable wrappers `_kvmppc_save_tm_pr` / `_kvmppc_restore_tm_pr`; they snapshot GPRs, CR/XER/LR/CTR/TAR/AMR/PPR/DSCR, TEXASR/TFHAR/TFIAR, and FP/VR state into `vcpu` save areas. This file is integration-critical with PACA/HSTATE scratch storage, TM instructions (`TRECLAIM`, `TRECHKPT`), and MSR bit choreography; ordering around RI, stack recovery, and SPR restore is the main correctness risk.

## `sources/bpf-next/arch/powerpc/kvm/trace.h`
Common KVM PowerPC tracepoint definitions for instruction emulation, TLB writes/invalidations, and request checks. Visible events are `kvm_ppc_instr`, `kvm_stlb_inval`, `kvm_stlb_write`, `kvm_gtlb_write`, and `kvm_check_requests`, each defining the userspace-visible field layout. Integration is through ftrace/tracefs generated code from `trace/define_trace.h`; field names and `TP_printk` formats are effectively tooling ABI.

## `sources/bpf-next/arch/powerpc/kvm/trace_book3s.h`
Shared symbolic exit-code table for Book3S tracing. It defines `kvm_trace_symbol_exit`, which is consumed by both PR and HV trace headers to stringify trap numbers. Integration role is purely macro-level, but any change here alters trace readability and user-space expectations for symbolic exit names.

## `sources/bpf-next/arch/powerpc/kvm/trace_booke.h`
BookE-specific tracepoint header defining exit, TLB, ref-release, and queued-IRQ-priority events. Important items are `kvm_exit`, `kvm_booke206_stlb_write`, `kvm_booke206_gtlb_write`, `kvm_booke206_ref_release`, and `kvm_booke_queue_irqprio`, with conditional symbol tables for SPE and e500mc priorities. Integration is with BookE MMU/interrupt paths; risks are mostly trace ABI stability and conditional event content varying with config.

## `sources/bpf-next/arch/powerpc/kvm/trace_hv.h`
Book3S HV tracepoints for guest entry/exit, page faults, hypercalls, vcore scheduling, vcpu run, and optional pseries nested counters. Large symbolic tables map hcalls, KVM resume reasons, and hypervisor return codes; the active events include `kvm_guest_enter`, `kvm_guest_exit`, `kvm_page_fault_*`, `kvm_hcall_*`, `kvmppc_run_core`, `kvmppc_vcore_*`, `kvmppc_run_vcpu_*`, and `kvmppc_vcpu_stats`. Integration is deep in HV fast paths, so trace fields should be treated as observability ABI and any added dereference cost matters.

## `sources/bpf-next/arch/powerpc/kvm/trace_pr.h`
Book3S PR tracepoints covering reentry, MMU map/invalidate/flush activity, SLB operations, and exit reasons. Key events are `kvm_book3s_reenter`, `kvm_book3s_64_mmu_map`, `kvm_book3s_mmu_map`, `kvm_book3s_mmu_invalidate`, `kvm_book3s_mmu_flush`, `kvm_book3s_slb_*`, and `kvm_exit`. Integration is primarily with PR MMU state transitions; because this header mixes 32/64-bit and Book3S-only concerns, config guards matter when searching for trace consumers.

## `sources/bpf-next/arch/powerpc/lib/Makefile`
Build wiring for PowerPC library code, including optimized assembly, code-patching/fixup infrastructure, and optional selftests. Notable configuration is deliberate removal of stack protector/ftrace/KASAN/KCSAN from `code-patching.o`, `feature-fixups.o`, and `restart_table.o`, plus feature-gated object lists for 32-bit, 64-bit, Altivec, qspinlocks, and selftests. Integration role is important for understanding why some objects cannot tolerate instrumentation: real-mode, NMI, and runtime-text-patching constraints drive those choices.

## `sources/bpf-next/arch/powerpc/lib/checksum_32.S`
32-bit assembly implementations of `__csum_partial`, `csum_partial_copy_generic`, and `csum_ipv6_magic`. The code uses carry-propagating `adde` accumulation, cacheline-oriented copy/checksum loops, and `EX_TABLE` fault handling for the copy variant. Study notes: correctness depends on endian-sensitive byte padding, careful tail handling, and exception-table coverage for both read and write faults.

## `sources/bpf-next/arch/powerpc/lib/checksum_64.S`
64-bit counterparts of the checksum and checksum-copy routines, with larger unrolled loops and explicit fold-down from 64-bit accumulation to 32/16-bit checksum results. Important symbols are the same three exports as the 32-bit file; the copy routine distinguishes source/destination exception points and unwinds saved registers on fault. Risks are the usual hand-scheduled assembly issues: alignment assumptions, XER carry dependence, and endian-specific treatment of trailing bytes / IPv6 pseudo-header layout.

## `sources/bpf-next/arch/powerpc/lib/code-patching.c`
Core runtime text-patching engine for PowerPC, supporting single instructions, scalar words/ulongs, block instruction replacement, and branch synthesis/translation. Important pieces are `patch_instruction()`, `patch_instructions()`, `patch_branch()`, `raw_patch_instruction()`, `poking_init()`, per-CPU `patch_context`, and the two patching backends: direct kernel mapping vs temporary per-CPU `mm` for radix/SMP. Integration is with strict RWX, cpu-hotplug, TLB management, kprobes exclusion, and branch-form decoding; the main risks are IRQ-disabled patch windows, MM/TLB ordering, and branch relocation correctness across prefixed instructions.

## `sources/bpf-next/arch/powerpc/lib/copy_32.S`
32-bit implementations of `memset`, `memcpy`, `memmove`, and `__copy_tofrom_user`, with dcbz-accelerated cacheline paths and exception-aware usercopy. `patch_site` hooks let early boot replace the “no-cache” jumps once caches are live, and KASAN exports wrap the same entry points. The biggest study area is `__copy_tofrom_user`: it has multi-stage fault recovery logic that computes uncopied bytes and can retry byte-at-a-time after read faults.

## `sources/bpf-next/arch/powerpc/lib/copy_mc_64.S`
Machine-check-tolerant copy routine `copy_mc_generic`, intended to return the exact remaining byte count when faults happen. It uses `EX_TABLE`-annotated load/store blocks, escalates down to byte-wise copying on error, and preserves/restores a large nonvolatile register set for the wide-copy path. Integration role is resilient memory copy for poison/error scenarios; risk is entirely in precise recovery accounting and register unwind correctness.

## `sources/bpf-next/arch/powerpc/lib/copypage_64.S`
Generic `copy_page` implementation with feature-fixup-based selection and optional cache-block pre-zero/touch setup. It can branch to `copypage_power7` depending on CPU feature fixups, and has a second feature section to use cache-block zeroing/touch instructions when available. Study notes: this is page-copy hot code, so the PC-relative toolchain workaround and feature-fixup placement are as important as the copy loop itself.

## `sources/bpf-next/arch/powerpc/lib/copypage_power7.S`
POWER7-specialized page copy using stream prefetch setup and, when `CONFIG_ALTIVEC` is enabled and `enter_vmx_ops()` succeeds, a VMX 128-byte loop. The fallback path is still highly unrolled scalar GPR code over 128-byte chunks. Integration is architecture- and page-size-specific; risks are VMX state transitions and the assumption of page alignment for the stream setup.

## `sources/bpf-next/arch/powerpc/lib/copyuser_64.S`
Primary 64-bit usercopy implementation plus a feature-fixup redirect to the POWER7 variant when appropriate. It contains aligned, source-unaligned, destination-unaligned, and 4K whole-page paths, with custom exception handlers that compute uncopied bytes and in read-fault cases may continue bytewise to maximize copied data. The subtle part is the `r3_offset`-based exception-table trick: handler addresses depend on instruction position, so local edits here are high risk.

## `sources/bpf-next/arch/powerpc/lib/copyuser_power7.S`
POWER7-specific usercopy with both scalar and VMX implementations, and fault fallbacks back into `__copy_tofrom_user_base`. The scalar path copies in 128-byte chunks; the VMX path adds stream prefetch, relative-alignment detection, and permute-based handling for unaligned addresses. Integration is performance-oriented rather than semantic, but exception labels and VMX state save/restore are correctness-critical.

## `sources/bpf-next/arch/powerpc/lib/crtsavres.S`
ABI support thunks for compiler-generated save/restore calls, enabled under `CONFIG_CC_OPTIMIZE_FOR_SIZE`. It provides 32-bit and 64-bit integer GPR save/restore helpers and Altivec vector save/restore helpers used by generated prologues/epilogues. This is low-level runtime support rather than algorithmic code; the study focus is ABI layout and exact stack-slot conventions.

## `sources/bpf-next/arch/powerpc/lib/div64.S`
Implements `__div64_32`, dividing a 64-bit unsigned dividend in memory by a 32-bit divisor and returning the remainder in `r3`. The algorithm does a high-word division when possible, then iteratively refines quotient chunks until the high word is reduced, finally handling the low 32-bit remainder. The comment’s precondition matters: it assumes the dividend’s high 32 bits are initially nonzero.

## `sources/bpf-next/arch/powerpc/lib/error-inject.c`
Tiny helper for error injection via kprobes: `override_function_with_return()` rewrites the trapped function’s return IP to `regs->link`, effectively emulating `blr`. Integration is with the generic kernel error-injection framework and PowerPC register helpers. Risk surface is low, but it is architecture-sensitive because it assumes the link register model and kernel/module entry state.

## `sources/bpf-next/arch/powerpc/lib/feature-fixups-test.S`
Assembly fixture corpus for validating runtime feature-fixup machinery, including plain nop-out sections, alternative sections, nested sections, branch-heavy cases, macro-generated coverage, lwsync replacement, and prefixed-instruction cases. Symbols are structured in triplets like `*_orig`, `*_alt`, and `*_expected`, consumed by the C selftest. Integration role is test data only, but it documents the exact patching model better than prose.

## `sources/bpf-next/arch/powerpc/lib/feature-fixups.c`
Runtime engine for applying CPU/MMU/firmware/security fixups to kernel text, plus multiple mitigation-specific patch passes and extensive selftests under `CONFIG_FTR_FIXUP_SELFTEST`. Core concepts are `struct fixup_entry`, address reconstruction via negative offsets, branch translation in `patch_alt_instruction()`, bulk patchers like `do_feature_fixups*()`, and mitigation patch flows for STF/L1D/barrier-nospec/RFI/BTB. Integration is boot-time feature specialization and later MMU/security updates using `stop_machine()`, static keys, and text patching; the high-risk areas are branch relocation, alternative-length constraints, and the carefully documented patch ordering when branches are patched in or out of interrupt entry/exit sequences.

## `sources/bpf-next/arch/powerpc/lib/hweight_64.S`
Exports `__arch_hweight8/16/32/64` with runtime feature fixups selecting hardware popcount instructions or software fallbacks. Nested feature sections distinguish `POPCNTB` and `POPCNTD` capabilities and choose the shortest available reduction sequence. Integration role is arch-specific bitcount acceleration; trace the nested `BEGIN_FTR_SECTION` blocks if you need to understand what exact instruction sequence a given CPU will run.

## `sources/bpf-next/arch/powerpc/lib/ldstfp.S`
Helper routines for emulation code to read/write FPRs, Altivec VRs, and VSX VSRs, plus scalar float/double conversion helpers that preserve live register state. Key exports are `get_fpr`, `put_fpr`, optional `get_vr` / `put_vr`, optional `get_vsr` / `put_vsr` / `load_vsrn` / `store_vsrn`, and `conv_sp_to_dp` / `conv_dp_to_sp`. Risks are direct MSR manipulation to enable FP/VEC/VSX and temporary use of architectural registers like `fr0` and `vs0`.

## `sources/bpf-next/arch/powerpc/lib/locks.c`
Shared-processor LPAR spin/yield helpers that let waiters donate time to a preempted lock holder. `splpar_spin_yield()` and `splpar_rw_yield()` inspect the embedded holder CPU, fetch its yield count, and call `yield_to_preempted()` only if the lock state is unchanged after an `rmb()`. Integration is with `CONFIG_PPC_SPLPAR` and scheduler/hypervisor support; the main correctness point is the recheck after reading `yield_count`.

## `sources/bpf-next/arch/powerpc/lib/mem_64.S`
64-bit memset family plus backward-copy memmove support. It exports non-KASAN helpers `__memset16/__memset32/__memset64`, the public `memset`, and `memmove`; `memset` aligns to 8 bytes and then uses 64-byte unrolled stores. Integration is with KASAN wrappers and the broader memcpy implementation elsewhere; the visible risk is mostly alignment/tail logic in hot assembly.

## `sources/bpf-next/arch/powerpc/lib/memcmp_32.S`
Straightforward 32-bit `memcmp` optimized for word-at-a-time comparison, with halfword and byte tails. On full-word mismatches it returns `1` or `-1` based on `cmplw`; on tail mismatches it returns the arithmetic subtraction result. That mixed return-shape still satisfies memcmp’s sign contract, but it is worth noting if callers ever assume only `{-1,0,1}`.

## `sources/bpf-next/arch/powerpc/lib/memcmp_64.S`
Highly optimized 64-bit `memcmp` with separate paths for same-offset vs different-offset inputs, optional VMX acceleration above `VMX_THRESH`, and endian-specific aligned/unaligned load handling. Important helpers are the lightweight compare exits, the page-boundary guard before a short unaligned tail load, and the VMX permute logic for misaligned streams. This is performance-critical and complex; most study value is in the alignment taxonomy and the way VMX entry cost is avoided until after an early 32-byte precheck.

## `sources/bpf-next/arch/powerpc/lib/memcpy_64.S`
Generic 64-bit memcpy with runtime feature fixups selecting either a POWER7 implementation or scalar in-file logic, plus a simple little-endian bootstrap fallback. The big-endian scalar path handles aligned, source-unaligned, and destination-unaligned cases using 8-byte loads/stores and bit shifts to rebuild data words. Integration is with KASAN exports and feature-fixup infrastructure; semantic note: overlap is not handled here, `memmove` is separate.

## `sources/bpf-next/arch/powerpc/lib/memcpy_power7.S`
POWER7-tuned memcpy with scalar and optional VMX/stream-prefetch paths. It switches to VMX only for larger copies and when Altivec is available, then distinguishes relatively aligned and unaligned source/destination pairs using permute-based vector assembly for the latter. The file is mostly about avoiding bandwidth stalls; correctness hinges on the many alignment transitions and clean VMX enter/exit sequences.

## `sources/bpf-next/arch/powerpc/lib/pmem.c`
Persistent-memory cache maintenance helpers and flushcache copy APIs for PowerPC. The exported functions are `arch_wb_cache_pmem()`, `arch_invalidate_pmem()`, `copy_from_user_flushcache()`, and `memcpy_flushcache()`, backed by `PPC_DCBSTPS` / `PPC_DCBFPS` loops when `CPU_FTR_ARCH_207S` is present. Integration is with libnvdimm and uaccess; visible risk is that `copy_from_user_flushcache()` cleans the full requested destination range even if `__copy_from_user()` leaves `not_copied` bytes.
