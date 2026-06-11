# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.c

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_mac.c`
- Purpose: generic MAC control layer above GMAC/XGMAC backends. It parses firmware config, attaches PHYs, manages MAC addresses/multicast, and exposes unified helpers to AE/DSAF code.
- Important symbols/config: `hns_mac_get_info()` loads OF/ACPI properties like `phy-handle`, `serdes-syscon`, `media-type`, and `mc-mac-mask`; `hns_mac_init_ex()` selects `hns_gmac_config()` vs `hns_xgmac_config()`; `hns_mac_change_vf_addr()` / `hns_mac_set_multi()` bridge MAC operations into DSAF TCAM programming.
- Dependencies/integration: depends on DSAF misc ops, DSAF TCAM helpers, PHY/MDIO APIs, and backend `mac_driver` implementations.
- Risks/study notes: firmware parsing has multiple compatibility paths, including legacy DT without per-port subnodes and ACPI-specific PHY registration. Broadcast/multicast handling is split between MAC registers and DSAF tables. Start/stop has virtualization-aware reference counting via `virt_dev_num`.
