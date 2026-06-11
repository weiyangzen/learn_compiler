# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/hw.c

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/hw.c`
- Purpose: main RTL8192EE hardware-control implementation for MAC/PCIe bring-up, firmware power-save transitions, EEPROM/efuse parsing, beacon/media-state handling, interrupt mask programming, CAM key programming, and shutdown.
- Important symbols: `rtl92ee_hw_init()` is the top-level bring-up path; `rtl92ee_set_hw_reg()` / `rtl92ee_get_hw_reg()` are the generic register-dispatch entry points; `_rtl92ee_init_mac()` programs DMA rings, queue bounds, descriptor addresses, retry/aggregation defaults; `_rtl92ee_download_rsvd_page()` handles firmware reserved-page beacon download; `_rtl8192ee_read_power_value_fromprom()` and `_rtl92ee_read_txpower_info_from_hwpg()` decode per-band tx power tables from EEPROM.
- Dependencies: uses `rtl_priv`, `rtl_hal`, `rtl_pci`, `rtl_mac`, `rtl_efuse`, `rtl_ps_ctl`; relies heavily on `rtlpriv->cfg->ops` callbacks (`get_hw_reg`, `set_hw_reg`, `led_control`, `get_btc_status`), firmware helpers (`rtl92ee_download_fw`, `rtl92ee_fill_h2c_cmd`, power-mode/media-status commands), PHY/RF init, CAM helpers, efuse reads, and `rtl_hal_pwrseqcmdparsing()`.
- Integration role: this is the rtlwifi hardware-ops layer for the 8192EE PCIe part. It bridges mac80211-facing state changes (`iftype`, beacon interval, QoS, keys, scan/link power state) to concrete MMIO register sequences and firmware H2C commands.
- Risks: many hard-coded register values and timing loops (`udelay`/`mdelay`) make behavior hardware-fragile; power-save clock-change code is lock/state sensitive; `rtl92ee_suspend()` / `rtl92ee_resume()` are empty; `rtl92ee_bt_reg_init()` assigns `reg_bt_sco` twice, which looks like a field mix-up; the autoload-fail 5 GHz default table path writes several defaults to index `[0]` inside a loop, which is suspicious.
- Study notes: track the bring-up order as `rtl92ee_hw_init()` -> MAC init -> FW download -> MAC/BB/RF config -> security/ASPM/BT init; then study `set_hw_reg` switch cases, because most runtime behavior funnels through that dispatcher.
