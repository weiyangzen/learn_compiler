# Research: sources/bpf-next/arch/riscv/include/asm/kvm_aia.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_aia.h`
Defines KVM’s guest Advanced Interrupt Architecture state for VMs and VCPUs, static availability key, CSR save areas, device ops, and a large API surface for IMSIC/APLIC injection, save/restore, attr handling, and CSR emulation. This header is the interrupt-virtualization contract; risks are high because structure fields like IMSIC addresses, hart indices, and CSR snapshots are consumed across KVM, irqchip, and SBI paths.
