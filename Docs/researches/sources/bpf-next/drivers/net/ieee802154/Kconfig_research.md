# Research: sources/bpf-next/drivers/net/ieee802154/Kconfig

Source group: `group-002682-d96e57826743`
Grouped report: `Docs/researches/groups/group-002682-d96e57826743_research.md`

## `sources/bpf-next/drivers/net/ieee802154/Kconfig`
- Purpose: Kconfig menu for IEEE 802.15.4 network drivers.
- Important symbols/config: top-level `IEEE802154_DRIVERS`; per-driver tristates `IEEE802154_FAKELB`, `AT86RF230`, `MRF24J40`, `CC2520`, `ATUSB`, `ADF7242`, `CA8210`, `MCR20A`, `HWSIM`; optional `IEEE802154_CA8210_DEBUGFS`.
- Dependencies/integration: gates build of each driver behind `IEEE802154_DRIVERS`, `MAC802154`, and transport-specific dependencies like `SPI`, `USB`, `COMMON_CLK`, `DEBUG_FS`.
- Risks: configuration-only, but module availability and debugfs exposure are controlled here. Missing dependency symbols silently remove driver build options.
- Study notes: useful as the authoritative map of which drivers in this directory are selectable and what subsystem prerequisites they expect.
