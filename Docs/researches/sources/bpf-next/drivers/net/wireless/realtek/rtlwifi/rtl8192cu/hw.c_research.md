# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/hw.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/hw.c`
- Purpose: core CU hardware bring-up, EEPROM parsing, queue/page allocation, security config, media-status handling, register get/set dispatch, rate-mask programming, beacon control, and radio GPIO checks.
- Important symbols: `_rtl92cu_phy_param_tab_init()` selects MAC/BB/RF tables by board type and RF count; `_rtl92cu_read_txpower_info_from_hwpg()` expands EEPROM groups into per-channel power arrays; `_rtl92cu_init_mac()` sequences power-on, LLT, queues, interrupts, EDCA, bandwidth, beacons; `rtl92cu_hw_init()` is full hardware init; `rtl92cu_set_hw_reg()/get_hw_reg()` implement the HAL register API; `rtl92cu_update_hal_rate_mask()` builds 5-byte H2C rate masks; `usb_cmd_send_packet()` is currently a stub that only frees the skb.
- Dependencies: broadest CU dependency hub, using efuse, CAM, power-save, USB transport, shared 8192C PHY/DM/FW helpers, local tables, and local TRX/LED/HW definitions.
- Integration role: central CU hardware backend invoked through `rtl_hal_ops` in `sw.c`; it ties EEPROM contents, USB endpoint setup, MAC/BB/RF init, firmware H2C messaging, and mac80211 state transitions together.
- Risks: many magic register values and long imperative power/reset sequences; `usb_cmd_send_packet()` is explicitly incomplete in comments, so H2C reserved-page behavior may be degraded; `rtl92cu_gpio_radio_on_off_checking()` mixes USB code with PCI-style power-state flags and has complex lock/state flow; some functions are empty (`rtl92cu_update_interrupt_mask()`).
- Study notes: this file is the best entry point for CU lifecycle understanding; follow from `rtl92cu_hw_init()` outward, then inspect `set_hw_reg()` cases that are actually used by higher layers.
