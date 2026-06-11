# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio.h`
Purpose: umbrella public header for the shared VFIO selftests library. Important symbols: includes subheaders for assertions, IOMMU, IOVA allocation, PCI device, and driver APIs; declares `vfio_selftests_get_bdf[s]()` and `mmap_reserve()`. Integration role: primary include used by VFIO tests and driver backends. Risks/study notes: public API is intentionally tiny; most behavior lives in included subheaders and `.c` implementations.
