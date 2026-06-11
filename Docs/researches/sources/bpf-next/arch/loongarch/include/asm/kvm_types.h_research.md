# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_types.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_types.h`
Single KVM arch constant header. It sets `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE` to 40 for the generic KVM MMU cache allocator. Integration is small but ABI-relevant for memory-cache sizing.
