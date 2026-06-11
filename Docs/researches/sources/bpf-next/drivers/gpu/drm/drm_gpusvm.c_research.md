# Research: sources/bpf-next/drivers/gpu/drm/drm_gpusvm.c

Source group: `group-001632-d67772fb1a82`
Grouped report: `Docs/researches/groups/group-001632-d67772fb1a82_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_gpusvm.c`
- Purpose: core GPU shared virtual memory infrastructure for DRM, managing MMU interval notifiers, GPU SVM ranges, HMM page faulting, DMA mapping of CPU/devmem pages, eviction, and invalidation-safe teardown.
- Important symbols/configuration: init/fini (`drm_gpusvm_init()`, `fini()`), interval-tree lookup (`drm_gpusvm_notifier_find()`, `drm_gpusvm_range_find()`), range creation/removal (`drm_gpusvm_range_find_or_insert()`, `range_remove()`), page acquisition (`drm_gpusvm_get_pages()`, `range_get_pages()`), invalidation helpers (`range_unmap_pages()`, `range_set_unmapped()`), state inspection (`drm_gpusvm_scan_mm()`, `range_pages_valid()`, `has_mapping()`), and eviction (`range_evict()`). `drm_gpusvm_notifier_invalidate()` is the generic MMU notifier hook.
- Dependencies: HMM/mmu interval notifier APIs, interval trees/RB trees, DMA mapping, device-private/coherent page handling, `drm_pagemap`, and driver-supplied `drm_gpusvm_ops` callbacks for notifier/range allocation and invalidation.
- Integration role: provides the shared MM side of GPU page-fault-driven SVM. Drivers are expected to layer their own fault handler, garbage collector, invalidation response, migration policy, and outer lock around these primitives.
- Risks: correctness depends on strict locking protocol between driver lock and `notifier_lock`; stale HMM sequences, partial unmaps, and mixed system/device page sets are all explicitly handled but easy to misuse. DMA mappings are performed under notifier lock to avoid mapping freed pages; incorrect invalidate paths can break the IOMMU security model.
- Study notes: range sizing is dynamic and constrained by VMA boundaries, notifier granularity, driver chunk sizes, and optional “check CPU pages present” heuristics. The code treats device memory and system memory uniformly at the API level by encoding mapped segments into `drm_pagemap_addr` entries with per-segment order and interconnect provenance.
