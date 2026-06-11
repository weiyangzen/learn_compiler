# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_ipi.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_ipi.h`
KVM model for virtual IOCSR-based IPIs. It defines the emulated register block offsets, `struct loongarch_ipi`, per-vCPU `ipi_state`, and the registration entry point. Integration is guest SMP interrupt signaling.
