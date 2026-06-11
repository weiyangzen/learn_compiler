# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_mdio.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_mdio.c`
- NGBE PHY/phylink glue. It exposes Clause 22/45 MDIO access, sets up phylink, and maps PHY link callbacks into MAC register programming plus VF link notifications.
- Key routines: `ngbe_mdio_init`, `ngbe_mac_link_up`, `ngbe_mac_link_down`, `ngbe_phylink_init`, with special internal-register access for `em_mac_type_mdi`.
- Depends on `phylink`, common MDIO helpers from `wx_hw.h`, PTP reset helpers, and `wx_ping_all_vfs_with_link_status` for propagating PF link events to VFs.
- Risks/study notes: `ngbe_mac_config` is empty, so most link behavior is deferred to link-up/down transitions. Link-up code hardcodes TX config to `WX_MAC_TX_CFG_SPEED_1G` even though it also accepts 10/100 link speeds; that may be intentional MAC encoding but merits checking.
