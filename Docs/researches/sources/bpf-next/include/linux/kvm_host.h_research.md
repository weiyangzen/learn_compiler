# Research: sources/bpf-next/include/linux/kvm_host.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/kvm_host.h`
Defines the core in-kernel KVM host interface: VM/vCPU structs (`struct kvm`, `struct kvm_vcpu`, `struct kvm_memory_slot`, `struct kvm_memslots`), request bits, guest enter/exit helpers, memslot iteration/lookups, guest memory access APIs, IRQ routing/device hooks, MMU invalidation helpers, and stats descriptors. It depends on generic kernel concurrency/MM (`SRCU`, RCU, xarray, interval/rb trees, MMU notifier, irqfd, dirty ring) plus arch overlays from `<asm/kvm_host.h>` and `<linux/kvm_types.h>`.

Integration-wise this is the central contract between generic KVM code and architecture backends: arch code fills `kvm_arch_*` hooks, generic code manages lifecycle, memslots, guest memory translation, requests, and userspace ABI plumbing. Main risks are memory-ordering and lock-order bugs (`requests`, guest mode transitions, MMU invalidation sequencing, memslot generation handling), stale cached mappings (`gfn_to_pfn_cache`, `last_used_slot`), and config-dependent behavior hidden behind many `#ifdef`s; study the inline barriers/macros (`kvm_make_request`, `mmu_invalidate_retry*`, memslot generation bits) before reading implementations.
