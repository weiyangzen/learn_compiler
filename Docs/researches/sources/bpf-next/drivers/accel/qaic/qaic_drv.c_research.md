# Research: sources/bpf-next/drivers/accel/qaic/qaic_drv.c

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_drv.c`
- Purpose: top-level QAIC PCI/DRM driver: device creation, user open/close, IOCTL table, MHI control-channel registration, MSI/IRQ setup, reset/shutdown/suspend handling, and auxiliary driver registration.
- Important symbols/configuration: device IDs/configs (`aic080_config`, `aic100_config`, `aic200_config`), control protocol version gate (`CNTL_MAJOR=5`, `CNTL_MINOR=0`), module param `datapath_polling`, global user IDA `qaic_usrs`, DRM ioctl table, and PCI error/PM callbacks.
- Dependencies: PCI, DRM accel, MHI controller glue, QAIC control/data/debugfs/RAS/SSR/timesync/Sahara modules, and kernel managed-resource helpers.
- Integration role: constructs `qaic_device`/`qaic_drm_device`, wires together control path and datapath resources, publishes the DRM node only once control firmware is usable, and coordinates teardown/reset across all submodules.
- Risks: user teardown versus reset uses SRCU and krefs extensively, device-online transitions are central to correctness, single-MSI fallback changes interrupt assumptions, and failure paths during probe/remove must leave MHI/DRM state consistent.
