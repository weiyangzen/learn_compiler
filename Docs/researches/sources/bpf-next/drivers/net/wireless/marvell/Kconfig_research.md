# Research: sources/bpf-next/drivers/net/wireless/marvell/Kconfig

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/Kconfig`
- Purpose: top-level Marvell wireless menu and subdriver inclusion.
- Important configuration: `WLAN_VENDOR_MARVELL` gate, sub-sourced configs for `libertas`, `libertas_tf`, `mwifiex`, and standalone `MWL8K`.
- Dependencies: `MWL8K` depends on `MAC80211 && PCI`.
- Integration role: build-time feature selection only.
- Risks: none in runtime terms; visibility of downstream configs depends on selecting the vendor menu.
