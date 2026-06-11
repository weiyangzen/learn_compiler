# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_lcn.c

Source group: `group-002790-aab9ff428055`
Grouped report: `Docs/researches/groups/group-002790-aab9ff428055_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_lcn.c`
- Purpose: LCNPHY backend for BCM2064-based hardware. It implements attach/init, radio/baseband/table programming, channel tuning, tx-power control, IQ/LO/RX calibration, temperature/vbat sensing, and RSSI/power estimation.
- Important symbols/configuration: large static hardware tables (`chan_info_2064_lcnphy[]`, `lcnphy_radio_regs_2064[]`, digital filter tables, gain ladders); attach/init entry points (`wlc_phy_attach_lcnphy`, `wlc_phy_init_lcnphy`, `wlc_phy_chanspec_set_lcnphy`); power-control helpers (`wlc_lcnphy_set_tx_pwr_ctrl`, `wlc_lcnphy_set_tx_pwr_by_index`, `wlc_lcnphy_txpower_recalc_target`); calibration flows (`wlc_lcnphy_txpwrtbl_iqlo_cal`, `wlc_lcnphy_rx_iq_cal`, `wlc_lcnphy_periodic_cal`); sensor/RSSI helpers (`wlc_lcnphy_tempsense*`, `wlc_lcnphy_vbatsense`, `wlc_lcnphy_rx_signal_power`).
- Dependencies: uses common PHY helpers from `phy_cmn.c`/`phy_int.h`, BCMA chipcommon/PLL control, D11 shared memory and MAC control, SROM contents (`sprom`), table definitions from `phytbl_lcn.h`, radio register definitions from `phy_radio.h`, and math helpers from `phy_qmath.h` and kernel `cordic`.
- Integration role: fills `pi->pi_fptr` so the common layer can delegate LCN-specific init/cal/chanset/tx-power logic. It also owns `pi->u.pi_lcnphy` and programs firmware-visible tx-power tables in `LCNPHY_TBL_ID_TXPWRCTL`.
- Risks: extremely hardware-specific and register-dense; ordering matters across PHY, radio, MAC, PLL, and SHM writes. Many calibration paths allocate memory with `GFP_ATOMIC` and silently abandon work on failure. Several routines depend on timeouts/polling (`wlc_lcnphy_iqcal_wait`, `wlc_lcnphy_rx_iq_est`, VCO/RC cal) and may leave partial state if hardware misbehaves.
- Study notes: the clearest path is `wlc_phy_attach_lcnphy()` -> `wlc_phy_init_lcnphy()` -> `wlc_phy_chanspec_set_lcnphy()`. For tx power, trace `wlc_phy_txpwr_srom_read_lcnphy()` plus `wlc_lcnphy_tx_pwr_ctrl_init()` and `wlc_lcnphy_set_tx_pwr_ctrl()`. For calibration, compare the full periodic path with the lighter watchdog/temp-based path.
