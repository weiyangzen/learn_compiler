# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/vfio_pci_device.h

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/include/libvfio/vfio_pci_device.h`
Purpose: public interface for opening and operating on a VFIO PCI device under test. Important symbols: `struct vfio_pci_device` bundles BDF, FDs, IOMMU, region/IRQ metadata, eventfds, and attached driver; BAR/config read-write helpers; IRQ enable/disable/trigger; `to_iova()` conversion; `vfio_pci_get_cdev_path()`. Integration role: core userspace representation shared by all VFIO tests and hardware backends. Risks/study notes: `msi_eventfds` is sized to the PCI MSI-X qsize maximum, which is large; callers must respect the device-reported count.
