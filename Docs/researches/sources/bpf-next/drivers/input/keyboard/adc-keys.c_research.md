# Research: sources/bpf-next/drivers/input/keyboard/adc-keys.c

Source group: `group-002017-656efd325c30`
Grouped report: `Docs/researches/groups/group-002017-656efd325c30_research.md`

## `sources/bpf-next/drivers/input/keyboard/adc-keys.c`
- Purpose: platform/input driver for resistor-ladder buttons read through an IIO voltage channel.
- Important symbols: `struct adc_keys_state`; `adc_keys_poll()` reads the ADC, finds the nearest configured key threshold, and emits key events; `adc_keys_load_keymap()` builds the threshold/keycode map from firmware child nodes.
- Configuration/protocol: firmware properties include `"keyup-threshold-microvolt"`, optional `"poll-interval"`, optional `"autorepeat"`, and child properties `"press-threshold-microvolt"` plus `"linux,code"`. Values are converted from microvolts to millivolts before comparison.
- Dependencies/integration: platform driver with OF match `"adc-keys"`; depends on IIO consumer APIs and input polling (`input_setup_polling()`).
- Risks: nearest-threshold matching has no hysteresis besides the explicit keyup threshold, so close voltages can chatter; ADC read errors forcibly release any pressed key.
- Study notes: the driver is configuration-heavy and code-light; most behavior is determined by firmware thresholds rather than logic in the file.
