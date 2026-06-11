# Research: sources/bpf-next/drivers/leds/blink/leds-lgm-sso.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/blink/leds-lgm-sso.c`
- Purpose: combined LED/GPIO driver for Intel Lightning Mountain SSO hardware, supporting software-driven outputs, hardware blink, and optional hardware-triggered LEDs.
- Important symbols/configuration: `struct sso_led_priv` owns the shared regmap, clocks, frequency tables, GPIO chip, and LED list. `struct sso_led_desc` captures per-node DT policy such as `hw_blink`, `hw_trig`, default trigger, retain-state flags, and blink rate. Core register handling centers on `SSO_CON0..3`, `SSO_CPU`, blink tables, and per-pin `DUTY_CYCLE()`.
- Dependencies/integration: DT-compatible `"intel,lgm-ssoled"`; regmap comes from `syscon_node_to_regmap()`. The driver both registers LED class devices and exposes a `gpio_chip`, so unused SSO pins can act as GPIO outputs. LED nodes are read from a named child container `ssoled`.
- Risks/study notes: the implementation mixes GPIO and LED ownership with a software allocation bitmap, so overlapping DT/GPIO usage is a key study point. The driver manually calls `regmap_exit()` on a syscon-derived regmap, which is atypical because syscon regmaps are shared objects rather than private allocations. `sso_led_pin_blink_off()` looks non-obvious for group 0 and merits close hardware-spec comparison. Frequency selection rounds aggressively to supported bins and can silently clamp to the highest entry.
