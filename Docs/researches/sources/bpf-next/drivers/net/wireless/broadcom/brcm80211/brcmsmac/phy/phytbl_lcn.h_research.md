# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.h

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.h`
- Purpose: declarations for the LCN PHY table bundles and TX gain-table record format.
- Important symbols: externs for `dot11lcnphytbl_info_rev0`, `dot11lcnphytbl_rx_gain_info_*`, switch-control table descriptors, and `dot11lcnphy_*gaintable_rev0`; `struct lcnphy_tx_gain_tbl_entry` defines the visible per-entry fields `gm`, `pga`, `pad`, `dac`, `bb_mult`.
- Dependencies: includes `<types.h>` and `phy_int.h` for `struct phytbl_info`.
- Integration role: consumers can select prebuilt LCN table sets and TX gain entries without knowing the static-array names in the `.c`.
- Risks: there is no include guard in the visible header. Also, the declared `dot11lcn_sw_ctrl_tbl_info_4313_epa_combo` does not have a matching definition in the provided `.c`, which is a concrete linkage risk within this subset.
- Study notes: this header is small but important because it defines the shape of TX gain entries and names the exported table bundles that other PHY code will request.
