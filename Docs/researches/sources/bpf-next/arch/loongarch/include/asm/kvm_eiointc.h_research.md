# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_eiointc.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_eiointc.h`
KVM virtual external I/O interrupt controller definition. It provides hardware and virtual register maps, feature bits, IRQ/core routing limits, and `struct loongarch_eiointc` with enable/bounce/isr/coreisr/coremap software state. Integration is guest interrupt routing for large IRQ spaces; study the duplicated hardware-style and software bitmaps because both affect delivery semantics.
