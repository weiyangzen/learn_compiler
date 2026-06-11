# Research: sources/bpf-next/virt/kvm/kvm_main.c

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/kvm/kvm_main.c`
This is the central KVM core: VM/vCPU/device fd lifecycle, memslot management, MMU notifier integration, guest memory access helpers, dirty logging, stats/debugfs, ioctl dispatch, I/O bus routing, halt polling, preemption hooks, and optional hardware virtualization enable/disable orchestration. It is the integration hub for almost every subsystem exposed through `/dev/kvm`, VM fds, vCPU fds, and KVM pseudo-devices.

Key subsystems/symbols include VM creation/destruction (`kvm_create_vm()`, `kvm_destroy_vm()`), memslot update machinery (`kvm_set_memory_region()`, `kvm_set_memslot()`, `kvm_swap_active_memslots()`), MMU notifier invalidation (`kvm_mmu_notifier_*`, `kvm_handle_hva_range()`), PFN/HVA translation (`hva_to_pfn()`, `kvm_follow_pfn()`, guest read/write helpers), vCPU run/ioctls (`kvm_vcpu_ioctl()`), device ioctls, stats/debugfs, and module init/exit (`kvm_init()`, `kvm_exit()`). It depends on `kvm_mm.h`, arch callbacks throughout, SRCU/RCU, MMU notifier APIs, debugfs, anon inodes, dirty-ring support, guest_memfd, VFIO bridge, and optional config blocks like `CONFIG_KVM_GENERIC_MEMORY_ATTRIBUTES`, `CONFIG_KVM_GUEST_MEMFD`, `CONFIG_KVM_GENERIC_HARDWARE_ENABLING`.

Major risk areas are lock ordering and lifetime rules: `kvm->lock -> slots_lock -> irq_lock`, plus `slots_arch_lock`, `mmu_lock`, SRCU grace periods, memslot generation invariants, and invalidate begin/end balancing. Study the memslot invalidation dance first, then the MMU notifier path, then guest PFN acquisition and dirty logging; many helpers are safe only under specific lock/RCU/refcount conditions and encode ABI behavior for numerous ioctls.
