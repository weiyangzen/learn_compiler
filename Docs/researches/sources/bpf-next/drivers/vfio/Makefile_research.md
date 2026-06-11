# Research: sources/bpf-next/drivers/vfio/Makefile

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/Makefile`
- Purpose: Kbuild manifest for the VFIO core and optional subcomponents.
- Important symbols/config: `vfio-y += vfio_main.o`; optional pieces keyed by `CONFIG_VFIO_DEVICE_CDEV`, `CONFIG_VFIO_GROUP`, `CONFIG_IOMMUFD`, `CONFIG_VFIO_CONTAINER`, `CONFIG_VFIO_VIRQFD`, `CONFIG_VFIO_DEBUGFS`; separate objects for IOMMU backends and subdirectories.
- Dependencies/integration: shows the split between always-built core, legacy container/group path, cdev path, and bus drivers.
- Risks: build-time feature gating can easily hide code paths when debugging runtime behavior.
- Study notes: useful map for understanding which `.c` files participate in a given kernel config.
