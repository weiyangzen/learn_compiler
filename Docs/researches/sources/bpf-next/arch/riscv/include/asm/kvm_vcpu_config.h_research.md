# Research: sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_config.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kvm_vcpu_config.h`
Defines the once-initialized guest virtualization configuration block (`henvcfg`, `hstateen0`, `hedeleg`, `hideleg`) and lifecycle hooks to populate/load it. It is policy/state glue for VCPU capability exposure.
