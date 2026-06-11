# Research: sources/bpf-next/drivers/net/phy/icplus.c

Source group: `group-002694-cbbe4ea8f37b`
Grouped report: `Docs/researches/groups/group-002694-cbbe4ea8f37b_research.md`

## `sources/bpf-next/drivers/net/phy/icplus.c`
- Purpose: multi-device PHY driver covering ICPlus `IP175C`, `IP1001`, `IP101A`, and `IP101G`, including switch-like IP175C setup, RGMII delays, APS power-save, MDIX control, optional interrupt-pin muxing, and IP101G error counters.
- Important symbols/config: `ip101a_g_phy_priv` stores RXER/INTR_32 pin selection and counter accumulators. `ip101a_g_probe()` parses firmware properties `icplus,select-rx-error` and `icplus,select-interrupt`. `ip101a_g_has_page_register()` distinguishes IP101A vs IP101G despite shared PHY ID.
- Dependencies: phylib paged register helpers, device property API, ethtool string/stat callbacks, and generic suspend/resume/reset helpers.
- Integration role: multiple `phy_driver` entries share common helpers. `IP175C` init performs a one-time global switch reset/config through raw `mdiobus_*` calls, then fakes fixed 100/full state on LAN ports. `IP101G` exposes custom ethtool stats via page-based counter reads.
- Risks: `ip175c_config_init()` uses a static `full_reset_performed`, so behavior is global across devices and boots only the first encountered instance. Several paths ignore returned values from helper calls after loops. The IP101A/IP101G type probe uses register side effects and assumes safe restore.
- Study notes: the IP101A/IP101G split is the most interesting part: same PHY ID, differentiated by whether page register behavior matches expectations.
