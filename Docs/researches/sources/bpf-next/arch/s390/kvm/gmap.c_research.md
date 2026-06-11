# Research: sources/bpf-next/arch/s390/kvm/gmap.c

Source group: `group-000871-bda5440d6dec`
Grouped report: `Docs/researches/groups/group-000871-bda5440d6dec_research.md`

## `sources/bpf-next/arch/s390/kvm/gmap.c`
Implements guest address-space objects (`gmap`), mapping/unmapping, huge-page linking, dirty/young tracking, storage-key enablement, shadow-gmap creation/invalidation, ucontrol per-vCPU address-space translation, and PV page-destroy walks.

Important symbols/configuration:
- Lifecycle and topology: `gmap_new()`, `gmap_new_child()`, `gmap_add_child()`, `gmap_remove_child()`, `gmap_dispose()`, `gmap_set_limit()`, `s390_replace_asce()`.
- Unmap/aging/dirty sync walkers: `gmap_age_gfn()`, `gmap_unmap_gfn_range()`, `gmap_sync_dirty_log()`.
- Fault handling/linking: `gmap_try_fixup_minor()`, `gmap_link()`, `_gmap_link()`, `gmap_1m_allowed()`.
- Ucontrol support: `gmap_ucas_translate()`, `gmap_ucas_map()`, `gmap_ucas_unmap()`.
- Shadowing and reverse mappings:
  - `gmap_insert_rmap()`, `gmap_protect_rmap()`
  - `gaccess_shadow_fault()` companion logic via `_gmap_handle_vsie_unshadow_event()`
  - `gmap_create_shadow()`, `gmap_unshadow()`, `gmap_find_shadow()`
- Maintenance helpers: `gmap_split_huge_pages()`, `gmap_enable_skeys()`, `gmap_pv_destroy_range()`, `gmap_set_cmma_all_dirty()`.

Dependencies and integration role:
- Heavy consumer of `dat.h` walking/exchange APIs and `faultin.h` page pinning.
- Central owner of `struct gmap` semantics declared in `gmap.h`.
- Serves as the backing implementation for fault resolution (`faultin.c`), guest access shadow faults (`gaccess.c`), and wider KVM mmu invalidation flows.

Risks:
- Child/shadow invalidation is concurrency-heavy: `children_lock`, `host_to_rmap_lock`, `mmu_lock`, and refcounts all interact.
- `s390_replace_asce()` explicitly forbids SEGMENT ASCE replacement because reverse mappings would become stale.
- Huge-page handling is asymmetric: 2G hugepages are hard-disabled here (`gmap_2g_allowed()` returns false), so behavior depends on future implementation.
- Reverse-map storage still uses radix trees; duplicate suppression and teardown correctness are critical.

Study notes:
- Follow three recurring patterns: DAT walk callbacks, atomic entry exchange with notification side effects, and invalidate/retry loops.
- Shadow gmapps are not mere copies: they are protected mirrors that rely on reverse mappings to unshadow on host-table mutations.
- Minor faults are resolved without full fault-in if only young/dirty state needs repair.
