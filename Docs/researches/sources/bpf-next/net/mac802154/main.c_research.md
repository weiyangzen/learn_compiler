# Research: sources/bpf-next/net/mac802154/main.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/main.c`
- Purpose: core subsystem lifecycle for ieee802154 hardware objects, workqueues/tasklet setup, PHY timing configuration, and registration/unregistration.
- Important symbols: `ieee802154_alloc_hw`, `ieee802154_register_hw`, `ieee802154_unregister_hw`, `ieee802154_configure_durations`, tasklet handler.
- Dependencies: `wpan_phy_*`, netdevice/cfg802154 interfaces, workers defined elsewhere (`scan`, `beacon`, RX MAC command, sync TX).
- Integration role: foundation for drivers implementing `struct ieee802154_ops`; alloc/register wires them into the stack and creates the default `wpan%d` interface.
- Risks: registration/unregistration ordering is nontrivial; tasklet/workqueue concurrency must match driver IRQ behavior; symbol duration defaults may stay unset until configured.
- Study notes: duration calculation is page/channel specific and drives SIFS/LIFS timing; unsupported CSMA/frame-retry capabilities are clamped to fixed defaults at registration.
