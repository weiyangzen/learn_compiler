# Research: sources/bpf-next/drivers/leds/rgb/leds-pwm-multicolor.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/rgb/leds-pwm-multicolor.c`
Purpose: multicolor LED driver that groups several PWM outputs under one multicolor LED class device.

Important symbols/configuration: `pwm_mc_led` embeds `led_classdev_mc`, a mutex, and one `pwm_led` per color; `led_pwm_mc_set()` computes per-channel duty from `led_mc_calc_color_components()`, honors `active-low`, and keeps PWMs enabled except during LED suspend. Probe requires a `multi-led` node with `max-brightness` and per-color PWM child nodes.

Dependencies/integration: PWM consumer API, multicolor LED class, OF compatible `pwm-leds-multicolor`, and child properties `color` plus optional `active-low`.

Risks/study notes: like the mono PWM driver, this deliberately avoids disabling PWMs to preserve inactive level semantics, so suspend is the only true off path at the PWM layer. No pattern/blink offload is implemented beyond direct brightness control.
