# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_dmsintc.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_dmsintc.h`
KVM model for the DMS interrupt controller. It defines controller state (`msg_addr_base/size`, `cpu_mask`) plus per-vCPU `vector_map` storage and declares registration/injection/MSI-delivery functions. Integration is one of several virtual interrupt backends in the LoongArch KVM stack.
