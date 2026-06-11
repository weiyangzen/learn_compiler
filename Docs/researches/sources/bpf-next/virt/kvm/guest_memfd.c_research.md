# Research: sources/bpf-next/virt/kvm/guest_memfd.c

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpf-next/virt/kvm/guest_memfd.c`
Implements KVM guest memory file support: a pseudo-filesystem-backed `guest_memfd` object whose inode models underlying guest-private/shared storage and whose per-open `struct gmem_file` tracks one VM view plus memslot bindings. Core paths are creation (`kvm_gmem_create()` / `__kvm_gmem_create()`), bind/unbind (`kvm_gmem_bind()`, `kvm_gmem_unbind()`), page acquisition (`kvm_gmem_get_folio()`, `kvm_gmem_get_pfn()`), invalidation around hole-punch/error/remove, and optional populate/mmap support behind config knobs.

Important state is split between `struct gmem_inode` (`policy`, `gmem_file_list`, `flags`) and `struct gmem_file` (`kvm`, `bindings` xarray). Integration points are KVM MMU invalidation (`kvm_mmu_invalidate_begin/end`, `kvm_mmu_unmap_gfn_range`, remote TLB flush), VFS/pseudo-fs plumbing, NUMA shared policy APIs, and arch hooks such as `kvm_arch_gmem_prepare()`, `kvm_arch_gmem_invalidate()`, `kvm_arch_gmem_prepare/populate`.

Risks and study points: binding lifetime is subtle and relies on `slots_lock`, invalidate locks, `get_file_active()`, and RCU-like file ref semantics to avoid races with close/unbind; huge folios are mostly not supported yet despite some forward-looking alignment logic; user mappings are allowed only for `GUEST_MEMFD_FLAG_INIT_SHARED`, and poisoned/error folios deliberately invalidate SPTEs without truncating storage so later access policy is deferred to KVM/userspace.
