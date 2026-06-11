# Research: sources/bpf-next/include/linux/kvm_types.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/kvm_types.h`
Provides shared KVM scalar/address typedefs (`gpa_t`, `gfn_t`, `hpa_t`, `kvm_pfn_t`), export macros for KVM submodules, guest address caches (`gfn_to_hva_cache`, `gfn_to_pfn_cache`), optional MMU preallocation cache, and generic VM/vCPU stats payload structs. It depends on `<asm/kvm_types.h>` for arch extensions and kernel lock types.

This is the low-level type substrate consumed by `kvm_host.h` and implementations. Risk/study points: `gfn_to_pfn_cache` has explicit validity/locking fields that interact with MMU invalidation, and the export macros change symbol visibility depending on `CONFIG_KVM`/`KVM_SUB_MODULES`, which matters for modular builds.
