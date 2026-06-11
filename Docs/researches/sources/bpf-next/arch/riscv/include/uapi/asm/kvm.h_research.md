# Research: sources/bpf-next/arch/riscv/include/uapi/asm/kvm.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/uapi/asm/kvm.h`
RISC-V KVM userspace ABI. It defines register structures, ISA/SBI extension ID enums, timer/AIA/device-control structs and register encodings, and device attribute constants for AIA/APLIC/IMSIC virtualization. Integration role is the virtualization userspace API surface; study point is that many enums intentionally differ from host internal extension numbering.
