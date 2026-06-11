## `sources/bpf-next/arch/x86/kvm/cpuid.c`

- Purpose: implements x86 KVM CPUID capability discovery, userspace CPUID ioctl handling, vCPU CPUID state installation, runtime CPUID bit updates, and guest CPUID emulation.
- Important symbols:
  - `kvm_cpu_caps[]`, `kvm_is_configuring_cpu_caps`: global KVM-supported feature bitmap and init guard.
  - `xstate_sizes[]`, `kvm_init_xstate_sizes()`, `xstate_required_size()`: cache XSAVE/XSTATE subleaf sizes and compute guest XSAVE buffer size for CPUID.0xD EBX.
  - `kvm_find_cpuid_entry2()`: central lookup helper with significant-index handling and a performance assertion that IRQs must be enabled.
  - `kvm_check_cpuid()`: validates guest CPUID invariants, notably canonical virtual address width and dynamic xfeature exposure.
  - `kvm_update_cpuid_runtime()`: mutates guest-visible dynamic bits such as `OSXSAVE`, `APIC`, `MWAIT`, `OSPKE`, and xstate size fields based on current vCPU state.
  - `kvm_vcpu_after_set_cpuid()`: rebuilds `vcpu->arch.cpu_caps`, refreshes LAPIC/MMU/PMU/XCR0/XSS/vendor-specific state, and recalculates reserved CR4 bits.
  - `kvm_set_cpuid()` plus `kvm_vcpu_ioctl_{set,get}_cpuid{,2}()`: userspace ABI entrypoints; preserve old CPUID/caps and roll back on failure.
  - `kvm_initialize_cpu_caps()`: large declarative capability-construction routine using macros (`F`, `EMULATED_F`, `PASSTHROUGH_F`, `SYNTHESIZED_F`, etc.) to define KVM-supported CPUID surface.
  - `__do_cpuid_func()`, `kvm_cpuid()`, `kvm_emulate_cpuid()`: build supported/emulated CPUID lists and answer guest CPUID instructions.
- Dependencies/configuration:
  - Strongly tied to x86 feature macros, `boot_cpu_data`, raw `cpuid_count()`, FPU/XSTATE code, PMU, LAPIC, MMU, Hyper-V/Xen conditionals, and KVM vendor callbacks.
  - Behavior changes under `CONFIG_KVM_HYPERV`, `CONFIG_KVM_XEN`, `CONFIG_X86_64`, `tdp_enabled`, `enable_pmu`, `allow_smaller_maxphyaddr`.
- Integration role:
  - Bridges host hardware capabilities, KVM emulation support, and userspace-selected guest model into the effective per-vCPU CPUID table.
  - Feeds downstream subsystems: MMU sizing/address legality, LAPIC timer mode, PMU enumeration, paravirt CPUID leaves, intercept recalculation.
- Risks:
  - Runtime-vs-static CPUID ownership is subtle; callers that inspect `cpuid_entries` without first applying `kvm_update_cpuid_runtime()` can see stale bits/sizes.
  - Post-`KVM_RUN` CPUID changes are intentionally constrained; equality-only acceptance avoids MMU/L2 corruption but is easy to misunderstand.
  - Out-of-range leaf semantics intentionally differ by vendor; correctness depends on guest vendor leaf 0 and class base entries being coherent.
  - Capability init is macro-heavy and easy to break with new feature-leaf mappings or unsupported vendor bases.
  - Multiple places depend on architectural quirks around XSAVE/XSS, TDP/GBPAGES, MAXPHYADDR, CET-related features, and paravirt signatures.
- Study notes:
  - Read in this order: `kvm_initialize_cpu_caps()` -> `__do_cpuid_func()` -> `kvm_set_cpuid()` -> `kvm_vcpu_after_set_cpuid()` -> `kvm_cpuid()`.
  - Pay attention to the distinction between `kvm_cpu_caps` (global KVM support), `vcpu->arch.cpu_caps` (effective guest capabilities), and raw `vcpu->arch.cpuid_entries` (userspace-visible model).

## `sources/bpf-next/arch/x86/kvm/cpuid.h`

- Purpose: public/internal header for x86 KVM CPUID helpers, capability bit accessors, GPA legality helpers, and lightweight guest-model queries.
- Important symbols:
  - `KVM_CPUID_INDEX_NOT_SIGNIFICANT`: sentinel for function-only lookups; deliberately `u64`-typed to avoid false matches.
  - `kvm_find_cpuid_entry()`, `kvm_find_cpuid_entry_index()`: inline wrappers over `kvm_find_cpuid_entry2()`.
  - `cpuid_entry_override()`: replaces the register corresponding to a CPUID feature word with `kvm_cpu_caps[leaf]`.
  - `guest_cpuid_has()`: special-case raw guest CPUID test for `XSAVES`; explicitly warns that normal feature queries should use `guest_cpu_cap_has()`.
  - `kvm_cpu_cap_{set,clear,get,has}()` and `guest_cpu_cap_{set,clear,change,has}()`: separate global KVM-support and per-vCPU effective capability manipulation.
  - `kvm_vcpu_is_legal_gpa()`, `kvm_vcpu_is_legal_cr3()`, `page_address_valid()`: consumers of `vcpu->arch.reserved_gpa_bits` and LAM handling.
  - `guest_has_spec_ctrl_msr()`, `guest_has_pred_cmd_msr()`: aggregate feature predicates for MSR exposure.
- Dependencies/configuration:
  - Depends on `reverse_cpuid.h`, x86 feature encoding helpers, `kvm_vcpu` arch fields, and CR/MSR definitions.
  - Several helpers rely on prior `kvm_vcpu_after_set_cpuid()` population of cached fields like `maxphyaddr`, `reserved_gpa_bits`, `is_amd_compatible`.
- Integration role:
  - Defines the common contract used by CPUID setup, MMU, CR validation, and instruction emulation to reason about guest CPU features without reparsing CPUID tables repeatedly.
- Risks:
  - Misusing `guest_cpuid_has()` outside its documented XSAVES exception could bypass runtime filtering and produce inconsistent behavior.
  - `guest_cpu_cap_has()` intentionally forbids querying dynamic bits like `APIC`, `OSXSAVE`, `OSPKE`; adding new runtime bits requires matching discipline.
  - `cpuid_entry_override()` assumes feature-leaf-to-register mapping correctness; wrong leaf values would silently corrupt synthesized CPUID entries.
- Study notes:
  - Treat this file as the semantic boundary between “raw guest CPUID entries” and “effective KVM guest capability state.”
  - The GPA legality helpers are small but important: they encode downstream MMU/address-validation assumptions established in `cpuid.c`.

## `sources/bpf-next/arch/x86/kvm/debugfs.c`

- Purpose: exposes small x86-KVM debugfs readouts for per-vCPU timing state and per-VM MMU reverse-map statistics.
- Important symbols:
  - `kvm_arch_create_vcpu_debugfs()`: creates `guest_mode`, `tsc-offset`, optional LAPIC timer advance, and optional TSC scaling files.
  - `kvm_mmu_rmaps_stat_show()`: scans memslots/rmaps and prints histogram buckets of reverse-map list sizes for each large-page level (`4K`, `2M`, `1G`).
  - `kvm_mmu_rmaps_stat_open()/release()`: pin `struct kvm` lifetime with `kvm_get_kvm_safe()` / `kvm_put_kvm()`.
  - `kvm_arch_create_vm_debugfs()`: registers `mmu_rmaps_stat`.
- Dependencies/configuration:
  - Uses `debugfs`, `seq_file`, KVM memslot/MMU internals, LAPIC presence checks, and `kvm_caps.has_tsc_control`.
  - `mmu_rmaps_stat` is meaningful only when `kvm_memslots_have_rmaps(kvm)` is true.
- Integration role:
  - Pure observability layer; no guest-visible semantics, but valuable for diagnosing timer configuration and MMU rmap pressure/recycling behavior.
- Risks:
  - `kvm_mmu_rmaps_stat_show()` takes `slots_lock` and `mmu_lock` and iterates all memslots/rmaps, so reads can be expensive on large VMs.
  - Histogram truncates at `RMAP_LOG_SIZE - 1`; very large rmap counts are merged into the final bucket.
  - VCPU debugfs helpers assume `vcpu->arch.apic` exists when `lapic_in_kernel(vcpu)` is true.
- Study notes:
  - The file is narrowly scoped; the most interesting part is the rmap histogram logic and its lock/lifetime handling.

## `sources/bpf-next/arch/x86/kvm/emulate.c`

- Purpose: generic x86 instruction decoder/emulator used when KVM must emulate guest instructions, especially memory, control-register, system, string, and selected SIMD/FPU instructions.
- Important symbols:
  - Dense opcode metadata system:
    - operand enums (`Op*`), flag bits (`ModRM`, `Lock`, `Priv`, `PageTable`, `ShadowStack`, etc.), and `struct opcode`/`group_*` tables define decode behavior declaratively.
    - `opcode_table`, `twobyte_table`, `opcode_map_0f_38` describe supported one-, two-, and selected three-byte opcodes.
  - Decode path:
    - `x86_decode_insn()` parses prefixes, VEX, opcode maps, ModRM/SIB, immediates, operands, and CET-sensitive instruction classes.
    - `decode_modrm()`, `decode_operand()`, `decode_imm()`, `x86_decode_avx()` are the core helpers.
  - Execution path:
    - `x86_emulate_insn()` performs permission/intercept checks, memory fetches, instruction execution, writeback, REP-string restart handling, and exception propagation.
    - `writeback()`, `segmented_{read,write,cmpxchg}()`, `read_emulated()` are core data-path helpers.
  - Architectural state helpers:
    - `emulator_recalc_and_set_mode()`, `assign_eip*()`, `__linearize()` enforce mode, segmentation, canonicality, and alignment.
    - `__load_segment_descriptor()` / task-switch helpers implement complex descriptor-table semantics.
  - Inline-asm ALU/FPU implementations:
    - `EM_ASM_*` macros generate arithmetic/bit op handlers using host instructions.
    - FPU/SIMD handlers include `em_fninit`, `em_fxsave`, `em_fxrstor`, `em_xsetbv`, `em_cpuid`, `em_rdmsr`, `em_wrmsr`, etc.
- Dependencies/configuration:
  - Depends on `x86_emulate_ops` callbacks for register/segment/CR/MSR access, memory and PIO, intercept delivery, CPUID, MMU actions, and virtualization-specific permission checks.
  - Pulls in KVM FPU helpers, PMU, CET/IBT/shadow-stack MSRs, VMware backdoor behavior, and x86 descriptor/task-state structures.
  - Many paths are `CONFIG_X86_64`-sensitive; AVX/SSE/MMX behavior depends on CR0/CR4/XCR0 and guest CPUID.
- Integration role:
  - Sits on a critical boundary between hardware execution and KVM exits; translates architected x86 behavior into callback-driven state updates and guest-visible exceptions.
  - Also informs KVM policy via helpers like `x86_page_table_writing_insn()` and `emulator_can_use_gpa()`.
- Risks:
  - Extremely stateful: correctness depends on consistent interaction among decode flags, operand types, prefix handling, and callback semantics.
  - CET handling is intentionally conservative: many IBT/shadow-stack-affected branches return `EMULATION_FAILED` rather than partially emulate.
  - String emulation, cached reads, and restart behavior are subtle; re-emulation ordering assumptions are documented in `read_emulated()`.
  - Segment/task-switch logic is complex and privilege-sensitive; bugs here become architectural correctness or security issues.
  - AVX/SSE/MMX emulation mixes decode-time feature gating with runtime CR/XCR checks and host FPU access, so invariants are easy to violate.
- Study notes:
  - Best reading order: operand/flag definitions -> `x86_decode_insn()` -> `x86_emulate_insn()` -> specific `em_*` helpers of interest.
  - The visible chunk already covers most of the emulator’s core architecture; focus on metadata-driven decode plus callback-based execution rather than memorizing every opcode table entry.

## `sources/bpf-next/arch/x86/kvm/fpu.h`

- Purpose: low-level helpers for temporarily borrowing host FPU/SIMD state and reading/writing MMX/XMM/YMM registers during emulation.
- Important symbols:
  - SIMD typedefs and helpers: `sse128_t`, `avx256_t`, lane extract/build macros (`sse128_lo`, `sse128_l0`, etc.).
  - Raw register accessors: `_kvm_read/_write_{avx,sse,mmx}_reg()` use inline assembly and direct register-number switch statements.
  - Locking/wrappers: `kvm_fpu_get()`, `kvm_fpu_put()` guard host FPU state via `fpregs_lock()`, `switch_fpu_return()`, and consistency assertions.
  - Safe public wrappers: `kvm_read/write_{avx,sse,mmx}_reg()` acquire/release FPU ownership around raw access.
- Dependencies/configuration:
  - Depends on `<asm/fpu/api.h>` and x86 SIMD register availability; XMM8-15/YMM8-15 cases are compiled only under `CONFIG_X86_64`.
- Integration role:
  - Used by the emulator when instructions operate on MMX/SSE/AVX register operands and when host inline asm must inspect or modify guest vector state.
- Risks:
  - Direct register access is architecture/compiler sensitive; misuse outside the guarded `kvm_fpu_get()/put()` window would corrupt host state.
  - Switch-based register selection hard-fails with `BUG()` for invalid indices, so callers must already have validated operand decoding.
  - These helpers assume the surrounding code has already enforced feature/CR/XCR legality; they do not perform policy checks themselves.
- Study notes:
  - This file is intentionally small and mechanical; the key concept is separation between raw asm accessors and FPU-state-safe wrapper helpers.
