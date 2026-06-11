# Research: sources/bpf-next/arch/x86/kvm/xen.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/kvm/xen.c`
Implements Xen-on-KVM emulation for x86 HVM guests: shared_info wallclock setup, event channel delivery, runstate accounting, Xen timer emulation, hypercall interception, and VM/vCPU Xen attribute ioctls. Key symbols include `kvm_xen_shared_info_init()`, `kvm_xen_update_runstate_guest()`, `kvm_xen_hypercall()`, `kvm_xen_set_evtchn_fast()`, and the eventfd-backed outbound event channel registry (`struct evtchnfd`, `idr evtchn_ports`); static-key `kvm_xen_enabled` gates fast paths. Dependencies are broad: KVM gfn-to-pfn caches, `srcu`, `hrtimer`, `eventfd`, Xen ABI structs from `<xen/interface/...>`, pvclock helpers, LAPIC IRQ delivery, and userspace exit plumbing through `KVM_EXIT_XEN`. Risks/study notes: the code is heavy on guest ABI layout validation (`BUILD_BUG_ON` for 32/64-bit Xen structs), lock ordering and atomic/non-atomic update paths, and migration consistency; the split-page runstate update path and deferred evtchn pending delivery are the most subtle concurrency pieces.
