## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/processor.h`
- Purpose: core arm64 selftest header for KVM register IDs, MAIR/TCR/PTE encodings, exception-vector numbering, descriptor-table setup hooks, MMIO/barrier helpers, SMCCC call prototypes, and EL2-aware register aliasing via `ctxt_reg_alias()`.
- Dependencies/integration: layers on `kvm_util.h`, `ucall_common.h`, and kernel `asm/*` sysreg definitions; guest code uses the inline asm helpers (`isb/dsb/dmb`, `readl/writel`, IRQ masking), while host tests use the vCPU/vm setup APIs. Risks/study: `ctxt_reg_alias()` requires a compile-time constant and `BUILD_BUG()`s on unknown encodings; page-table/address-mask macros encode LPA2/LPA assumptions and must track KVM/kernel ABI.

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/spinlock.h`
- Purpose: minimal arch-local spinlock ABI, exposing `struct spinlock { int v; }` plus external `spin_lock()` / `spin_unlock()` implementations.
- Dependencies/integration: intentionally tiny so guest code can share a stable lock shape across C/asm. Risk/study: no memory-ordering semantics are visible here; correctness depends entirely on the out-of-line implementation.

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/ucall.h`
- Purpose: arm64 ucall transport definition using `KVM_EXIT_MMIO`; guest ucalls write a guest virtual address into per-VM `ucall_exit_mmio_addr`.
- Dependencies/integration: depends on `kvm_util.h` for `gva_t` and `WRITE_ONCE`; paired with common ucall logic in `ucall_common.h`. Risk/study: the comment matters operationally, since `ucall_exit_mmio_addr` is duplicated guest global state and must not be read from host memory directly.

## `sources/bpf-next/tools/testing/selftests/kvm/include/arm64/vgic.h`
- Purpose: host-side VGIC/VGIC-ITS test interface, with redistributor-region attribute packing (`REDIST_REGION_ATTR_ADDR`) and helpers to set up v3, assert lines, and write pending/active bits.
- Dependencies/integration: uses `linux/kvm.h` plus `kvm_util.h`; intended for tests that need in-kernel interrupt-controller setup before driving IRQ injection APIs. Risk/study: the attribute macro hardcodes bit placement, so any ABI mismatch shows up as silent device-attribute failures rather than type errors.

## `sources/bpf-next/tools/testing/selftests/kvm/include/guest_modes.h`
- Purpose: global registry for enabled/supported guest modes across selftests, with `guest_modes[]`, `guest_mode_append()`, and iteration/help/cmdline parsing hooks.
- Dependencies/integration: couples directly to `NUM_VM_MODES` from `kvm_util.h`; tests can centralize mode selection instead of open-coding architecture-specific defaults. Risk/study: `guest_mode_append()` is a GNU statement-expression macro that mutates global state in place.

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_syscalls.h`
- Purpose: macro layer that declares raw syscall shims plus “assert-success” wrappers (`kvm_<name>()`), mainly for syscalls not provided by linked libraries or with custom selftest error handling.
- Dependencies/integration: uses `syscall(2)`, `TEST_ASSERT`, and argument-mapping macros (`DECLARE_ARGS`, `UNPACK_ARGS`) to generate uniform wrappers; also provides special handling for `mmap()` and `dup()`.
- Risks/study: `__KVM_SYSCALL_DEFINE()` assumes success is `0`, so it is only correct for syscalls with that convention; wrappers returning nonzero success values need bespoke helpers like `kvm_mmap()`/`kvm_dup()`.

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_test_harness.h`
- Purpose: convenience macros for one-vCPU kselftest fixtures, generating setup/teardown and test bodies around `vm_create_with_one_vcpu()` and `vcpu_arch_set_entry_point()`.
- Dependencies/integration: sits on top of `kselftest_harness.h` and the generic KVM utility layer, reducing boilerplate in simple functional tests. Risk/study: this is macro metaprogramming, so symbol names and fixture expansion order matter when debugging.

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_util.h`
- Purpose: main selftest utility API and data-model header. It defines core structs (`kvm_vm`, `kvm_vcpu`, `userspace_mem_region`, stats holders), guest-mode enums/shape encoding, ioctl wrappers, memory-region management, VM/vCPU lifecycle, dirty logging, stats access, IRQ routing, address translation, and arch hook points.
- Dependencies/integration: this is the hub every test includes; it pulls in `test_util.h`, Linux KVM headers, arch-specific `kvm_util_arch.h`, and `sparsebit.h`, then standardizes host-side access to KVM ioctls and guest memory layout.
- Risks/study: many helpers are ABI-sensitive (`KVM_*` ioctls, stats descriptors, guest_memfd, memory attributes). In the visible code, `kvm_for_each_vcpu` expects `vm->last_vcpu_id` and array-style `vm->vcpus[i]`, but `struct kvm_vm` here exposes `struct list_head vcpus` and no `last_vcpu_id`; that mismatch is a notable review point in this snapshot.

## `sources/bpf-next/tools/testing/selftests/kvm/include/kvm_util_types.h`
- Purpose: small shared type/utility header defining `gpa_t`, `gva_t`, `INVALID_GPA`, and a custom `kvm_static_assert()` to avoid glibc/include-order ambiguity around `static_assert`.
- Dependencies/integration: imported broadly by arch and utility headers to keep address types stable across selftests. Risk/study: the custom assert macro is deliberate infrastructure, not style noise.

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/arch_timer.h`
- Purpose: LoongArch timer helper layer built around a constant 100MHz timer, with cycle/time conversion macros, CSR reads/writes, IRQ enable/disable, comparator programming, and busy-wait delay helpers.
- Dependencies/integration: depends on `processor.h` for `csr_read/csr_write` and `cpu_relax`; guest timer tests can use these directly without open-coding CSR access. Risk/study: timing math assumes the fixed `TIMER_FREQ`; if the execution environment differs, delays and timer assertions skew.

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/kvm_util_arch.h`
- Purpose: placeholder LoongArch arch-extension types, defining empty `kvm_mmu_arch` and `kvm_vm_arch`.
- Dependencies/integration: satisfies the generic `kvm_util.h` arch hook contract without adding extra per-arch state. Risk/study: its emptiness means LoongArch-specific VM/MMU state must live elsewhere or is not yet modeled here.

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/pmu.h`
- Purpose: LoongArch PMU constants for CPUCFG6 feature discovery, CSR perf-counter registers, event encodings, expected test bounds, overflow detection, and PMU interrupt masking.
- Dependencies/integration: depends on `processor.h` CSR helpers; gives guest PMU tests the register map and event IDs needed to configure counters and validate interrupts. Risk/study: `EXPECTED_*`/`UPPER_BOUND` are heuristic thresholds for tests, not architectural guarantees.

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/processor.h`
- Purpose: LoongArch processor definition header spanning asm register aliases, page-table bit layout, CSR numbers/bitfields, CPUCFG/CSR access macros, exception-register frame layout, vector table abstractions, vCPU/descriptor-table setup hooks, and IRQ masking helpers.
- Dependencies/integration: shared by both C and assembly paths via `#ifndef __ASSEMBLER__`; guest exception/timer/PMU code relies on its CSR and frame definitions, while host code uses the setup prototypes.
- Risks/study: ABI-sensitive constants like CSR numbers and `struct ex_regs` offsets must stay synchronized with any assembly handlers. The duplicated `PLV_MASK` definition is identical here, but it is easy maintenance debt.

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/ucall.h`
- Purpose: LoongArch ucall transport identical in shape to arm64: `UCALL_EXIT_REASON = KVM_EXIT_MMIO` and `ucall_arch_do_ucall()` stores the ucall pointer through `ucall_exit_mmio_addr`.
- Dependencies/integration: plugs LoongArch into the common ucall framework via `kvm_util.h`. Risk/study: same per-VM duplicated-global caveat as arm64 applies.

## `sources/bpf-next/tools/testing/selftests/kvm/include/lru_gen_util.h`
- Purpose: declarations and data structures for reading/parsing `lru_gen` debugfs/memcg statistics (`generation_stats`, `node_stats`, `memcg_stats`) and driving aging/find-generation helpers.
- Dependencies/integration: uses fixed limits (`MAX_NR_GENS`, `MAX_NR_NODES`) and named sysfs/debugfs paths so tests can reason about kernel LRU generation behavior. Risk/study: the hardcoded maxima intentionally bound parser shape; larger kernel outputs would need code changes, not just runtime config.

## `sources/bpf-next/tools/testing/selftests/kvm/include/memstress.h`
- Purpose: shared interface for memory-stress tests, defining global `memstress_args`, per-vCPU argument records, VM creation/destruction helpers, vCPU thread control, nested-guest support, and dirty-log bitmap helpers.
- Dependencies/integration: sits on `kvm_util.h` and `pthread`; tests use it to synthesize repeatable guest memory churn across many vCPUs/backing types. Risk/study: the API relies on global mutable state (`memstress_args`), which simplifies tests but makes reuse across concurrent scenarios fragile.

## `sources/bpf-next/tools/testing/selftests/kvm/include/numaif.h`
- Purpose: selftest wrappers for NUMA syscalls (`get_mempolicy`, `set_mempolicy`, `mbind`, `move_pages`, etc.) plus helpers to detect NUMA support and max node count via `/sys/devices/system/node`.
- Dependencies/integration: generated through `KVM_SYSCALL_DEFINE`; tests can probe NUMA capabilities without linking libnuma. Risk/study: `is_numa_available()` treats `EPERM` as “NUMA exists but current process lacks privilege,” which is correct for capability probing but not equivalent to “usable for this test.”

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/arch_timer.h`
- Purpose: RISC-V SSTC timer helpers exposing `timer_freq`, cycle/time conversions, CSR time/stimecmp access, IRQ masking, comparator programming, and busy-wait delay.
- Dependencies/integration: uses `asm/csr.h` and VDSO `cpu_relax`; intended for guest timer tests. Risk/study: `static unsigned long timer_freq;` in a header creates one TU-local copy per translation unit, so initialization must happen per TU or consumers see inconsistent zero/default state.

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/kvm_util_arch.h`
- Purpose: empty RISC-V arch-extension stubs for `kvm_mmu_arch` and `kvm_vm_arch`.
- Dependencies/integration: fulfills the generic utility interface with no extra state. Risk/study: same as LoongArch/s390, arch-specific expansion must happen elsewhere.

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/processor.h`
- Purpose: RISC-V processor helper header covering KVM one-reg ID builders, instruction-field decoding macros, ISA/SBI extension checks, trap-frame layout, vector/exception handler setup, page-table bit encodings, and interrupt masking.
- Dependencies/integration: builds on `asm/csr.h`, VDSO helpers, and `kvm_util.h`; host tests use it for one-reg addressing, guest tests for trap and page-table manipulation. Risk/study: register-ID composition is KVM-ABI-facing, so subtype/index/size packing must match kernel expectations exactly.

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/sbi.h`
- Purpose: RISC-V SBI definitions for base/PMU extensions, experimental selftest extension IDs, return codes, PMU event/counter metadata, snapshot buffer layout, and `sbi_ecall()`/probe/version helpers.
- Dependencies/integration: paired with `riscv/ucall.h` and PMU tests so guest code can exit or query SBI features via standard calling conventions. Risk/study: `KVM_RISCV_SELFTESTS_SBI_EXT` deliberately consumes the end of the experimental range; interoperability depends on host KVM reserving the same ID.

## `sources/bpf-next/tools/testing/selftests/kvm/include/riscv/ucall.h`
- Purpose: RISC-V ucall transport using `KVM_EXIT_RISCV_SBI`; guest ucalls invoke `sbi_ecall()` on the selftests experimental SBI extension.
- Dependencies/integration: depends on `processor.h` and `sbi.h`; unlike MMIO-based arches, no per-VM MMIO address initialization is needed here (`ucall_arch_init()` is empty). Risk/study: host-side ucall decoding must distinguish this synthetic SBI exit reason from ordinary SBI traffic.

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/debug_print.h`
- Purpose: debug-only printing helpers for raw memory, PSW state, `kvm_run`, SIE block, and synchronized register blocks on s390.
- Dependencies/integration: uses `pr_debug`, `exit_reason_str()`, `struct kvm_s390_sie_block`, and `struct kvm_run`; meant for failure triage in s390 selftests. Risk/study: raw casts/dumps assume ABI layouts and readable mappings; these helpers are diagnostic, not type-safe.

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/diag318_test_handler.h`
- Purpose: single-function declaration for reading DIAG318-related test information.
- Dependencies/integration: acts as a narrow hook for s390 DIAGNOSE 0x318 test code. Risk/study: no semantics are visible here, so consumers must treat it as an ABI-style external contract.

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/facility.h`
- Purpose: facility-bit probing via STFLE, with cached global storage (`stfl_doublewords`, `stfle_flag`), bit-order inversion helper `test_bit_inv()`, and lazy initialization in `test_facility()`.
- Dependencies/integration: uses Linux bitops and inline assembly for the STFLE instruction; s390 tests can feature-gate behavior against architectural facilities. Risk/study: bit numbering is reversed relative to normal bitops, hence the explicit inversion helper; using plain `test_bit()` would be wrong.

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/kvm_util_arch.h`
- Purpose: empty s390 arch-extension stubs for `kvm_mmu_arch` and `kvm_vm_arch`.
- Dependencies/integration: provides the minimal types required by generic KVM helpers. Risk/study: same caveat as the other empty arch headers.

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/processor.h`
- Purpose: compact s390 processor constants for region/page-table bits, page size, `cpu_relax()`, and instruction-length decoding.
- Dependencies/integration: shared low-level support for s390 guest/host helpers that manipulate translation structures or parse intercepted instructions. Risk/study: `insn_length()` is architecture-specific encoding logic; misuse outside s390 instruction streams would silently misparse.

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/sie.h`
- Purpose: userspace mirror of the kernel’s `kvm_s390_sie_block`, including dense flag/exit-code definitions and packed/aligned layout for SIE control/state.
- Dependencies/integration: consumed by s390 tests and debug helpers to inspect `kvm_run`/SIE state without kernel-private headers. Risk/study: this is explicit ABI mirroring; any kernel layout drift breaks tests in non-obvious ways, so the packed/aligned definition is the key thing to audit.

## `sources/bpf-next/tools/testing/selftests/kvm/include/s390/ucall.h`
- Purpose: s390 ucall transport definition using `KVM_EXIT_S390_SIEIC`; guest ucalls trigger `diag 0,%0,0x501`.
- Dependencies/integration: integrates with common ucall handling while reusing a diagnose instruction normally associated with breakpoints. Risk/study: `ucall_arch_init()` is intentionally empty; the exit path is entirely instruction-driven.

## `sources/bpf-next/tools/testing/selftests/kvm/include/sparsebit.h`
- Purpose: public API for a sparse bitset library keyed by 64-bit indexes, with alloc/free/copy, set/clear/query/iteration, validation, and dump support.
- Dependencies/integration: used heavily by `kvm_util.h` to track guest-valid/mapped pages and free/protected GPA ranges without dense bitmaps. Risk/study: the iteration macro assumes at least one set bit and will abort indirectly if used without guarding `sparsebit_any_set()`.

## `sources/bpf-next/tools/testing/selftests/kvm/include/test_util.h`
- Purpose: generic selftest support header for assertions, logging, SIGBUS expectation, file I/O helpers, time math, guest RNG, backing-source parsing, alignment helpers, and string/clocksource utilities.
- Dependencies/integration: foundational include for nearly every file; it ties KVM tests into kselftest, provides `TEST_ASSERT`/`TEST_REQUIRE`, and carries shared environment/backing-memory abstractions.
- Risks/study: many helpers are host-runtime-sensitive (`/sys`, hugepage config, clocksource, NUMA balancing). The guest RNG globals are mutable shared state, which matters for deterministic tests and x86 forced-emulation paths.

## `sources/bpf-next/tools/testing/selftests/kvm/include/timer_test.h`
- Purpose: shared config/state header for timer tests, defining default iteration/vCPU/timing parameters, `struct test_args`, per-vCPU shared data, and VM lifecycle hooks.
- Dependencies/integration: sits atop `kvm_util.h`; host and guest communicate through `test_args`, `vcpus[]`, and `vcpu_shared_data[]`. Risk/study: `counter_offset` is explicitly documented as mirroring `struct kvm_arm_counter_offset`, so ABI matching matters.

## `sources/bpf-next/tools/testing/selftests/kvm/include/ucall_common.h`
- Purpose: common ucall protocol: command enum, `struct ucall` payload layout, arch hook declarations, host-side retrieval helpers, and guest-side reporting/assert macros (`GUEST_SYNC*`, `GUEST_PRINTF`, `GUEST_ASSERT*`).
- Dependencies/integration: every arch-specific `ucall.h` plugs into this layer by defining transport details; tests use ucalls as the standard host/guest synchronization and failure-reporting path.
- Risks/study: payload ABI is fixed-width and bounded (`UCALL_MAX_ARGS`, `UCALL_BUFFER_LEN`); guest assertion reporting stores pointers/strings in `args`, so host decoding assumes identical guest/host address interpretation within the duplicated test binary model.

## `sources/bpf-next/tools/testing/selftests/kvm/include/userfaultfd_util.h`
- Purpose: demand-paging/userfaultfd test scaffolding, defining reader-thread arguments/descriptors and setup/teardown APIs around an external per-page handler callback.
- Dependencies/integration: uses `linux/userfaultfd.h`, `pthread`, and `test_util.h`; tests can bolt UFFD-based paging onto guest memory ranges with configurable delay/readers. Risk/study: the API is thread-heavy and intentionally asynchronous, so lifetime ordering of pipes, reader threads, and `uffd` descriptors is the main thing to trace.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/apic.h`
- Purpose: x86 APIC helper header with APIC base/MSR constants, register offsets/bitfields, BSP detection, xAPIC MMIO accessors, x2APIC MSR accessors, and guest-side checked write helpers.
- Dependencies/integration: depends on `processor.h` and `ucall_common.h`; guest tests use it to directly drive APIC state and validate faults. Risk/study: `APIC_DEFAULT_GPA` is hardcoded, and the x2APIC safe writers use guest assertions, so failures surface as guest aborts rather than host-side errno paths.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/evmcs.h`
- Purpose: Hyper-V enlightened VMCS ABI mirror plus a large software `vmread`/`vmwrite` switchboard, EVMCS enable/load helpers, and EVMCS-backed `vmlaunch`/`vmresume`.
- Dependencies/integration: includes `hyperv.h` and `vmx.h`; when `enable_evmcs` is set, the generic VMX helpers route through this structure instead of hardware VMCS instructions.
- Risks/study: the field-to-encoding switch tables are manual and extensive, so drift between `struct hv_enlightened_vmcs`, VMCS encodings, and clean-field bookkeeping is the biggest maintenance risk. The `#define u16 u16`/`u32`/`u64` lines are compatibility artifacts, not useful abstractions.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/hyperv.h`
- Purpose: Hyper-V CPUID feature macros, MSR constants, hypercall numbers/status codes, low-level hypercall helpers, VP-assist/enlightenment structs, and test-page allocation interfaces.
- Dependencies/integration: builds on x86 processor helpers and is shared by Hyper-V, EVMCS, and nested-virt tests; guest code can invoke `vmcall`-based hypercalls and program Hyper-V synthetic state.
- Risks/study: the inline hypercall ABI is register- and clobber-sensitive; the helper returns exception vector separately from Hyper-V status, so tests need to validate both.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/kvm_util_arch.h`
- Purpose: x86-specific extension of generic VM/MMU state via `pte_masks`, `kvm_mmu_arch`, `kvm_vm_arch`, protected-memory detection, and `vcpu_arch_put_guest()` forced-emulation write logic.
- Dependencies/integration: imported by `kvm_util.h`; generic page-table helpers consume the mask fields, and guest write paths optionally exercise emulation via `KVM_FEP`.
- Risks/study: `vcpu_arch_put_guest()` deliberately injects randomness and alternate instruction forms, so test determinism depends on `is_forced_emulation_enabled` and `guest_rng`.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/mce.h`
- Purpose: constant definitions for machine-check capability/status bits, bank limits, and CMCI control.
- Dependencies/integration: intended for MCE-focused x86 tests that need architectural bit names without pulling kernel internals. Risk/study: pure constants here; semantic correctness depends on consumers applying them to the right MSRs/registers.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/pmu.h`
- Purpose: x86 PMU event encoding helpers (`RAW_EVENT`), architectural event constants for Intel/AMD, PMU control-bit definitions, errata enum/mask, and small helpers to query errata state.
- Dependencies/integration: used by PMU tests together with x86 CPUID helpers to reason about available counters/events. Risk/study: Intel architectural-event enumeration order is explicitly ABI-like because CPUID support bits are index-based.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/processor.h`
- Purpose: main x86 processor/test helper header. It defines CPU-feature/property packing over CPUID, xstate/XCR masks, many control-register/MSR/segment helpers, safe exception-wrapped asm (`KVM_ASM_SAFE*`), save/restore APIs, CPUID editing helpers, page-table/MMU helpers, hypercall wrappers, timing/delay helpers, and guest exception frame/handler interfaces.
- Dependencies/integration: this is the x86 equivalent of the arm64 processor hub, layered on `kvm_util.h` and `ucall_common.h`; nearly every x86 selftest depends on it for guest-side inline asm and host-side CPUID/MSR manipulation.
- Risks/study: much of the code is ABI- and microarchitecture-sensitive. Review the “safe asm” convention carefully: it uses fixed scratch registers (`r9`-`r11`) plus a magic exception protocol, which is powerful but easy to misuse in inline-asm-heavy guest tests.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/sev.h`
- Purpose: helper layer for SEV/SEV-ES/SNP guests, with policy bits, VM-type predicates, launch/update/finish APIs, guest-memory registration, and a wrapper around the awkward `KVM_MEMORY_ENCRYPT_OP` ioctl ABI.
- Dependencies/integration: depends on PSP SEV UAPI, generic KVM utilities, SVM helpers, and x86 processor definitions; tests use it to create encrypted guests and stage launch data/measurement flows.
- Risks/study: the union overlay in `__vm_sev_ioctl()` exists because the KVM ABI takes an `unsigned long`; that is intentional workaround code and important to preserve. `snp_default_policy()` is runtime-sensitive because it folds in SMT state.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/smm.h`
- Purpose: tiny SMM test interface defining SMRAM sizing/memslot conventions plus `setup_smram()` and `inject_smi()`.
- Dependencies/integration: built on `kvm_util.h`; tests can prepare an SMI handler payload and trigger SMM entry. Risk/study: slot and size constants are part of the test contract and should align with any guest handler assumptions.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/svm.h`
- Purpose: AMD SVM/VMCB ABI mirror and bitfield catalog: intercept enums, Hyper-V enlightened VMCB overlay, control/save-area structs, TLB/io/event injection masks, and SVM control bits.
- Dependencies/integration: consumed by SVM, SEV, and nested-virt tests, plus `svm_util.h`; it lets userspace selftests construct/manipulate VMCBs directly.
- Risks/study: packed layout fidelity is critical. The header is mostly structural ABI, so the main review task is keeping offsets/bit definitions synchronized with hardware/KVM expectations.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/svm_util.h`
- Purpose: higher-level SVM test helpers around `struct svm_test_data`, `vmmcall()`, STGI/CLGI wrappers, VMCB/NPT allocation/setup, guest entry, NPT enablement, and SEV device opening.
- Dependencies/integration: wraps `svm.h`, `processor.h`, and kernel `asm/svm.h`; tests use it to bootstrap nested-SVM guest environments without hand-allocating every control page.
- Risks/study: `vmmcall()` intentionally clobbers many GPRs and feeds “safe” values to avoid L0 hypercall handling; that behavior is deliberate and should shape how guest code is written around it.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/ucall.h`
- Purpose: x86 ucall arch shim that only defines `UCALL_EXIT_REASON = KVM_EXIT_IO` and an empty `ucall_arch_init()`.
- Dependencies/integration: plugs x86 into the common ucall framework; the actual x86 transport implementation is not visible in this header. Risk/study: this file is intentionally minimal, so transport behavior must be traced in non-header code.

## `sources/bpf-next/tools/testing/selftests/kvm/include/x86/vmx.h`
- Purpose: Intel VMX helper header with VM-execution control bits, VMCS field encodings, VMX instruction wrappers (`vmxon`, `vmlaunch`, `vmread`, etc.), VMX page containers, and EPT/VMX setup APIs.
- Dependencies/integration: builds on kernel `asm/vmx.h`, x86 processor/APIC helpers, and EVMCS support; nested-VMX tests use it to construct and drive VMCS state directly.
- Risks/study: VMCS field values and instruction wrappers are hardware-ABI definitions; the EVMCS indirection means callers must understand whether operations are touching hardware VMCS or the enlightened software mirror.

## `sources/bpf-next/tools/testing/selftests/kvm/irqfd_test.c`
- Purpose: stress test for `KVM_IRQFD` assignment/deassignment semantics across two VMs and a racing secondary thread, especially around eventfd reuse and the asymmetry between assign and deassign rules.
- Dependencies/integration: uses `kvm_util.h`, in-kernel IRQ chips via `vm_create_with_one_vcpu()`, raw `__kvm_irqfd()` for expected-error probing, and `eventfd`/`pthread` concurrency. Key symbols are the per-role GSI bases and the `done`/`__eventfd` globals.
- Risks/study: the race is intentional, so some “unexpected” outcomes are accepted (`EBADF`, `EBUSY`, occasional success after close/recreate). This file is more about ABI invariants under churn than guest execution.

## `sources/bpf-next/tools/testing/selftests/kvm/kvm_binary_stats_test.c`
- Purpose: validates the fd-based binary stats ABI by reading headers, IDs, descriptors, and stat data for multiple VMs/vCPUs, including duplicated stats FDs and stats FDs surviving VM teardown.
- Dependencies/integration: uses `kvm_util.h` stats helpers (`read_stats_header`, `read_stats_descriptors`, `read_stat_data`, `vm_get_stats_fd`, `vcpu_get_stats_fd`) plus kselftest plan/result reporting. The core checks enforce descriptor/data layout sanity, type/unit/base bounds, exponent rules, and readable payload sizes.
- Risks/study: this is ABI-structure validation, so offset math is the important part. There is a visible allocation bug in this snapshot: `vcpu_stats_fds = calloc(max_vm, sizeof(*vcpu_stats_fds));` is indexed by `j < max_vcpu`, so it should be sized by `max_vcpu`, not `max_vm`.
