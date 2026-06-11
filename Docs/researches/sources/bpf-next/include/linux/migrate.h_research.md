# Research: sources/bpf-next/include/linux/migrate.h

Source group: `group-003784-d3637f64b641`
Grouped report: `Docs/researches/groups/group-003784-d3637f64b641_research.md`

## `sources/bpf-next/include/linux/migrate.h`
Purpose: core memory-migration API surface for page/folio migration, movable driver pages, and device/NUMA migration helpers.

Important symbols/configuration:
- Callback typedefs `new_folio_t` and `free_folio_t` parameterize migration target allocation/freeing.
- `struct movable_operations` defines the driver-facing contract for isolating, migrating, and putting back movable pages.
- Under `CONFIG_MIGRATION`, exports folio/page migration helpers, movable-ops registration, hugepage helpers, and device migration APIs.
- `MIGRATE_PFN_*` flags plus `migrate_pfn_to_page()`/`migrate_pfn()` encode PFN+metadata for device migration APIs.
- `struct migrate_vma` packages HMM/device-memory migration over a VMA range.

Dependencies: depends on MM core headers, mempolicy, hugetlb, folios/pages, VMAs, and conditional config gates (`CONFIG_MIGRATION`, `CONFIG_NUMA_BALANCING`).

Integration role:
- Generic migration path: `migrate_pages`, `migrate_folio`, `alloc_migration_target`.
- Driver-owned movable pages: `set_movable_ops`, `isolate_movable_ops_page`.
- NUMA balancing fallback hooks: `migrate_misplaced_folio_prepare`, `migrate_misplaced_folio`.
- Device/private memory: `migrate_vma_setup/pages/finalize`, `migrate_device_*`.

Risks:
- The header embeds many stubbed fallback implementations returning `-ENOSYS`/`-EAGAIN`; callers must handle both compile-time and runtime feature absence.
- `movable_operations` comments explicitly mention use of `page->lru`; driver misuse can corrupt core VM bookkeeping.
- PFN encoding reserves only certain low bits; any future flag expansion is architecture-sensitive, as the PAE comment notes.

Study notes: the comments are unusually rich and define behavioral contracts more than the prototypes do. They are essential for understanding retriable vs permanent migration failures.
