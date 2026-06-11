# Research: sources/bpf-next/arch/x86/kvm/smm.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/smm.h`
- Purpose: defines KVM’s emulated 32-bit and 64-bit SMRAM save-state layouts and the public SMM helper APIs.
- Important symbols: `struct kvm_smm_seg_state_{32,64}`, `struct kvm_smram_state_{32,64}`, `union kvm_smram`, and inline helpers `kvm_inject_smi()` and `is_smm()`.
- Dependencies/integration: layout definitions are consumed directly by `smm.c`; `kvm_inject_smi()` depends on `has_emulated_msr(..., MSR_IA32_SMBASE)` and queues `KVM_REQ_SMI`.
- Risks: these packed structs are effectively ABI data formats written to guest SMRAM; field order and size are critical. The 64-bit layout includes AMD/SVM-specific fields that KVM mostly preserves rather than fully implements.
- Study notes: read this together with the offset assertions in `smm.c`; the comments explain which fields are implemented, ignored, or architecture-specific.
