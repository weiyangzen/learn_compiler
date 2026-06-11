# Research: sources/bpf-next/net/mac80211/led.c

Source group: `group-004091-9f515c90574b`
Grouped report: `Docs/researches/groups/group-004091-9f515c90574b_research.md`

## `sources/bpf-next/net/mac80211/led.c`
- Purpose: LED trigger implementation for RX, TX, association, radio state, and throughput-based blinking.
- Important symbols: `ieee80211_led_assoc()` and `ieee80211_led_radio()` emit simple on/off events; `ieee80211_alloc_led_names()` / `ieee80211_free_led_names()` manage trigger names derived from `wiphy_name()`; `ieee80211_led_init()` / `ieee80211_led_exit()` register/unregister LED triggers; `__ieee80211_create_tpt_led_trigger()` creates the throughput trigger; `ieee80211_mod_tpt_led_trig()` starts/stops the periodic blink timer based on active flags.
- Dependencies/integration: tied to `struct ieee80211_local` LED fields from `ieee80211_i.h`, Linux LED trigger APIs, and callers in interface/main code that toggle radio/idle/work state. Throughput accounting is fed by inline helpers in `led.h`.
- Behavior notes: activate/deactivate callbacks only maintain atomic “enabled” counters; actual LED changes are event-driven. The throughput timer computes traffic delta once per second and selects a blink cadence from the driver-provided blink table.
- Risks: registration failures free the associated name/trigger pointer and silently disable that LED path. TPT blinking is additionally gated on the RADIO active flag to avoid blinking before the radio is logically up.
- Study notes: this file is small but explains why interface idle/restart code manipulates `IEEE80211_TPT_LEDTRIG_FL_*` flags.
