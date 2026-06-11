# Research: sources/bpf-next/arch/x86/kvm/cpuid.c

Source group: `group-000934-04382dee8f05`
Grouped report: `Docs/researches/groups/group-000934-04382dee8f05_research.md`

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
