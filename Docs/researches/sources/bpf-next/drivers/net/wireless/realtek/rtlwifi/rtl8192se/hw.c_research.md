# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/hw.c

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/hw.c`
- Purpose: main hardware control plane for RTL8192SE: init, shutdown, register get/set dispatch, EEPROM parsing, interrupt control, media-state programming, key programming, rate-table updates, suspend/resume, and RF-kill handling.
- Important symbols/configuration: `rtl92se_hw_init()`, `_rtl92se_macconfig_before_fwdownload()`, `_rtl92se_macconfig_after_fwdownload()`, `rtl92se_set_hw_reg()`, `_rtl92se_read_adapter_info()`, `rtl92se_set_key()`, `rtl92se_gpio_radio_on_off_checking()`.
- Dependencies: almost every subsystem: EFUSE, CAM, PS, PHY, FW, LED, PCI rings, mac80211 state, and SE register macros.
- Integration role: orchestrator for the entire device lifecycle; most other SE files plug into function pointers consumed here or called from here.
- Risks: extensive register programming uses magic values and timing-sensitive delays; several `HW_VAR_*` cases are stubs/no-ops, so unsupported control paths can silently do nothing; EEPROM parsing writes many power tables directly into runtime state with minimal validation.
- Study notes: read `rtl92se_hw_init()` top-down first, then map helper calls; it shows the real init order: MAC pre-FW -> firmware -> MAC post-FW -> MAC/BB/RF tables -> txpower -> security -> DM.
