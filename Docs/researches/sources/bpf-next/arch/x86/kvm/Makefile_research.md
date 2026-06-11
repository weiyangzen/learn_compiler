# Research: sources/bpf-next/arch/x86/kvm/Makefile

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kvm/Makefile`
Purpose: builds x86 KVM objects, wires in per-feature object lists, generates assembly offset headers, and enforces export-symbol policy.

- Important symbols: aggregate object lists `kvm-y`, `kvm-intel-y`, `kvm-amd-y`; generated header target `kvm-asm-offsets.h`; `ccflags-$(CONFIG_KVM_WERROR)`.
- Build structure: common x86 KVM core plus feature-conditioned objects for TDP MMU, IOAPIC/PIT/PIC, Hyper-V, Xen, SMM, VMX, TDX, SVM, and SEV.
- Dependencies: includes `virt/kvm/Makefile.kvm`; assembly entry objects depend on generated offsets header and pass `-iquote $(obj)`.
- Policy logic: recursive grep-based Make macros fail the build if `EXPORT_SYMBOL_GPL` or `EXPORT_SYMBOL` is used outside an allowlist, forcing internal exports to use `EXPORT_SYMBOL_FOR_KVM_INTERNAL`.
- Integration role: this is both build graph and policy enforcement for x86 KVM subtree hygiene.
- Risks: grep-based export checks are brittle to naming/layout changes but intentionally strict; object ordering matters for final module composition.
- Study notes: the export-check block is the unusual part here; it codifies subsystem boundary rules directly in the build.
