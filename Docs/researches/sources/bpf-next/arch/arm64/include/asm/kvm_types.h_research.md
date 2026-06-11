# Research: sources/bpf-next/arch/arm64/include/asm/kvm_types.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_types.h`
- Purpose: tiny arm64 KVM arch type/config header.
- Key symbols/config: only defines `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE` as 40.
- Integration/risk/study: this feeds generic KVM memory-cache sizing; small but ABI-relevant for allocator expectations.
