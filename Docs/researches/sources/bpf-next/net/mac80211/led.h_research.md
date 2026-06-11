# Research: sources/bpf-next/net/mac80211/led.h

Source group: `group-004091-9f515c90574b`
Grouped report: `Docs/researches/groups/group-004091-9f515c90574b_research.md`

## `sources/bpf-next/net/mac80211/led.h`
- Purpose: public/internal LED helper header with fast inline hooks and build-time stubs.
- Important symbols: `ieee80211_led_rx()` and `ieee80211_led_tx()` do one-shot blink notifications; `ieee80211_tpt_led_trig_tx()` / `_rx()` accumulate byte counters; all non-inline management functions are declared under `CONFIG_MAC80211_LEDS` and become empty stubs otherwise.
- Dependencies/integration: includes Linux LED APIs and `ieee80211_i.h`; fast-path code can call these helpers without caring whether LED support is compiled in.
- Risks: throughput counter updates assume `local->tpt_led_trigger` is valid whenever `tpt_led_active` is nonzero; that pairing is established by `led.c` init/exit.
- Study notes: this header shows that LED support is designed to be zero-cost when disabled and very cheap when enabled.
