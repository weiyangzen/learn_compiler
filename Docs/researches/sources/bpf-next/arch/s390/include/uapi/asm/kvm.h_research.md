# Research: sources/bpf-next/arch/s390/include/uapi/asm/kvm.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/kvm.h`
Very large KVM s390 UAPI covering storage keys, CMMA, memops, interrupt injection, PV commands, adapter operations, VM attributes, CPU model/subfunction state, guest debug, sync registers, and register IDs. It is the main virtualization ABI surface; the key study areas are packed command structs, feature-bit namespaces, and how sync state bundles architected CPU state into `struct kvm_sync_regs`.
