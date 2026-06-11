# Research: sources/bpf-next/tools/testing/selftests/vfio/lib/vfio_pci_device.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/lib/vfio_pci_device.c`
Purpose: implementation of VFIO PCI device discovery, binding, region mmap, IRQ wiring, and legacy-VFIO vs iommufd setup. Important symbols: IRQ helpers around `VFIO_DEVICE_SET_IRQS`, BAR mapping with `mmap_reserve()` and hugepage-friendly alignment, config-space `pread/pwrite`, sysfs group lookup, legacy group/container setup, cdev+iommufd binding via `VFIO_DEVICE_BIND_IOMMUFD` and `VFIO_DEVICE_ATTACH_IOMMUFD_PT`, and `vfio_pci_device_init()/cleanup()`. Integration role: central runtime bridge from a BDF string to a fully initialized device object plus detected selftest driver. Risks/study notes: mixes global sysfs state, container semantics, and device mmaps; failures can be environmental, kernel-API, or hardware-specific.
