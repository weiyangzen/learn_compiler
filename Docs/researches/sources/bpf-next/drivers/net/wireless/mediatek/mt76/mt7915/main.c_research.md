# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/main.c

Source group: `group-002839-9679b648fb32`
Grouped report: `Docs/researches/groups/group-002839-9679b648fb32_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/main.c`
Purpose: primary `mac80211` ops implementation for MT7915/MT7916/MT798x, covering bring-up/shutdown, interface and station lifecycle, channel/config changes, key management, TX path selection, statistics, TSF control, ethtool exposure, and radar/WED hooks.

Important symbols/configuration: `mt7915_ops` is the integration point exported to `mac80211`. Core lifecycle flows are `mt7915_run()`, `mt7915_start()`, `mt7915_stop()`, and `mt7915_set_channel()`. Interface/peer state is managed through `mt7915_add_interface()`, `mt7915_remove_interface()`, `mt7915_mac_sta_add()`, `mt7915_mac_sta_event()`, and `mt7915_mac_sta_remove()`. OMAC/WCID assignment policy lives in `get_omac_idx()` and `mt76_wcid_alloc()` usage. Runtime behavior is shaped by flags such as `MT76_STATE_RUNNING`, `IEEE80211_CONF_MONITOR`, `IEEE80211_OFFLOAD_ENCAP_4ADDR`, `MT_WCID_FLAG_4ADDR`, and `MT_WCID_FLAG_HDR_TRANS`.

Dependencies: this file is mostly orchestration over `mt76`, `mac80211`, and MCU helpers from `mcu.c`. It calls firmware-facing routines like `mt7915_mcu_add_bss_info()`, `mt7915_mcu_add_sta()`, `mt7915_mcu_set_txpower_sku()`, `mt7915_mcu_set_chan_info()`, and `mt7915_mcu_set_thermal_protect()`, plus MAC/register helpers such as `mt7915_mac_set_timing()`, `mt7915_mac_reset_counters()`, and `mt7915_mac_update_stats()`.

Integration role: this is the driver’s policy layer. It translates `mac80211` callbacks into MCU state updates, WTBL/WCID bookkeeping, delayed watchdog work, and per-band/device behavior for single-band vs DBDC operation. It also bridges WED offload stats and forwarding-path setup back into Linux networking APIs.

Risks and study notes: `mt7915_add_interface()` has a visible partial-failure hazard: after `mt7915_mcu_add_dev_info()` and bitmap updates, a later `mt76_wcid_alloc()` failure returns `-ENOSPC` without rolling back the MCU/device-info change or masks. Many operations assume strict sequencing between `bss_info`, `sta_rec`, and TX/RX offload state; `mt7915_bss_info_changed()` explicitly documents some of that ordering. The file is a good starting point for understanding the control-plane flow before diving into TLV encoding in `mcu.c`.
