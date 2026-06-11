# Research: sources/bpf-next/arch/s390/mm/gmap_helpers.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/gmap_helpers.c`
- Purpose: helper routines for guest-memory/KVM gmap interactions with host userspace mappings: drop swapped pages, discard ranges, mark PTEs unused, and disable process-wide COW sharing.
- Important symbols: `gmap_helper_zap_one_page()`, `gmap_helper_discard()`, `gmap_helper_try_set_pte_unused()`, `__gmap_helper_unshare_zeropages()`, and `gmap_helper_disable_cow_sharing()`.
- Dependencies/config: depends on core MM page-table walkers, `softleaf` swap/migration encoding, `zap_vma_range()`, KSM (`ksm_disable()`), and `mm->context.allow_cow_sharing`.
- Integration role: gives s390 guest mapping code precise hooks to reduce swap/COW behavior that conflicts with guest memory semantics.
- Risks: `gmap_helper_try_set_pte_unused()` intentionally uses `spin_trylock()` to avoid mmu_lock/PTL inversion; optimization may be skipped under contention. Zeropage unsharing retries around concurrent MM changes and assumes s390-specific `allow_cow_sharing` contract.
- Study notes: this file is mostly MM contract glue, not full guest mapping logic. The comments document the ordering/deadlock rationale and are essential to understanding why some operations are “best effort”.
