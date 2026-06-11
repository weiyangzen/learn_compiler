# Research: sources/bpf-next/arch/powerpc/kvm/book3s_32_mmu_host.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_32_mmu_host.c`
- Purpose: Host-side shadow hash page table management for 32-bit Book3S PR KVM.
- Important symbols/config:
  - Global host HTAB state: `htab`, `htabmask`.
  - Shadow invalidation: `kvmppc_mmu_invalidate_pte()`.
  - Guest-vsid to host-vsid map: `kvmppc_sid_hash()`, `find_sid_vsid()`, `create_sid_map()`.
  - Page mapping pipeline: `kvmppc_mmu_map_page()` allocates shadow HPTEs, inserts them into the host HTAB, and records them in HPTE cache.
  - Segment shadowing: `kvmppc_mmu_map_segment()`, `kvmppc_mmu_flush_segments()`.
  - Lifecycle: `kvmppc_mmu_init_pr()`, `kvmppc_mmu_destroy_pr()`.
- Dependencies/integration:
  - Consumes translated guest PTEs from `book3s_32_mmu.c` and programs real host hash structures/context IDs.
  - Uses shadow vCPU state (`svcpu_get()`), HPTE cache helpers, and architecture context APIs.
- Risks:
  - File explicitly rejects `CONFIG_SMP` and `CONFIG_PTE_64BIT`; assumptions are narrow.
  - Local IRQ masking around PTE writes suggests fragile ordering requirements.
  - VSID pool exhaustion forces full flush and remap.
- Study notes:
  - This is “PR shadow MMU” rather than guest MMU emulation proper.
  - Read together with the 32-bit SR assembly to see how shadow segments get loaded.
