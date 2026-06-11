# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.c

Source group: `group-002791-6290cff473b0`
Grouped report: `Docs/researches/groups/group-002791-6290cff473b0_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.c`
- Purpose: static table payloads for LCN PHY initialization/calibration, exported through `struct phytbl_info` descriptors and TX gain tables.
- Important symbols/configuration: many revision/band-specific arrays such as `dot11lcn_gain_tbl_rev0`, `dot11lcn_*_2G`, `dot11lcn_*_5G`, ext-LNA variants, and control tables (`min_sig_sq`, `noise_scale`, `fltr_ctrl`, `ps_ctrl`, `sw_ctrl`, `nf_table`, `spur_tbl`, `unsup_mcs_tbl`, `iq_local_tbl`, `papd_compdelta_tbl`). Exported descriptor sets include `dot11lcnphytbl_info_rev0`, `dot11lcnphytbl_rx_gain_info_*`, and several `dot11lcn_sw_ctrl_tbl_info_*` objects. TX power path data is exposed as `dot11lcnphy_2GHz_gaintable_rev0`, `dot11lcnphy_2GHz_extPA_gaintable_rev0`, and `dot11lcnphy_5GHz_gaintable_rev0`.
- Dependencies: includes `<types.h>` and [`phytbl_lcn.h`](sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.h); uses `ARRAY_SIZE` and `struct phytbl_info` from included headers.
- Integration role: this file is the data source for table-loading code. Each `phytbl_info` entry couples a data pointer with table ID, offset, and element width so a loader can push the right blob into PHY table memory.
- Risks: metadata/data mismatches would be catastrophic for hardware bring-up. The visible subset also shows an interface mismatch: the header declares `dot11lcn_sw_ctrl_tbl_info_4313_epa_combo`, but this `.c` defines `dot11lcn_sw_ctrl_tbl_info_4313_bt_epa` and not the declared `_epa_combo` symbol.
- Study notes: the key abstraction is not the raw arrays but the `struct phytbl_info` wrappers. Read the arrays only after locating which descriptor a caller selects for a chip revision/band/external-LNA combination.
