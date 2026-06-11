# Research: sources/bpf-next/drivers/vfio/mdev/Makefile

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/mdev/Makefile`
- Purpose: Kbuild manifest for the mediated device core.
- Important symbols/config: `mdev-y := mdev_core.o mdev_sysfs.o mdev_driver.o`.
- Dependencies/integration: all three units are always included when `CONFIG_VFIO_MDEV` is enabled.
- Risks: none in logic.
- Study notes: good quick map of where registration, bus binding, and sysfs live.
