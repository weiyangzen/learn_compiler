# Research: sources/bpf-next/drivers/vfio/mdev/Kconfig

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/mdev/Kconfig`
- Purpose: config symbol for mediated device core support.
- Important symbols/config: `CONFIG_VFIO_MDEV` is tristate with no extra prompt here.
- Dependencies/integration: gates the `drivers/vfio/mdev/` core objects.
- Risks: none in-file.
- Study notes: actual user-facing mediated-device behavior lives in the mdev core/sysfs code, not this Kconfig.
