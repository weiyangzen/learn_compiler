# Research: sources/bpf-next/include/linux/kvm_dirty_ring.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kvm_dirty_ring.h`
- Purpose: KVM internal dirty-ring interface for tracking guest page dirties in a per-vCPU ring instead of or alongside dirty bitmaps.
- Important symbols/config: `struct kvm_dirty_ring` carries producer/consumer indices, ring size, soft limit, backing array, and an index. `CONFIG_HAVE_KVM_DIRTY_RING` gates real implementation vs stubbed helpers.
- Integration role: KVM code allocates, resets, pushes to, and frees dirty rings through this API; `kvm_dirty_ring_get_page()` supports `vm_operations_struct` access, and `kvm_use_dirty_bitmap()` lets code branch between dirty-tracking modes.
- Risks/study notes: the comment documents `dirty_index` and `reset_index` as free-running counters, so wrap logic lives in implementation. In non-supporting builds, the API mostly degrades to dirty-bitmap mode and stubbed success/`-ENOENT`, so callers must branch on capability rather than assume ring behavior.
