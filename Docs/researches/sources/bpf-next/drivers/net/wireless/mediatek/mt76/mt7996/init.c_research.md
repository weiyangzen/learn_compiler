# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/init.c

Source group: `group-002843-613ac156e904`
Grouped report: `Docs/researches/groups/group-002843-613ac156e904_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/init.c`
- Purpose: device/PHY bring-up for the mt7996 family. It wires mac80211/cfg80211 capabilities into `wiphy`, initializes thermal/HWMON/LED hooks, derives PHY tx power and HE/EHT capabilities, allocates/registers extra PHYs, and sets up hardware reorder offload (RRO), reset helpers, and overall device registration/unregistration.
- Important symbols/configuration:
  - Interface topology: `if_limits_global`, `if_comb_global`, `if_comb_global_7992`, `if_limits`, `if_comb` define global-radio and per-radio interface constraints; `iftypes_ext_capa` advertises AP/STA ext caps plus MLO/EML fields.
  - Thermal/HWMON: `mt7996_thermal_temp_show/store`, `mt7996_thermal_ops`, `mt7996_thermal_init()` expose sensor values and cooling-device control; store path clamps temperatures to `40C..130C` and enforces a 10C gap between `temp1_crit` and `temp1_max`.
  - LED control: `mt7996_led_set_config()`, `mt7996_led_set_blink()`, `mt7996_led_set_brightness()` program MT LED registers directly.
  - Tx power/capabilities: `__mt7996_init_txpower()`, `mt7996_init_txpower()`, `mt7996_set_stream_vht_txbf_caps()`, `mt7996_init_he_caps()`, `mt7996_init_eht_caps()`, `mt7996_set_stream_he_eht_caps()`.
  - Wiphy/radio setup: `mt7996_init_wiphy()`, `mt7996_init_wiphy_band()` populate queue limits, feature bits, band caps, antenna masks, and per-radio frequency ranges.
  - Core hw bring-up: `mt7996_mac_init()`, `mt7996_txbf_init()`, `mt7996_init_hardware()`, `mt7996_register_device()`.
  - RRO/WED/NPU: `mt7996_rro_hw_init[_v3]()`, `mt7996_wed_rro_init/free/work()`, `mt7996_rro_msdu_page_map_free()` manage DMA-coherent rings/pages and HW register programming for reorder offload.
  - Recovery support: `mt7996_wfsys_reset()` and `mt7996_init_work()`.
- Dependencies:
  - Heavy coupling to `mt76` core helpers (`mt76_wr/rmw/poll`, `mt76_register_device`, queue/radio allocators, WED/NPU helpers).
  - MCU path is central: thermal, txbf, EEPROM, RRO, beacon/radar support, fixed-rate table, and reset-related programming all delegate to `mt7996_mcu_*`.
  - Uses cfg80211/mac80211 structs/macros extensively for iface combinations, HE/EHT/VHT capabilities, DFS state, and wiphy feature exposure.
  - Thermal/HWMON support is conditional on `CONFIG_HWMON`; mesh and WED features are similarly gated by config.
- Integration role:
  - This file is the main bridge from raw silicon variant discovery and DMA/RRO memory setup to a registered `ieee80211_hw`.
  - `mt7996_register_device()` is the top-level entry: initialize hardware, init/register bands/extra PHYs, start NPU/RRO, register mac80211 device, init thermal/debugfs/coredump, queue deferred `init_work`.
  - `mt7996_unregister_device()` unwinds that stack in reverse order.
- Risks:
  - RRO allocation/setup has many branches by chip generation, WED presence, NPU presence, and `hwrro_mode`; mismatched free/init paths are an obvious maintenance hazard.
  - Capability advertisement is partly synthesized from EEPROM/chainmask/current chandef; any mismatch between advertised caps and MCU/firmware support would become a runtime interoperability bug.
  - PHY registration shares TX queues in some chip/topology cases; that is efficient but easy to break if band/HIF assumptions drift.
  - Thermal sysfs writes update software thresholds first, then push to firmware; failures after the local state change can temporarily desync SW/FW policy.
- Study notes:
  - Read top-down as: static capability tables -> thermal/LED helpers -> txpower/cap generation -> wiphy init -> MAC/RRO/hardware init -> device register/unregister.
  - The chip split is mainly `is_mt7996()/is_mt7992()/is_mt7990()`; track those branches because they explain most “why is this register path different?” questions.
  - For RRO, pair this file with RX processing in `mac.c`; this file allocates/programs the offload structures that `mac.c` later consumes.
