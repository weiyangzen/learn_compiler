# Research: sources/bpf-next/virt/kvm/kvm_mm.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/kvm/kvm_mm.h`
Common KVM MM header that abstracts MMU lock type and exposes PFN-follow / guest_memfd hooks. The main data structure is `struct kvm_follow_pfn`, which carries slot/gfn/HVA plus GUP behavior (`flags`, `pin`, `map_writable`, `refcounted_page`) into `hva_to_pfn()`.

It conditionally defines `KVM_MMU_LOCK*` macros for rwlock-vs-spinlock arch differences, stubs/declares PFN cache invalidation helpers, and gates guest_memfd APIs behind `CONFIG_KVM_GUEST_MEMFD`. Integration role is to keep common code in `kvm_main.c`, `guest_memfd.c`, and `pfncache.c` free of direct `#ifdef` branching.

Study note: the header shows which KVM MM interfaces are intended to be cross-file stable; the `kvm_follow_pfn` comments explain a lot of the safety model around pinning versus temporary refcounting.
