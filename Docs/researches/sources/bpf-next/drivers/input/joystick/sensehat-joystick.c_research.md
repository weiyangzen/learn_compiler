# Research: sources/bpf-next/drivers/input/joystick/sensehat-joystick.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/sensehat-joystick.c`
- Purpose: platform driver for the Raspberry Pi Sense HAT joystick, reported as five key events.
- Important symbols/config: `keymap[]` maps hardware bits to `BTN_DPAD_*` and `BTN_SELECT`; IRQ thread `sensehat_joystick_report()` reads `JOYSTICK_SMB_REG` through a parent-provided `regmap`, computes changed bits, and reports only transitions.
- Dependencies/integration: requires a parent device exposing a `regmap`, one platform IRQ, and OF match `"raspberrypi,sensehat-joystick"`. Registers an `EV_KEY|EV_REP` input device.
- Risks/study notes: state tracking is edge-based via `prev_states`; use of `bitmap_xor()`/`for_each_set_bit()` over scalar `unsigned long` is compact but worth checking carefully if key count changes; failed register reads return `IRQ_NONE`, not `IRQ_HANDLED`.
