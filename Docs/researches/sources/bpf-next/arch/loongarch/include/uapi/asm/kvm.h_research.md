# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/kvm.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/kvm.h`
- Purpose/keys: KVM userspace ABI for LoongArch: register structs, `KVM_SET/GET_ONE_REG` namespaces, VCPU/VM feature controls, IOCSR entries, irqchip sizing, and device group IDs.
- Deps/role: contract between KVM kernel implementation and VMMs such as QEMU.
- Risks/notes: extensive ABI surface; bit layouts and register-set encoding are frozen once exposed. Good study target for virtualization support boundaries.
