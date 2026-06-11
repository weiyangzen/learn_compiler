# Research: sources/bpf-next/arch/x86/kvm/cpuid.h

Source group: `group-000934-04382dee8f05`
Grouped report: `Docs/researches/groups/group-000934-04382dee8f05_research.md`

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
