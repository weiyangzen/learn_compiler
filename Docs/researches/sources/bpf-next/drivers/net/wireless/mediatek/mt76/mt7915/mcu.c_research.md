# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mcu.c

Source group: `group-002839-9679b648fb32`
Grouped report: `Docs/researches/groups/group-002839-9679b648fb32_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/mcu.c`
Purpose: firmware protocol engine for MT7915-family chips. It handles firmware download/ownership, MCU message transport, unsolicited event dispatch, and nearly all TLV serialization for BSS, station, rate control, beacon offload, thermal/DFS/txpower, calibration, and WED-related commands.

Important symbols/configuration: firmware image selection is centralized in `fw_name()` / `fw_name_var()`, keyed by chip ID and ADIE SKU. Transport hooks are `mt7915_mcu_send_message()`, `mt7915_mcu_parse_response()`, and `mt7915_mcu_rx_event()`. Major state builders are `mt7915_mcu_add_bss_info()`, `mt7915_mcu_add_sta()`, `mt7915_mcu_add_rate_ctrl()`, `mt7915_mcu_add_beacon()`, and `mt7915_mcu_add_inband_discov()`. Bring-up is `mt7915_mcu_init_firmware()` / `mt7915_mcu_init()`. Runtime control spans `mt7915_mcu_set_chan_info()`, `mt7915_mcu_set_txpower_sku()`, `mt7915_mcu_set_thermal_throttling()`, `mt7915_mcu_rdd_background_enable()`, and `mt7915_mcu_set_obss_spr_*()`.

Dependencies: strong dependence on `mt76_connac` MCU helpers, `mac80211` capability structures, cfg80211 channel/BSS iteration, EEPROM/calibration helpers, and low-level MAC/register helpers. The file also depends on ABI structs/constants from `mcu.h` and chip policy/state from `mt7915.h`.

Integration role: this is the driver/firmware boundary. `main.c` decides when state changes happen; `mcu.c` encodes the exact wire format and chooses whether commands go to WM or WA queues. It also feeds firmware-originated async events back into cfg80211/mac80211 via radar, CSA, color-change, and thermal notifications.

Risks and study notes: TLV ordering is explicitly firmware-dependent in several places, especially `mt7915_mcu_add_sta()`. Timeout handling in `mt7915_mcu_parse_response()` escalates directly into device recovery by setting `MT76_MCU_RESET` and queueing `reset_work`, so message latency bugs become reset behavior. There is a likely field overwrite bug in `mt7915_mcu_sta_he_tlv()`: `he->dcm_rx_max_nss` is assigned twice, and the second assignment uses `CAP8_DCM_MAX_RU_MASK`, which suggests a different destination field may have been intended. For repeater/MUAR paths, `mt7915_mcu_add_bss_info()` issues MUAR config calls without checking their return values before continuing.
