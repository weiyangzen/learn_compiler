# Research: sources/bpf-next/drivers/vfio/cdx/Kconfig

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/cdx/Kconfig`
- Purpose: enables VFIO support for CDX bus devices.
- Important symbols/config: `CONFIG_VFIO_CDX`, depends on `CDX_BUS`, selects `EVENTFD`.
- Dependencies/integration: this is the config gate for the CDX VFIO driver in `drivers/vfio/cdx/`.
- Risks: none in logic; operational behavior depends on CDX bus presence.
- Study notes: the help text confirms this is the VFIO path for CDX device passthrough.
