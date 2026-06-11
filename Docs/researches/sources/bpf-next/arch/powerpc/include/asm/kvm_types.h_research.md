# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_types.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_types.h`
Very small build/config header defining `KVM_SUB_MODULES` based on whether PR and/or HV Book3S-64 KVM are modular. Integration role is module dependency metadata/configuration sharing. Risk/study note: it is purely preprocessor output, so consumers should not expect runtime behavior.
