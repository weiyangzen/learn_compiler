# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_lcn.h

Source group: `group-002790-aab9ff428055`
Grouped report: `Docs/researches/groups/group-002790-aab9ff428055_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_lcn.h`
- Purpose: private state container for the LCNPHY backend.
- Important symbols/configuration: `struct brcms_phy_lcnphy` stores calibration counters, tempsense/TSSI parameters, gain/RSSI tuning fields, tx-power index state, ACI/noise settings, cached board/SROM values, and `struct lcnphy_cal_results`.
- Dependencies: depends on types and constants from internal PHY headers, especially `TXP_NUM_RATES` and `struct lcnphy_cal_results`.
- Integration role: allocated by `wlc_phy_attach_lcnphy()`, attached through `pi->u.pi_lcnphy`, and consumed throughout `phy_lcn.c` to avoid bloating generic state with LCN-only fields.
- Risks: many fields are cached hardware/SROM values with implicit units and valid ranges not documented here, so correct producer/consumer pairing matters. Initialization order is important because calibration and tx-power logic read these fields early.
- Study notes: read this alongside `wlc_phy_txpwr_srom_read_lcnphy()`, `wlc_lcnphy_agc_temp_init()`, and the calibration routines to see which fields are configuration inputs, live state, or cached results.
