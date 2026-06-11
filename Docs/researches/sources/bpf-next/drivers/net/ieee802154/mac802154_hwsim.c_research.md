# Research: sources/bpf-next/drivers/net/ieee802154/mac802154_hwsim.c

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ieee802154/mac802154_hwsim.c`
- Purpose: Richer IEEE 802.15.4 software simulator that models radios, per-radio PIB/filter state, logical links (“edges”), and a generic-netlink control plane.
- Important symbols/config: `struct hwsim_phy`, `struct hwsim_pib`, `struct hwsim_edge`, and `struct hwsim_edge_info` define the simulation model; `hwsim_update_pib()` and `hwsim_hw_receive()` implement filtering/state transitions; `hwsim_genl_family` exposes radio/edge CRUD and LQI control.
- Dependencies/integration: Uses `ieee802154_hw`, RCU for PIB/edge updates, global radio list under mutex, generic netlink multicast notifications, and a platform device to seed initial radios.
- Risks/study notes: Concurrency is the main complexity: RCU list walks, edge mutation, and radio deletion paths deserve careful review; filtering intentionally simulates only part of 802.15.4 semantics; multicast/genl API is the external ABI surface for test tooling.
