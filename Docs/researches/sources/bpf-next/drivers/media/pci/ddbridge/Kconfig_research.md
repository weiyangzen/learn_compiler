# Research: sources/bpf-next/drivers/media/pci/ddbridge/Kconfig

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/Kconfig`
Purpose: Kconfig entries for the Digital Devices `ddbridge` PCIe bridge driver and optional default MSI behavior.

Important symbols/configuration: `DVB_DDBRIDGE` tristate depends on `DVB_CORE && PCI && I2C`; extensive `select` list for frontend/tuner helpers under `MEDIA_SUBDRV_AUTOSELECT`; `DVB_DDBRIDGE_MSIENABLE` bool depends on `PCI_MSI`.

Dependencies: kernel Kconfig system and selected media frontend drivers.

Integration role: controls whether `ddbridge.o` and its CI/I2C/frontends build, and whether MSI is the default runtime behavior.

Risks: help text explicitly warns MSI can trigger bridge I2C errors with some SATA controllers; automatic `select`s expand the build/runtime footprint.

Study notes: this file is purely build-time policy, not runtime code.
