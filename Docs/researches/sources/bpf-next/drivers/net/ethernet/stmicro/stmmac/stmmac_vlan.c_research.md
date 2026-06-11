# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.c`
- Purpose: MAC-side VLAN filtering, insertion-mode control, RX tag extraction, and hash/perfect-filter programming for stmmac variants.
- Important symbols: `vlan_add_hw_rx_fltr()`, `vlan_del_hw_rx_fltr()`, `vlan_restore_hw_rx_fltr()`, `vlan_update_hash()`, `vlan_enable()`, `vlan_rx_hw()`, `vlan_set_hw_mode()`, plus variant op tables `dwmac_vlan_ops`, `dwxlgmac2_vlan_ops`, `dwxgmac210_vlan_ops`.
- Hardware behavior: supports both single-filter hardware and extended indexed filter tables; hash mode and perfect-match mode are encoded through `VLAN_TAG`/`VLAN_TAG_DATA` programming.
- Dependencies: MMIO register access, `struct mac_device_info` contents like `num_vlan`, `vlan_filter`, `pcsr`, descriptor callbacks, and polling helper `readl_poll_timeout()`.
- Integration role: supplies `stmmac_vlan_ops` implementations chosen by MAC generation, and exposes `stmmac_get_num_vlan()` to derive filter-table size from `HW_FEATURE3`.
- Risks: add/delete ignores `proto` in the actual filter encoding, so CVLAN/SVLAN distinction is largely handled by mode bits rather than per-entry storage. Runtime programming is conditional on `netif_running()`, so software state may diverge from hardware until interface up/restore.
- Study notes: XGMAC variants must also toggle `XGMAC_PACKET_FILTER.VTFE`; regular DWMAC uses `VLAN_TAG` state alone. RX path only attaches `ETH_P_8021Q` tags from descriptors.
