# Research: sources/bpf-next/tools/testing/selftests/vfio/vfio_pci_driver_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/vfio_pci_driver_test.c`
Purpose: end-to-end test of the generic VFIO driver layer atop whichever hardware backend (`dsa` or `ioat`) matches the selected device. Important symbols: fixture sets up mapped memcpy and driver-private regions, computes source/destination IOVAs plus an intentionally unmapped IOVA, calls `vfio_pci_driver_init()`, and tests init/remove cycling, successful memcpy, unmapped source/destination behavior, `send_msi()`, mixed operations, and a 60-second `memcpy_storm`. Integration role: primary consumer of the `vfio_pci_driver_ops` contract. Risks/study notes: some error-path tests intentionally ignore device return values because not all hardware reports unmapped accesses; absence of a matching backend yields `KSFT_SKIP`.
