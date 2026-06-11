# Research: sources/bpf-next/arch/mips/include/uapi/asm/kvm.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/kvm.h`
- MIPS KVM userspace ABI: general register layout, one-reg encoding scheme, timer control registers, FPU/MSA register IDs, and small auxiliary structs.
- Important symbols: `struct kvm_regs`, `KVM_REG_MIPS_*` namespaces, CP0/MAAR IDs, `COUNT_CTL/RESUME/HZ` semantics, FPR/FCR/MSA register IDs, and `struct kvm_mips_interrupt`.
- Risks/study notes: this is virtualization ABI and tooling-critical; the one-reg bit layout is explicitly documented and must remain stable for VMMs.
