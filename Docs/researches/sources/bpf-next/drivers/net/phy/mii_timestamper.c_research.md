# Research: sources/bpf-next/drivers/net/phy/mii_timestamper.c

Source group: `group-002697-22c5d80705b2`
Grouped report: `Docs/researches/groups/group-002697-22c5d80705b2_research.md`

## `sources/bpf-next/drivers/net/phy/mii_timestamper.c`
- Purpose: shared registry for external MII timestamping controllers and per-port `struct mii_timestamper` acquisition/release.
- Important symbols: global `mii_timestamping_devices` list protected by `tstamping_devices_lock`; `register_mii_tstamp_controller()`/`unregister_mii_tstamp_controller()` manage controller lifetime; `register_mii_timestamper()` looks up a controller by OF node and probes a specific channel.
- Dependencies: only depends on the generic MII timestamping API (`struct mii_timestamping_ctrl`, `struct mii_timestamper`) plus core device model lifetime helpers (`get_device`, `put_device`).
- Integration role: decouples MAC/PHY consumers from the actual timestamping controller implementation. Controllers register once; PHY/MAC code later resolves the controller by device tree node and port number.
- Risks: `list_add_tail(&mii_timestamping_devices, &desc->list)` has the arguments reversed versus normal kernel list API usage, which would corrupt the list if this is not a local macro variant; `register_mii_timestamper()` returns `-EPROBE_DEFER` whenever no controller matches, so call sites must distinguish “not present yet” from other failures.
- Study notes: statically embedded PHY `mii_timestamper`s are intentionally excluded from `unregister_mii_timestamper()` by checking `mii_ts->device`.
