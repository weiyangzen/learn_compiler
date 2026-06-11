# Research: sources/bpf-next/arch/riscv/kvm/Makefile

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kvm/Makefile`
Build manifest for RISC-V KVM. It includes the generic KVM make fragment, adds `-I $(src)`, builds `kvm.o`, and enumerates component objects such as `aia*`, `gstage`, `vcpu*`, `vm*`, and optional PMU support.

Integration role is compilation ordering and config-driven composition. Study note: the file makes the subsystem shape visible even without the source bodies, especially the split between SBI emulation, VCPU state, timer, MMU, and interrupt-controller support.
