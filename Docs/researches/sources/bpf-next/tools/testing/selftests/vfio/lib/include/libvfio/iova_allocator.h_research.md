# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/iova_allocator.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/iova_allocator.h`
Purpose: public header for the simple IOVA allocator. Important symbols: `struct iova_allocator` with range cursor state, plus `iova_allocator_init()`, `cleanup()`, and `alloc()`. Integration role: hands tests/device drivers deterministic IOVAs inside allowed ranges reported by the current IOMMU mode. Risks/study notes: allocator only supports monotonically consuming aligned power-of-two chunks; no free/reuse API exists.
