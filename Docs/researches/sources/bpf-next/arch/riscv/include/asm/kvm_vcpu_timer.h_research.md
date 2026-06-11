# Research: sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_timer.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_timer.h`
Defines KVM guest timer calibration state and per-VCPU timer state, including hrtimer fallback, sstc enablement, and runtime-selected next-event backend. Integration is guest time virtualization and timer CSR handling; the important risk is consistency between `next_cycles`, `next_set`, and whichever backend (`stimecmp` or hrtimer) is active.
