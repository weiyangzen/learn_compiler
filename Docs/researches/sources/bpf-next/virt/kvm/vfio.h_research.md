# Research: sources/bpf-next/virt/kvm/vfio.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/kvm/vfio.h`
Tiny config gate for VFIO bridge initialization. It exports `kvm_vfio_ops_init()` / `kvm_vfio_ops_exit()` when `CONFIG_KVM_VFIO` is enabled and otherwise provides no-op inline stubs.

Integration role is keeping `kvm_main.c` unconditional around VFIO init/exit. Study note: this header shows VFIO support is optional and intentionally non-fatal to core KVM init.
