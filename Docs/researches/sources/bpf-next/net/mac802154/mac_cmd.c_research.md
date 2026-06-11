# Research: sources/bpf-next/net/mac802154/mac_cmd.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/mac_cmd.c`
- Purpose: glue MLME operations to mac802154 core, especially start request, MAC parameter access, and LLSEC ops exposure.
- Important symbols: `mac802154_mlme_start_req`, `mac802154_set/get_mac_params`, static `mac802154_llsec_ops`, exported `mac802154_mlme_wpan`.
- Dependencies: cfg802154/mac802154 interfaces, driver ops (`drv_set_*`), `mib.c` security parameter wrappers.
- Integration role: userspace/MLME control flows enter here to update PHY/MAC state and reach LLSEC table operations.
- Risks: PHY fields are written before driver callbacks succeed; partial updates can leave software state ahead of hardware if a later callback fails.
- Study notes: `start_req` also seeds LLSEC params with PAN ID, device HW address, and coordinator addresses.
