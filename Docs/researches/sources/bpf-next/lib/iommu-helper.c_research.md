# Research: sources/bpf-next/lib/iommu-helper.c

Source group: `group-003975-9a06bab82bd1`
Grouped report: `Docs/researches/groups/group-003975-9a06bab82bd1_research.md`

## `sources/bpf-next/lib/iommu-helper.c`
- Purpose: allocate a free contiguous area from an IOMMU bitmap while honoring alignment and boundary constraints.
- Important symbols/config: `iommu_area_alloc()` loops with `bitmap_find_next_zero_area()`, rejects spans crossing `boundary_size` via `iommu_is_span_boundary()`, and marks the result with `bitmap_set()`.
- Dependencies: bitmap helpers and `linux/iommu-helper.h` span/boundary logic.
- Integration role: shared helper for IOMMU drivers managing aperture allocation in page-like units.
- Risks: returns `-1` in an `unsigned long`; callers must treat that as failure explicitly. Boundary retry math depends on `shift` and `boundary_size` being coherent.
- Study notes: `size` is decremented before search so the last index is treated as unusable limit.
