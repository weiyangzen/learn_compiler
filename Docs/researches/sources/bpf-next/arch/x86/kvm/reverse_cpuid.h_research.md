# Research: sources/bpf-next/arch/x86/kvm/reverse_cpuid.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/reverse_cpuid.h`
- Purpose: maps KVM/Linux x86 feature words back to concrete CPUID leaves/registers so KVM can manipulate guest CPUID bits using hardware-defined numbering.
- Important symbols: `KVM_X86_FEATURE()`, KVM-only feature defines, the `reverse_cpuid[]` lookup table, translation helpers `__feature_translate()`, `__feature_leaf()`, `__feature_bit()`, and CPUID entry helpers such as `cpuid_entry_get_reg()`, `cpuid_entry_has()`, `cpuid_entry_set()`, and `cpuid_entry_change()`.
- Dependencies/integration: depends on Linux cpufeature numbering, UAPI KVM CPUID structs, and build-time checks to reject non-hardware-defined feature words.
- Risks: only hardware-defined CPUID words are valid inputs; several Linux-defined features must be translated to KVM-defined words first. Any new scattered feature needs both a define and translation entry.
- Study notes: the core idea is “feature bit number alone is meaningless unless mapped back to `(leaf, subleaf, reg)`”; the build assertions enforce that contract.
