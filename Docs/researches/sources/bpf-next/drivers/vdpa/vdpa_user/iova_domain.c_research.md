# Research: sources/bpf-next/drivers/vdpa/vdpa_user/iova_domain.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_user/iova_domain.c`
Purpose: MMU-based software IOTLB and bounce-buffer domain for VDUSE. It manages IOVA allocation, bounce mapping, coherent mappings, mmap exposure of bounce/coherent pages, and synchronization between user/kernel pages and original physical pages.

Important symbols/configuration: `vduse_domain_create()` builds the domain, anon-inode file, two `iova_domain`s, and bounce-map array; `vduse_domain_map_page()/unmap_page()` allocate streaming IOVAs backed by bounce pages; `vduse_domain_alloc_coherent()/free_coherent()` map consistent allocations directly into the IOTLB; `vduse_domain_add_user_bounce_pages()/remove_user_bounce_pages()` swap kernel bounce storage with user-supplied pages; `vduse_domain_mmap_fault()` serves pages to userspace.

Dependencies/integration: relies on `vhost_iotlb`, Linux IOVA allocator, page-copy helpers, anon inodes, and `struct vdpa_map_file` opaque payloads for file-backed mappings. This is the software-IOMMU foundation for VDUSE DMA handling.

Risks: locking is nontrivial (`iotlb_lock`, `bounce_lock`, IOVA allocators); bounce-page sharing across sub-page mappings uses `cmpxchg` and per-segment `orig_phys`, so correctness depends on segment accounting; coherent-page mmap faults assume the backing IOTLB entry still exists; partial user bounce-page mapping is rejected; `vduse_domain_reset_bounce_map()` removes only the special bounce-map IOTLB range.

Study notes: the design splits streaming DMA through a low IOVA bounce region and coherent allocations through a separate direct-mapped IOVA space. The mmap file lets userspace access either bounce or coherent memory by faulting pages from the domain.
