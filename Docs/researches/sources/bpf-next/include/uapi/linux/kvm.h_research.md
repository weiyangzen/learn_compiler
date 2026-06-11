# Research: sources/bpf-next/include/uapi/linux/kvm.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/kvm.h`
- Purpose: primary UAPI for `/dev/kvm`; defines stable ABI for VM/vCPU/device creation, capability probing, memory registration, exits, register access, IRQ routing, stats, and newer confidential-compute or guest-memfd flows.
- Important symbols: `KVM_API_VERSION`, `struct kvm_userspace_memory_region{,2}`, `struct kvm_run`, the `KVM_EXIT_*` enum space, `KVM_CAP_*`, `KVM_REG_*` encoding, `KVM_SET_*`/`KVM_GET_*`/`KVM_CREATE_*` ioctls, dirty-ring types, binary stats types, `kvm_memory_attributes`, `kvm_create_guest_memfd`.
- Dependencies/configuration: pulls generic UAPI headers plus `asm/kvm.h`; many fields/unions are architecture-gated (`__KVM_S390`, `__KVM_HAVE_PIT`, `kvm_sync_regs`, arch debug structs), so layout understanding requires the arch header too.
- Integration role: this is the contract consumed by VMMs such as QEMU/firecracker-style runtimes; almost every KVM interaction starts with `KVM_CHECK_EXTENSION`, then uses the structs and ioctls declared here.
- Risks: extremely ABI-sensitive header with many packed/size-fixed unions and forward-reserved padding; `struct kvm_run` is mmap-shared and TOCTOU-sensitive, reflected by `HINT_UNSAFE_IN_KVM`; userspace must branch on `KVM_CAP_*` before using newer fields like memory attributes, guest_memfd, dirty rings, or stats FDs.
- Study notes: map the header in layers: VM memory model, exit model (`kvm_run`), per-vCPU register APIs, irqchip/device model, then newer features like TDX/SNP/Xen/Hyper-V/statistics. The comments around `emulation_failure`, dirty rings, and stats descriptors are the highest-value ABI commentary.
