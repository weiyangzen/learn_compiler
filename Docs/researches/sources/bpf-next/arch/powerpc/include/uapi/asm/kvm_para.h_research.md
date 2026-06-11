# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/kvm_para.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/kvm_para.h`
Purpose: defines the shared “magic page” structure and feature bits for paravirtualized PPC KVM guests. Dependencies/integration: includes ePAPR hypercall token rules and documents shared-state semantics between host and guest; risk/study note: comments clarify that fields may only be appended, making this struct a forward-compatible ABI block.
