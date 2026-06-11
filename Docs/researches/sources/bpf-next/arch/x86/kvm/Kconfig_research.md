# Research: sources/bpf-next/arch/x86/kvm/Kconfig

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kvm/Kconfig`
Purpose: defines x86 KVM feature/configuration menu structure, dependencies, defaults, and selected helper infrastructure.

- Important symbols: `KVM_X86`, `KVM`, `KVM_INTEL`, `KVM_AMD`, `KVM_AMD_SEV`, `KVM_INTEL_TDX`, `KVM_IOAPIC`, `KVM_SMM`, `KVM_HYPERV`, `KVM_XEN`, `KVM_SW_PROTECTED_VM`, `KVM_MAX_NR_VCPUS`.
- Dependency model: `KVM_X86` is a derived umbrella symbol selected when Intel or AMD backends are enabled; many helper features are pulled in via `select`.
- Integration role: controls which source trees from `arch/x86/kvm` build, what host hardware/ABI features are assumed, and whether advanced confidential-computing or debug/proof options are compiled.
- Risks: several options are expert/debug-only but high impact, e.g. `KVM_WERROR`, `KVM_PROVE_MMU`, `KVM_INTEL_PROVE_VE`; defaults for SEV/TDX are enabled when dependencies permit.
- Study notes: read alongside the Makefile to see how config symbols map to object lists and compile-time behavior.
