# Research: sources/bpf-next/include/linux/davinci_emac.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/davinci_emac.h`
- Purpose: platform-data header for TI DaVinci EMAC/MDIO support.
- Important symbols/config: `struct mdio_platform_data` with `bus_freq`; `struct emac_platform_data` with MAC address, register offsets, RAM layout, PHY selection string contract, RMII/version flags, and interrupt enable/disable hooks; enum `EMAC_VERSION_{1,2}`.
- Dependencies/integration: legacy non-DT platform integration point for DaVinci Ethernet drivers; depends on Ethernet address sizing (`ETH_ALEN`) and optionally NVMEM consumer support.
- Risks/study notes: `phy_id` uses a string protocol with three modes (`NULL`, empty string, `"bus:addr"`), so callers must preserve that exact semantic distinction. Raw offsets/addresses imply tight coupling to SoC memory maps and driver expectations.
