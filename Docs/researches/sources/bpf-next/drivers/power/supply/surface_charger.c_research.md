# Research: sources/bpf-next/drivers/power/supply/surface_charger.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/surface_charger.c`
- Purpose/integration: SSAM-backed `POWER_SUPPLY_TYPE_MAINS` driver for 7th-gen Surface AC state; probes matched `SSAM_SDEV(BAT, SAM, 0x01, 0x01)`, registers `ADP1`, and wires SAM battery events into `power_supply_changed()`.
- Key points/risks: `spwr_ac_device` caches `__le32 state` behind `lock`; `ssam_bat_get_sta` gates device presence and `ssam_bat_get_psrc` drives `POWER_SUPPLY_PROP_ONLINE`. Notifier accepts adapter events from any target/instance by design, and `get_property()` refreshes hardware state synchronously, so reads can fail or block on SAM transport.
