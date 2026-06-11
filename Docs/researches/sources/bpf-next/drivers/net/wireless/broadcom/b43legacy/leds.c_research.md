# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/leds.c

Source group: `group-002781-d3a530675995`
Grouped report: `Docs/researches/groups/group-002781-d3a530675995_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/leds.c`
Purpose: LED subsystem integration for legacy devices, mapping SPROM LED behavior codes to Linux LED class devices and radio/activity triggers.  
Important symbols/configuration: GPIO bit-twiddling helpers, `b43legacy_led_brightness_set()` callback, register/unregister helpers, `b43legacy_map_led()` behavior mapping, and `b43legacy_leds_init()/exit()` using SPROM GPIO descriptors with vendor-specific fallbacks.  
Dependencies/integration: depends on GPIO MMIO access from `b43legacy.h`, rfkill/radio state, and mac80211 LED trigger names; registered from core init/exit in `main.c`.  
Risks/study notes: LED state intentionally races slightly against radio state for lower locking cost; SPROM `0xFF` fallback behavior is partly hardcoded per vendor, so board quirks are concentrated here.
