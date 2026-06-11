# Research: sources/bpf-next/arch/loongarch/include/asm/kvm_para.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kvm_para.h`
LoongArch KVM paravirtual and hypercall ABI. It encodes hypercall vendor/code fields, defines service/debug/user-service hypercalls, steal-time layout, and provides inline wrappers `kvm_hypercall0..5()` using the `hvcl` instruction with fixed argument registers `a0..a5`. Integration is guest-side PV support; risks are strict calling convention dependence and feature gating through `CONFIG_PARAVIRT`.
