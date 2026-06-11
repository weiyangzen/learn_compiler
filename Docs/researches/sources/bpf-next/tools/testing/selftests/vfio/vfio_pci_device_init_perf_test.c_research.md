# Research: sources/bpf-next/tools/testing/selftests/vfio/vfio_pci_device_init_perf_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/vfio_pci_device_init_perf_test.c`
Purpose: measures parallel `vfio_pci_device_init()` latency across multiple devices and IOMMU modes. Important symbols: global `device_bdfs`, per-thread `thread_args`, a barrier to synchronize start/end windows, and timespec helpers for min/max/avg/wall-time reporting. Integration role: performance/regression signal for setup overhead rather than functional correctness. Risks/study notes: shared `iommu` across threads stresses concurrent container/iommufd setup; measurements include kernel/device variability and are printed, not asserted.
