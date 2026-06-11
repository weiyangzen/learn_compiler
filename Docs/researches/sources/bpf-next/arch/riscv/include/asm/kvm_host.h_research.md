# Research: sources/bpf-next/arch/riscv/include/asm/kvm_host.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_host.h`
Main KVM arch header defining per-VM and per-VCPU state, exit statistics, guest/host CPU context layouts, interrupt bitmaps, MMIO/CSR decode state, SBI/AIA/PMU/timer/fwft contexts, and request IDs. This is the central ABI between generic KVM core and RISC-V backend; field layout and semantics matter widely for context switch code, register ioctl handling, and guest exit/re-entry behavior.
