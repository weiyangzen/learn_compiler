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

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/hw.h`

- Purpose: public header for the RTL8821AE hardware-control layer.
- Important symbols/configuration:
  - Declares the driver-facing lifecycle/API entry points: `rtl8821ae_hw_init`, `rtl8821ae_card_disable`, `rtl8821ae_read_eeprom_info`, interrupt control, network type, QoS, beacon programming, rate updates, security, BT init, WoWLAN pattern programming.
  - Exposes two underscore-prefixed beacon helpers, `_rtl8821ae_stop_tx_beacon` and `_rtl8821ae_resume_tx_beacon`, so they are not truly private to `hw.c`.
- Dependencies:
  - Relies on types defined elsewhere: `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `struct rtl_wow_pattern`, `enum nl80211_iftype`, `enum led_ctl_mode`.
  - No local constants or structs are defined here.
- Integration role:
  - Serves as the narrow interface between `hw.c` and the rest of the rtl8821ae subdriver.
  - The export list matches the major operational hooks a core rtlwifi ops table would need.
- Risks:
  - Minimal encapsulation: exposing underscore-prefixed helpers suggests internal implementation details may leak across compilation units.
  - Header contains only declarations, so ABI/usage constraints must be learned from callers and `hw.c`.
- Study notes:
  - Use this file as the index of supported hardware operations.
  - Compare declarations against `hw.c` definitions to spot what is intentionally exported vs file-local static logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.c`

- Purpose: chip-specific software LED control for RTL8821AE and RTL8812AE, plus policy mapping from generic LED events to register writes.
- Important symbols/configuration:
  - Per-chip GPIO/register sequences: `rtl8821ae_sw_led_on/off` and `rtl8812ae_sw_led_on/off`.
  - Policy layer: `_rtl8821ae_sw_led_control` maps `enum led_ctl_mode` to on/off actions, and `rtl8821ae_led_control` suppresses activity LEDs while RF is off for reasons stronger than power-save.
  - Register choices differ by chip: 8821AE primarily manipulates `REG_LEDCFG2`/`REG_LEDCFG1`, while 8812AE chooses LED register by pin and also uses `REG_MAC_PINMUX_CFG` for open-drain mode.
- Dependencies:
  - Uses rtlwifi core helpers/macros from `../wifi.h`, `../pci.h`, local `reg.h`, `led.h`.
  - Depends on `rtlpriv->ledctl.led_opendrain`, `rtlpriv->ledctl.sw_led0`, `rtlhal->hw_type`, and `ppsc->rfoff_reason`.
- Integration role:
  - Called from hardware init and generic LED-control paths to provide user-visible link/power indication.
  - `hw.c`’s `_rtl8821ae_gen_refresh_led_state` and media-status code choose between 8812 and 8821 LED helpers through this module.
- Risks:
  - The 8812 off-path contains a likely bug: in `rtl8812ae_sw_led_off`, `ledreg &= 0xd0` mutates the register address variable rather than `ledcfg`; that would redirect the subsequent write to the wrong register value.
  - LED semantics are hardware-specific and use bitwise magic without symbolic field names, making regressions easy.
  - Only a subset of `ledaction` values have effect; TX/RX/survey/start-to-link are dropped by `_rtl8821ae_sw_led_control`.
- Study notes:
  - Compare 8821 vs 8812 paths side by side; the file intentionally supports both families.
  - If debugging LED behavior, inspect `led_opendrain` handling first because it changes both register choice and pinmux behavior.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/led.h`

- Purpose: LED-control interface for the rtl8821ae subdriver.
- Important symbols/configuration:
  - Declares per-chip raw LED helpers (`rtl8821ae_sw_led_on/off`, `rtl8812ae_sw_led_on/off`) and the generic policy entry point `rtl8821ae_led_control`.
- Dependencies:
  - Depends on external enum/type definitions for `struct ieee80211_hw`, `enum rtl_led_pin`, and `enum led_ctl_mode`.
- Integration role:
  - Lets `hw.c` and other rtlwifi components call into chip-specific LED implementation without knowing register details.
- Risks:
  - No comments on semantics or chip split; callers must know when using raw `sw_led_*` helpers is appropriate versus `rtl8821ae_led_control`.
- Study notes:
  - Read together with `led.c`; the header is a thin declaration layer and carries no extra policy.
