# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.c

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.c`
- Purpose: reusable DPAA2 MAC/phylink support library used by both Ethernet and switch drivers. It manages DPMAC discovery, phylink/PCS/SerDes setup, link state programming, and MAC statistics retrieval.
- Important symbols: `dpaa2_mac_open/connect/start/stop/disconnect/close` define the MAC lifecycle; `dpaa2_mac_phylink_ops` bridges phylink callbacks into DPMAC link/protocol programming; `dpaa2_mac_setup_stats` and `dpaa2_mac_get_*stats` implement bundled/standard MAC counter access.
- Dependencies/configuration: depends on `dpmac_*` MC APIs, phylink, Lynx PCS, OF/ACPI firmware-node discovery, and optional SerDes PHY control. Feature bits are version-gated (`PROTOCOL_CHANGE`, `STATS_BUNDLE`, `STANDARD_STATS`) based on DPMAC API version.
- Integration role: hides MAC endpoint complexity from upper drivers. `dpaa2-eth.c` uses it for external PHY/backplane-managed links; switch ethtool code reuses the same stats helpers.
- Risks: firmware-node lookup and PCS/SerDes attachment are topology-sensitive and can defer probe; protocol change is only attempted when supported and when a SerDes PHY exists; stats DMA buffers are persistent shared resources, so allocation/cleanup mismatches would leak memory or break reads.
- Study notes: follow `open -> connect -> phylink_* -> start` for bring-up. The distinction between MAC-only links and PHY/backplane links explains why `dpaa2-eth.c` sometimes updates carrier directly and sometimes delegates to phylink.
