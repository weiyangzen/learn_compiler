# Research: sources/bpf-next/drivers/iommu/iommufd/io_pagetable.c

Source group: `group-002052-122346127dc6`
Grouped report: `Docs/researches/groups/group-002052-122346127dc6_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/io_pagetable.c`
- Purpose: software IO page-table manager that tracks IOVA intervals, backs them with user/file/dmabuf pages, mirrors them into attached IOMMU domains, supports reserved/allowed ranges, dirty tracking, and in-kernel access/pinning.
- Key symbols: `iopt_alloc_iova()`, `iopt_map_user_pages()`, `iopt_map_file_pages()`, `iopt_map_pages()`, `iopt_unmap_iova()`, `iopt_table_add_domain()/remove_domain()`, `iopt_add_access()/remove_access()`, `iopt_cut_iova()`, `iopt_table_enforce_dev_resv_regions()`.
- Dependencies: interval trees, `double_span` iterator, per-pages helpers from other iopt code, iommu dirty ops, dma-buf/file/user-page backends, and access notification callbacks.
- Integration role: this is the central software representation shared between iommufd IOAS objects, attached domains, and kernel-side access objects.
- Risks: locking is intricate across `domains_rwsem`, `iova_rwsem`, and per-`iopt_pages` mutexes; many comments rely on transient `area->pages == NULL` states during map/unmap setup.
- Behavioral notes: automatic allocation avoids IOVA 0, tries to preserve source alignment to improve large-page chances, and reserves device-specific IOVA holes from `iommu_get_resv_regions()`.
- Sharp edges: unmap may repeatedly notify attached access users until they release pins and warns after many retries; area splitting is intentionally limited and refuses dmabuf-backed mappings or cases where large-page mappings might already exist.
