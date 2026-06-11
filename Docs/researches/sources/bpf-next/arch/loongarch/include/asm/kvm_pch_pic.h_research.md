# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_pch_pic.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_pch_pic.h`
KVM virtual PCH PIC model. It defines the MMIO register map, ID/version layout, route/vector tables, interrupt state registers, and the `loongarch_pch_pic` state object, plus setters for routed IRQ/MSI injection. Integration is chipset-style IRQ virtualization beneath EIOINTC/MSI routing.
