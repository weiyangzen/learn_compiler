# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/hw.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/hw.c`
- Purpose: chip-specific hardware control plane: MAC init, register programming, EEPROM/EFUSE parsing, beacon/interrupt/QoS configuration, security CAM programming, BT coexist init, rate-table/rate-mask programming, and top-level device init/shutdown.
- Important symbols: `rtl92ce_hw_init()` is the main bring-up sequence; `_rtl92ce_init_mac()` programs LLT, DMA rings, clocks, and core MAC registers; `_rtl92ce_read_chip_version()` decodes silicon type and sets `rtlphy->rf_type`; `_rtl92ce_read_txpower_info_from_hwpg()` expands EEPROM/EFUSE power data into per-channel arrays; `rtl92ce_set_hw_reg()`/`rtl92ce_get_hw_reg()` implement the hardware-variable dispatch surface used by generic rtlwifi; `rtl92ce_set_key()` manages CAM entries.
- Dependencies: deep use of shared rtlwifi subsystems (`efuse`, `cam`, `ps`, `fw_common`, `phy_common`, DM, LED, PCI rings), register macros from `reg.h`, and chip cfg ops.
- Integration role: this is the rtl8192ce-specific backbone behind `rtl_hal_ops`: it binds mac80211-facing operations to MMIO programming, firmware commands, EEPROM-derived policy, and PHY calibration.
- Risks: many operations rely on raw magic register sequences and timing; init temporarily reenables IRQs manually; several code paths branch on chip cut/vendor and BT coexist flags; `rtl92ce_set_hw_reg()` is a very large dispatcher with mixed policy/hardware programming, making regressions hard to localize.
- Study notes: the best entry points are `rtl92ce_hw_init()`, `_rtl92ce_read_adapter_info()`, and `rtl92ce_set_hw_reg()`; then trace into common PHY and RF helpers.
