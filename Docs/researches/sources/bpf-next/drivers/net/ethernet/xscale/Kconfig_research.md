# Research: sources/bpf-next/drivers/net/ethernet/xscale/Kconfig

Source group: `group-002676-93dd8e7e51fc`
Grouped report: `Docs/researches/groups/group-002676-93dd8e7e51fc_research.md`

## `sources/bpf-next/drivers/net/ethernet/xscale/Kconfig`
- Purpose/integration: enables Intel IXP4xx/XScale Ethernet support and optional IXP46x PTP clock support.
- Important symbols/config: `NET_VENDOR_XSCALE` depends on ARM/IXP4xx/NPE/QMGR stack; `IXP4XX_ETH` selects `PHYLIB`, `OF_MDIO`, `NET_PTP_CLASSIFY`; `PTP_1588_CLOCK_IXP46X` depends on `IXP4XX_ETH` plus PTP clock core availability.
- Study notes/risks: the menu expresses that the Ethernet driver is OF-based and optionally time-stamping capable; the PTP option is boolean, not tristate, which matches the shared-header stub logic in this subset.
