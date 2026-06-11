# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/hw.c

Source group: `group-002877-c77c56d32509`
Grouped report: `Docs/researches/groups/group-002877-c77c56d32509_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/hw.c`

- Purpose: main RTL8821AE/RTL8812AE hardware control unit for PCIe rtlwifi. It drives MAC bring-up/shutdown, firmware power-save transitions, WoWLAN suspend/resume paths, interrupt masks, beacon handling, LLT/RQPN queue memory layout, EEPROM/EFUSE parsing, security CAM programming, BT coexist setup, and rate-adaptation programming.
- Important symbols/configuration:
  - Register/queue helpers: `_rtl8821ae_set_bcn_ctrl_reg`, `_rtl8821ae_stop_tx_beacon`, `_rtl8821ae_resume_tx_beacon`, `_rtl8821ae_return_beacon_queue_skb`.
  - Firmware/LPS state: `_rtl8821ae_set_fw_clock_on/off`, `_rtl8821ae_fwlps_enter/leave`, `_rtl8821ae_download_rsvd_page`; these pivot on `rtlhal->fw_ready`, `ppsc->fw_current_inpsmode`, `rtlhal->fw_ps_state`, `HW_VAR_SET_RPWM`, `HW_VAR_H2C_FW_PWRMODE`.
  - HW register API surface: `rtl8821ae_get_hw_reg` / `rtl8821ae_set_hw_reg` implement the driver’s generic `cfg->ops` hooks for MAC/BSSID, RCR, slot/SIFS timing, AMPDU parameters, RPWM, reserved-page download, TSF correction, keepalive H2C, etc.
  - TX/RX buffer topology: `_rtl8821ae_llt_write`, `_rtl8821ae_llt_table_init`, `_rtl8821ae_init_llt_table`, `_rtl8821ae_dynamic_rqpn`; these program LLT rings and RQPN page allocation and are critical for normal mode vs WoWLAN reserved-page mode.
  - Adapter lifecycle: `_rtl8821ae_init_mac`, `_rtl8821ae_poweroff_adapter`, `rtl8821ae_hw_init`, `rtl8821ae_card_disable`.
  - PCIe power/quirk handling: `_rtl8821ae_mdio_read/write`, `_rtl8821ae_dbi_read/write`, `_rtl8821ae_enable_aspm_back_door`, `_rtl8821ae_enable_l1off`, `_rtl8821ae_enable_ltr`, `_rtl8821ae_check_pcie_dma_hang`, `_rtl8821ae_reset_pcie_interface_dma`.
  - EEPROM parsing: `_rtl8821ae_read_power_value_fromprom`, `_rtl8821ae_read_txpower_info_from_hwpg`, `_rtl8812ae_read_amplifier_type`, `_rtl8821ae_read_pa_type`, `_rtl8821ae_read_rfe_type`, `_rtl8821ae_read_adapter_info`, `rtl8821ae_read_eeprom_info`.
  - Rate adaptation: `rtl8821ae_update_hal_rate_table`, `rtl8821ae_update_hal_rate_mask`, `_rtl8821ae_rate_to_bitmap_2ssvht`, `_rtl8821ae_get_ra_shortgi`, `_rtl8821ae_get_ra_rftype`.
  - Security/WoWLAN: `rtl8821ae_enable_hw_security_config`, `rtl8821ae_set_key`, `rtl8821ae_add_wowlan_pattern`.
- Dependencies visible in file:
  - Heavily depends on rtlwifi core abstractions from `../wifi.h`, `../pci.h`, `../cam.h`, `../ps.h`, `../efuse.h`, `../btcoexist/rtl_btc.h`, plus local `reg.h`, `phy.h`, `fw.h`, `dm.h`, `led.h`, `pwrseq.h`.
  - Talks to mac80211 types such as `struct ieee80211_hw`, `struct ieee80211_sta`, `enum nl80211_iftype`.
  - Uses `rtlpriv->cfg->ops` / `intf_ops` virtual hooks as the integration boundary back into the wider driver.
- Integration role:
  - This is effectively the device-specific implementation behind the rtlwifi ops table for the 8821AE family.
  - It bridges generic stack events into register-level behavior: association state to firmware H2C/media reports, scan/AP/STA mode to beacon/MSR bits, station capabilities to RA masks, suspend/resume to WoWLAN and PCIe DMA sequencing.
  - It also handles dual-chip-family branching (`HARDWARE_TYPE_RTL8812AE` vs `RTL8821AE`) in multiple places rather than isolating variants into separate files.
- Risks:
  - Register programming is dense and order-sensitive; many flows rely on magic constants and undocumented timing (`udelay`, `mdelay`, fixed retry loops), so small edits can break bring-up or suspend/resume.
  - Several concurrency-sensitive state bits are shared across firmware power-save paths (`fw_clk_change_in_progress`, `rfchange_inprogress`, timer rescheduling); races are plausible if call ordering changes.
  - `rtl8821ae_bt_reg_init` assigns `reg_bt_sco` twice, so the “None-SCO/SCO/from counter” setting is overwritten by `0`; that looks suspicious in the visible code.
  - `rtl8812ae_sw_led_off` bug is not here, but this file depends on LED helpers and chooses chip-specific LED routines, so LED behavior may diverge silently by chip type.
  - Duplicated/near-duplicated EEPROM helper logic for 8812 vs 8821 paths increases maintenance risk; behavior differences are encoded in bit tests rather than shared abstractions.
  - WoWLAN reconfiguration dynamically rewrites RQPN/LLT and pauses DMA; if recovery is incomplete, post-resume queue corruption is possible.
- Study notes:
  - Trace `rtl8821ae_hw_init` first; it is the top-level bring-up sequence and reveals the subsystem order: ASPM off -> MAC init -> firmware download -> PHY/MAC/RF config -> security -> ASPM on -> BT init -> DM init.
  - Then study `rtl8821ae_set_hw_reg` because many higher-level callbacks funnel through that switch.
  - For suspend/resume understanding, follow `rtl8821ae_card_disable` and `_rtl8821ae_wowlan_initialize_adapter`.
  - For data-path sizing issues, study `_rtl8821ae_dynamic_rqpn` and LLT helpers together.
  - For RF calibration/power origins, map EEPROM offsets consumed in `_rtl8821ae_read_adapter_info` and `_rtl8821ae_read_power_value_fromprom`.
