# Research: sources/bpf-next/drivers/leds/leds-wm8350.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-wm8350.c`
Purpose: WM8350 LED driver using a current-sink regulator plus a DCDC rail to implement brightness.

Important symbols/configuration: `wm8350_led_set()` maps the LED class brightness linearly into an index within the nonlinear `isink_cur[]` current table, sets the sink current limit, and enables/disables the two regulators. Platform data provides `name`, `default_trigger`, and `max_uA`.

Dependencies/integration: requires two regulators named `led_isink` and `led_vcc`, plus WM8350-specific platform data from the parent environment.

Risks/study notes: `enabled` state is initialized from the sink regulator only, not both rails. The code uses `BUG_ON()` if current index math goes out of range, which would be fatal rather than gracefully handled.
