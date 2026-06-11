# Research: sources/bpf-next/drivers/gpu/drm/qxl/Kconfig

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/Kconfig`
- Kconfig entry for the QXL virtual GPU DRM driver.
- `DRM_QXL` depends on `DRM`, `PCI`, and `HAS_IOPORT`; it selects modern DRM/TTM/EXEC helpers plus `CRC32`.
- Integration role: enables the virtualization-oriented KMS driver used with SPICE/QXL guests.
- Risk/study note: help text explicitly warns this is only useful with matching userspace/X.org support, which matches the driver’s legacy/virtualized deployment assumptions.
