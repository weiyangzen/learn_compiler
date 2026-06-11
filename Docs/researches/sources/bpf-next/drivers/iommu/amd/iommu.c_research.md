# Research: sources/bpf-next/drivers/iommu/amd/iommu.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/amd/iommu.c`
Purpose: core AMD IOMMU driver implementation for device-table programming, domain lifecycle, TLB/DTE/IRT invalidation, event/PPR/GA interrupt handling, PASID-capable attach flows, and optional IRQ remapping.

Important symbols/configuration:
- Global ops/export points: `amd_iommu_ops`, `amd_iommu_register_ga_log_notifier()`, `amd_iommu_flush_all_caches()`, `amd_iommu_complete_ppr()`.
- DTE programming path: `update_dte256()`, `amd_iommu_update_dte()`, `set_dte_entry()`, `clear_dte_entry()`, `amd_iommu_set_dte_v1()`, `set_dte_gcr3_table()`, `set_dte_passthrough()`.
- Domain/page-table modes: helpers `pdom_is_v2_pgtbl_mode()`, `pdom_is_in_pt_mode()`, `pdom_is_sva_capable()`, allocators `amd_iommu_domain_alloc_paging_v1()`, `amd_iommu_domain_alloc_paging_v2()`, `amd_iommu_domain_alloc_paging_flags()`.
- Flush/command queue: `build_inv_*()`, `iommu_queue_command_sync()`, `iommu_completion_wait()`, `amd_iommu_domain_flush_pages()`, `domain_flush_pages_v1/v2()`.
- Per-device PASID/GCR3 plumbing: `setup_gcr3_table()`, `update_gcr3()`, `amd_iommu_set_gcr3()`, `amd_iommu_clear_gcr3()`.
- IRQ remap under `CONFIG_IRQ_REMAP`: IRTE alloc/update/free, MSI domain hookup, guest-mode/VAPIC helpers, `amd_iommu_create_irq_domain()`.

Dependencies:
- Linux IOMMU core, PCI ATS/PRI/PASID APIs, IRQ domain/MSI infrastructure, ACPI HID matching, generic page-table helpers (`linux/generic_pt/iommu.h`), AMD-specific headers (`amd_iommu.h`, `iommufd.h`), and optional IRQ remapping/PPR/IOPF code compiled elsewhere.
- Uses xarrays, IDA, per-device locks, and MMIO register access to hardware ring buffers and command queues.

Integration role:
- This is the hub for AMD device attach/detach and default/identity/blocked domain behavior.
- It wires iommu core callbacks to AMD hardware semantics, while delegating iommufd hooks to `iommufd.c`, nested flows to `nested.c`, PASID/SVA behavior to `pasid.c`, and page-request handling to `ppr.c`.

Risks:
- DTE updates are correctness-critical: `update_dte256()` relies on exact valid-bit ordering across split 128-bit writes; wrong sequencing can expose transient invalid hardware state.
- Many paths mix device mutexes, domain spinlocks, DTE locks, and command queue locks; lock ordering is subtle.
- Flush completion is mandatory after many invalidations; missed `iommu_completion_wait()` can leave stale translations or interrupt remap cache.
- Alias handling (`clone_aliases()`, `setup_aliases()`) means one logical attach touches multiple device IDs; bugs can produce inconsistent isolation.
- Feature-gated behavior is complex: SNP, dirty tracking, PASID, guest IR, non-present cache, force isolation, and page-table mode all alter attach/flush semantics.

Study notes:
- Read in order: DTE write helpers -> command queue/flush helpers -> attach/detach/device init -> domain allocators -> IRQ remap section.
- Pay attention to how v1, v2, passthrough, and nested/GCR3 paths share the same DTE programming surface.
