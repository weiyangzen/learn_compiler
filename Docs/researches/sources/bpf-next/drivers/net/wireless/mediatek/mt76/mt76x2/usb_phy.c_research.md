# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_phy.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/usb_phy.c`
Purpose: channel programming and periodic PHY calibration worker for the USB variant.

Important symbols/configuration: `mt76x2u_phy_channel_calibrate()` runs LC/TX LOFT/TXIQ/RXIQC/temp/TX shaping MCU calibrations, conditionally stopping/resuming MAC, then reapplies gain adjustment and EDCCA init; `mt76x2u_phy_calibrate()` is the delayed work callback that chains channel calibration, TSSI compensation, and channel-gain update; `mt76x2u_phy_set_channel()` derives `bw`, `bw_index`, and `ch_group_index` from `cfg80211_chan_def`, updates RX gain, PA/tx delay/txpower, programs band/bandwidth/ext CCA mapping, calls MCU channel/gain init, runs initial RXDCOC/RC/TSSI sequences, seeds AGC registers, and schedules future calibration.

Dependencies: shared MT76x2 PHY helpers, shared mt76x02 PHY/MCU routines, mac80211 channel definitions, and USB MAC stop/resume helpers.

Integration role: main channel-switch path for USB devices; ties EEPROM-derived RX gain and txpower state to per-channel MCU/hardware programming.

Risks: bandwidth/group derivation uses hardcoded channel arithmetic and `WARN_ON` fallback for 80 MHz groups; scan mode skips the deeper calibration tail; many AGC/TSSI defaults are magic constants.

Study notes: this file is the best place to study how bandwidth/channel center frequency feeds both BBP register setup and MCU channel arguments.
