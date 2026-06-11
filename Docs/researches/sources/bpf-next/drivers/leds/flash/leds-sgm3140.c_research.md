# Research: sources/bpf-next/drivers/leds/flash/leds-sgm3140.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/flash/leds-sgm3140.c`
- Purpose: very small GPIO/regulator flash+torch driver for SGM3140-compatible charge-pump parts, using one enable GPIO, one flash GPIO, and a timer-based flash timeout.
- Important symbols/configuration: `struct sgm3140` holds the flash class device, GPIOs, regulator, `enabled` state, and timeout/max_timeout. Flash ops only manage strobe state and timeout; torch mode is represented as plain LED brightness on/off.
- Dependencies/integration: platform driver matched by `"ocs,ocp8110"`, `"richtek,rt5033-led"`, or `"sgmicro,sgm3140"`. One child node supplies `flash-max-timeout-us`. The driver registers a `led_classdev_flash` and optional `v4l2_flash`.
- Risks/study notes: there is no mutex, so GPIO/regulator transitions rely on the LED core’s call discipline and the simple state machine. Timeout is implemented entirely in software by the powerdown timer. Probe error handling manually drops the child fwnode only on failure; success relies on normal ownership flow.
