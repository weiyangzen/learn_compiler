# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.c

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/hw.c`
- Purpose: core MAC/PCI hardware bring-up and teardown, register access dispatch, EEPROM parsing, interrupt control, rate-mask programming, security CAM programming, BT coexist bootstrap, and assorted device policy hooks.
- Important symbols/configuration:
  - Init/power flow: `rtl8723be_hw_init()`, `_rtl8723be_init_mac()`, `_rtl8723be_llt_table_init()`, `_rtl8723be_poweroff_adapter()`, `_rtl8723be_reset_pcie_interface_dma()`.
  - HW register dispatchers: `rtl8723be_get_hw_reg()` and `rtl8723be_set_hw_reg()` implement many `HW_VAR_*` operations, including RPWM/FW-LPS and H2C-triggered actions.
  - EEPROM/board parsing: `_rtl8723be_read_chip_version()`, `_rtl8723be_read_power_value_fromprom()`, `_rtl8723be_read_txpower_info_from_hwpg()`, `_rtl8723be_read_adapter_info()`, `rtl8723be_read_eeprom_info()`.
  - Runtime control: `rtl8723be_update_hal_rate_tbl()`, `rtl8723be_set_network_type()`, `rtl8723be_set_key()`, `rtl8723be_gpio_radio_on_off_checking()`, interrupt helpers, beacon/QoS helpers.
- Dependencies: nearly every subsystem visible in the prompt: firmware (`fw.c`), PHY (`phy.c`), DM, LED, CAM, EFUSE, power-sequence scripts, PCI rings, BT coexistence ops, and shared rtlwifi ops tables.
- Integration role: this is the top-level hardware backend behind mac80211/rtlwifi ops. Other modules tune behavior, but `hw.c` owns sequencing, register plumbing, and per-device configuration/state persistence.
- Risks:
  - Heavy reliance on magic register values and strict ordering; bugs here usually brick init/resume rather than degrade gracefully.
  - Several code paths use polling loops and ad hoc recovery for DMA hang / firmware clock state.
  - EEPROM parsing contains many OEM-specific tables and signed-nibble conversions; easy place for board-specific regressions.
  - Security-key programming branches on mode/key type with direct CAM slot management; subtle correctness issues would affect connectivity/security.
- Study notes: follow `rtl8723be_hw_init()` first, then `rtl8723be_set_hw_reg()` because many other modules call through that dispatcher instead of touching hardware directly.
