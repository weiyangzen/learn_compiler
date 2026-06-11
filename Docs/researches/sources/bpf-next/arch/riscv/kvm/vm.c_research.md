# Research: sources/bpf-next/arch/riscv/kvm/vm.c

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/kvm/vm.c`
- Purpose and integration: VM-level RISC-V KVM hooks for creation/destruction, IRQ routing, capability queries, and GPA-bits reconfiguration. It ties MMU, AIA interrupt controller, and guest timer setup into VM lifecycle.
- Key symbols/config/deps/risks: `kvm_arch_init_vm()` allocates guest stage page tables, initializes VMID state, AIA, and guest timer; `kvm_vm_ioctl_enable_cap()` handles `KVM_CAP_RISCV_MP_STATE_RESET` and `KVM_CAP_VM_GPA_BITS`. Study the lock ordering comment (`kvm->lock -> kvm->slots_lock`) and the restriction that GPA-bits changes require no vCPUs and empty memslots.
