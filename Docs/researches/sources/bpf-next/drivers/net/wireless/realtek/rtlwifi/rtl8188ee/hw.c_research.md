# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.c

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/hw.c`
- Purpose: top-level hardware bring-up and control plane for the PCIe RTL8188EE: MAC init, EEPROM/efuse parsing, firmware-assisted power management, register get/set dispatch, rate-table programming, beacon handling, interrupt control, security CAM setup, RF on/off, and Bluetooth coexist bootstrap.
- Important symbols/configuration: `_rtl88ee_init_mac()`, `rtl88ee_hw_init()`, `rtl88ee_set_hw_reg()`, `rtl88ee_get_hw_reg()`, `_rtl88ee_llt_table_init()`, `_rtl88ee_set_media_status()`, `rtl88ee_update_hal_rate_tbl()`, `_rtl88ee_read_adapter_info()`, `rtl88ee_set_key()`, and BT init helpers.
- Dependencies: almost every subsystem is touched here: `phy.c`, `fw.c`, `dm.c`, CAM/security, efuse, power-sequence parser, PCI rings/descriptors, LED ops, and cfg/intf ops supplied by the broader rtlwifi stack.
- Integration role: this is the chip-specific implementation behind the generic rtlwifi hooks. It orchestrates init order: power sequence -> MAC -> firmware -> PHY/BB/RF -> security -> calibration -> DM.
- Risks: very large switch-based control surface with many magic register writes. Visible suspicious spots include `HW_VAR_ACK_PREAMBLE` using `reg_tmp |= 0xFD` in the “false” branch instead of a clear-mask style operation, `_rtl88ee_set_fw_clock_on()` setting `fw_clk_change_in_progress` to `false` when entering the critical section, and `_rtl88ee_read_adapter_info()` overwriting nonzero `crystalcap` with hardcoded `0x20`.
- Study notes: for orientation, split the file into five domains: power/firmware clocking, generic HW_VAR dispatch, init/EEPROM, rate/security, and BT coexist. `rtl88ee_hw_init()` is the best single entry point to understand subsystem ordering.
