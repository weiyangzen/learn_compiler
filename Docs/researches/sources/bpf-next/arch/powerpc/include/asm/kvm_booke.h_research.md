# Research: sources/bpf-next/arch/powerpc/include/asm/kvm_booke.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kvm_booke.h`
BookE-side KVM register accessor header. It defines LPID count and `EHPRIV` instruction constants, plus straightforward inline getters/setters for GPR/CR/XER/CTR/LR/PC/FPR, fault address (`fault_dear`), endian decision, and magic-page support. Integration role is the simpler BookE counterpart to Book3S register access APIs. Risk/study note: unlike Book3S, these accessors have no nested dirty/reload side effects, so shared code must not assume uniform behavior across subarchitectures.
