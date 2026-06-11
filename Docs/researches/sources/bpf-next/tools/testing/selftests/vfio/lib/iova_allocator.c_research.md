# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/iova_allocator.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/iova_allocator.c`
Purpose: monotonic allocator over the allowed IOVA ranges returned by `iommu_iova_ranges()`. Important logic: requires `size` to be non-zero and a power of two, advances through sorted ranges, aligns each candidate to `size`, and uses `check_add_overflow()` for boundary safety. Integration role: convenient test-side allocator for DMA regions and intentionally unmapped holes. Risks/study notes: no fragmentation handling or deallocation; it can exhaust ranges quickly in long-lived tests.
