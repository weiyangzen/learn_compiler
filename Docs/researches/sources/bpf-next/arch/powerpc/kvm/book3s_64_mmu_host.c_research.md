# Research: sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu_host.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_mmu_host.c`
- Purpose: Host-side shadow hash MMU implementation for 64-bit Book3S PR KVM.
- Important symbols/config:
  - Uses host hash ops (`mmu_hash_ops`) rather than manual HPTE stores.
  - Core mapping/invalidation:
    - `kvmppc_mmu_invalidate_pte()`
    - `kvmppc_mmu_map_page()`
    - `kvmppc_mmu_unmap_page()`
  - Guest-vsid to host-vsid management: `find_sid_vsid()`, `create_sid_map()`.
  - Shadow SLB management: `kvmppc_mmu_next_segment()`, `kvmppc_mmu_map_segment()`, `flush_segment(s)`.
  - Lifecycle: `kvmppc_mmu_init_pr()`, `kvmppc_mmu_destroy_pr()`.
- Dependencies/integration:
  - Consumes guest-visible translation results from `book3s_64_mmu.c`.
  - Uses `kvm->mmu_invalidate_seq`, `kvm->mmu_lock`, HPTE cache helpers, and shadow-vcpu SLB state.
- Risks:
  - Mapping is tightly synchronized with invalidation sequencing; missing a retry path would stale-map guest memory.
  - 64K host-page support changes both VSID handling and HPA low-bit composition.
- Study notes:
  - Compare with the 32-bit host MMU file: same shadowing idea, different host hash APIs and SLB model.
