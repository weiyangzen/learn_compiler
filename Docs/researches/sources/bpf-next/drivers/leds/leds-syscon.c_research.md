# Research: sources/bpf-next/drivers/leds/leds-syscon.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-syscon.c`
Purpose: generic “one register bit equals one LED” syscon-backed LED driver.

Important symbols/configuration: `struct syscon_led` holds a parent `regmap`, register `offset`, bit `mask`, and cached boolean `state`. Probe accepts `reg` or legacy `offset`, reads `mask`, applies `default-state`, and wires `syscon_led_set()` to update the bit through `regmap_update_bits()`.

Dependencies/integration: parent must be a syscon device exposing a regmap; binds to OF compatible `register-bit-led`. Built in via `builtin_platform_driver()`.

Risks/study notes: the cached `state` is maintained but not exported via a `brightness_get` callback, so effective state is “best effort.” Only binary LEDs are supported; no blink, PWM, or multibit brightness semantics exist here.
