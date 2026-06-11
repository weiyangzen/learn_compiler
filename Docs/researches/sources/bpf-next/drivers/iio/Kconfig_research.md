# Research: sources/bpf-next/drivers/iio/Kconfig

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/Kconfig`
- Purpose: top-level Kconfig menu for the Industrial I/O subsystem.
- Important symbols/configuration: `IIO` gates the subsystem; feature toggles include `IIO_BUFFER`, `IIO_CONFIGFS`, `IIO_TRIGGER`, `IIO_SW_DEVICE`, `IIO_SW_TRIGGER`, `IIO_TRIGGERED_EVENT`, `IIO_BACKEND`, and `IIO_CONSUMERS_PER_TRIGGER`.
- Dependencies/integration: conditionally pulls in many per-domain submenus via `source "drivers/iio/.../Kconfig"`; `IIO_BUFFER` selects `DMA_SHARED_BUFFER`, `IIO_CONFIGFS` selects `CONFIGFS_FS`, `IIO_TRIGGERED_EVENT` selects `IIO_TRIGGER`.
- Risks/study notes: this file defines the subsystem feature graph more than driver behavior; enabling buffer/trigger support changes which core objects get built and which submenus become meaningful.
