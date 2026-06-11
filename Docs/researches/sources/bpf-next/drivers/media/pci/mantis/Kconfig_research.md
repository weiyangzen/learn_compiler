# Research: sources/bpf-next/drivers/media/pci/mantis/Kconfig

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/Kconfig`
- Purpose: Kconfig entries for Mantis/Hopper PCI bridge support.
- Important symbols: `MANTIS_CORE`, `DVB_MANTIS`, `DVB_HOPPER`; frontend `select` lines gated by `MEDIA_SUBDRV_AUTOSELECT`.
- Dependencies: PCI, I2C, DVB core, input/RC infra.
- Integration role: build-time feature gating for the mantis PCI bridge family and its board-specific drivers.
- Risks: frontend selection is implicit when autosel is enabled; otherwise users must ensure dependencies are present.
- Study notes: Hopper support is layered on top of `MANTIS_CORE`, not standalone.
