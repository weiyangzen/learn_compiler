# Research: sources/bpf-next/drivers/accel/qaic/Kconfig

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/qaic/Kconfig`
- Purpose: build-time enablement for the Qualcomm Cloud AI accelerator DRM driver.
- Important symbols/config: `CONFIG_DRM_ACCEL_QAIC` is tristate; depends on `DRM_ACCEL`, `PCI`, `HAS_IOMEM`, and `MHI_BUS`; selects `CRC32` and `WANT_DEV_COREDUMP`.
- Dependencies: kernel Kconfig infrastructure and MHI subsystem availability.
- Integration role: gates compilation of the `qaic` module and its IOCTL-based accelerator interface.
- Risks: none in code, but coredump and CRC32 are hard-selected once enabled.
- Study notes: help text explicitly frames the driver as PCIe inference workload acceleration.
