# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/vfio_pci_driver.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/vfio_pci_driver.h`
Purpose: generic contract for hardware-specific VFIO selftest drivers. Important symbols: `struct vfio_pci_driver_ops` with `probe/init/remove/memcpy_start/memcpy_wait/send_msi`, and `struct vfio_pci_driver` state with driver-private DMA region and capability limits. Integration role: decouples common tests from specific DMA engines like DSA and IOAT. Risks/study notes: comments define behavioral guarantees, especially around DMA read/write coverage and interrupt generation; backend implementations must honor them precisely.
