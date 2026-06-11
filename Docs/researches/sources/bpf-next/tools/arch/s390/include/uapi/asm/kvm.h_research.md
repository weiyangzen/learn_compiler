# Research: sources/bpf-next/tools/arch/s390/include/uapi/asm/kvm.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/s390/include/uapi/asm/kvm.h`
- Purpose: very large s390 KVM UAPI surface, covering storage keys/CMMA, memory operations, interrupt injection/state, protected virtualization commands/info, zpci operations, VM attributes, CPU model feature blocks, register sets, sync-regs layout, and one-reg IDs.
- Important symbols and deps: `struct kvm_s390_mem_op`, `struct kvm_s390_irq`, PV structs (`kvm_pv_cmd`, `kvm_s390_pv_*`), VM CPU model/feature structs, `struct kvm_sync_regs`, and `KVM_REG_S390_*` IDs.
- Integration/risk/study notes: this header mixes classic virtualization, migration, crypto, and UV/protected-guest state. The many unions and reserved areas indicate a forward-compatible ABI that callers must zero/fill carefully.
