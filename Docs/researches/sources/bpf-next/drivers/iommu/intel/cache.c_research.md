# Research: sources/bpf-next/drivers/iommu/intel/cache.c

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/intel/cache.c`
Purpose: Intel VT-d cache-invalidation and cache-tag tracking layer for IOTLB/DevTLB/PASID invalidation. Important symbols are `struct cache_tag` matching/assignment helpers, `domain_qi_batch_alloc()`, `cache_tag_assign_domain()/unassign_domain()`, PSI alignment in `calculate_psi_aligned_address()`, QI batch builders, and the public flush entry points `cache_tag_flush_range()`, `cache_tag_flush_all()`, and `cache_tag_flush_range_np()`. Dependencies are Intel domain/device-private structures, queued invalidation descriptor builders, PASID support, ATS/device-TLB state, and tracing; integration role is bridging domain mapping changes to the exact set of hardware invalidation commands required per IOMMU unit and per device. Risks/study notes: batching is keyed by IOMMU to reduce syncs, nested domains need both parent and child cache tags, and correctness depends on subtle distinctions between PIOTLB, IOTLB, DevTLB, caching mode, and whether translations are first-stage or nested.
