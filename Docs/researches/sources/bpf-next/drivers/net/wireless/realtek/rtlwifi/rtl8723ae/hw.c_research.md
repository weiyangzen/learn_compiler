# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hw.c`
Purpose: main RTL8723AE hardware-control implementation for MAC bring-up, register programming, EEPROM/efuse parsing, interrupt control, media-state changes, security CAM handling, rate-table updates, BT coexist bootstrap, and power transitions.

Important symbols/configuration:
- `rtl8723e_get_hw_reg` / `rtl8723e_set_hw_reg`: large switchboards for `HW_VAR_*` control; they bridge mac80211/rtlwifi ops to MMIO registers and firmware H2C commands.
- `_rtl8712e_init_mac`, `_rtl8723e_hw_configure`, `_rtl8723e_llt_table_init`: core init path. LLT setup programs packet-buffer linked-list pages using `REG_LLT_INIT`, `REG_RQPN*`, `REG_TRXFF_BNDY`.
- `rtl8723e_hw_init`: full startup sequence: disable ASPM, power-on flow parse, firmware download, PHY/MAC/BB/RF config, RF calibration, security enable, BT init, PA bias/voltage tweaks from efuse.
- `_rtl8723e_read_adapter_info`, `_rtl8723e_read_txpower_info_from_hwpg`: decode efuse/EEPROM power tables, channel groups, OEM IDs, thermal/TSSI/regulatory data.
- `_rtl8723e_set_media_status`, `rtl8723e_set_network_type`, `rtl8723e_set_check_bssid`: map interface type/link state into `MSR`, beacon behavior, RCR CBSSID filtering.
- `rtl8723e_set_key`: programs CAM entries for pairwise/group/WEP/AP cases.

Dependencies:
- Heavy use of shared rtlwifi core helpers from included `../wifi.h`, `../pci.h`, `../cam.h`, `../ps.h`, `../efuse.h`, and 8723 common PHY/DM/FW helpers.
- Register constants from `reg.h`; power-sequence tables from `pwrseq.h`.
- Firmware-facing helpers like `rtl8723_download_fw`, `rtl8723e_set_fw_pwrmode_cmd`, `rtl8723e_fill_h2c_cmd`, `rtl8723e_set_p2p_ps_offload_cmd`.

Integration role:
- Backs most entries exposed through `rtl_hal_ops` in `sw.c`.
- Owns the adapter lifecycle from probe-time hardware init through shutdown/card disable.
- Connects PHY/RF config, LED behavior, security, efuse data, and BT coexist state into one device-specific layer.

Risks:
- Very stateful register sequencing; many magic values and order dependencies.
- Several hard-coded addresses outside named macros (`0x369`, `0x45D`, `0x394`, `0x606`, etc.) complicate auditing.
- Many bit/word casts through `u8 *val`/`u16 *val`/`u32 *val`; caller contract must be exact.
- OEM-ID matching and txpower tables are large, branchy, and easy to regress.
- `rtl8723e_suspend` / `rtl8723e_resume` are empty, so suspend behavior relies on higher layers and power-sequence plumbing elsewhere.

Study notes:
- Follow `rtl8723e_hw_init` first; it is the clearest execution spine.
- Then trace `set_hw_reg` cases used by power save, beaconing, and association.
- Tx power path spans EEPROM parsing here plus actual RF write logic in `phy.c`/`rf.c`.
