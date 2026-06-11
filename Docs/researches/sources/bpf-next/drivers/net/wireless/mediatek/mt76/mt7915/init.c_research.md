# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/init.c

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/init.c`
Purpose: top-level device initialization and registration, including interface limits, thermal/LED setup, txpower initialization, wiphy capability construction, extra PHY creation, hardware bring-up, and teardown.

Important symbols/configuration: interface combination tables `if_limits/if_comb`; thermal sysfs/cooling-device hooks and hwmon group; LED PWM/blink programming; `__mt7915_init_txpower()` derives channel max power from EEPROM target power, rate/path limits, and chain count; `mt7915_init_wiphy()` sets mac80211/wiphy capabilities, ext features, HT/VHT/HE stream caps, antennas, and optional radar-background feature; `mt7915_mac_init()` seeds per-band MAC defaults; `mt7915_alloc_ext_phy()` and `mt7915_register_ext_phy()` implement DBDC second-phy registration; `mt7915_wfsys_reset()` handles chip-family-specific subsystem reset; `mt7915_register_device()` is the master registration flow; `mt7915_unregister_device()` unwinds it.

Dependencies: mac80211/wiphy/thermal/hwmon/of/LED infrastructure, EEPROM parsing, DMA/MCU/MAC helpers, coredump registration, and mt76 core registration APIs.

Integration role: central orchestrator for the mt7915 family from raw device object to fully registered radio(s).

Risks: init ordering is dense and chip-family dependent; `band_config()` rebinds main PHY to band1 for some single-ADIE MT798x cases; capability exposure is partly derived from EEPROM and partly from silicon heuristics, so wrong EEPROM data affects public wiphy behavior.

Study notes: `register_device()` plus `init_hardware()` is the main control-flow spine; read alongside `eeprom.c`, `dma.c`, and `mac.c`.
