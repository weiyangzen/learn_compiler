# Research: sources/bpf-next/drivers/leds/blink/leds-bcm63138.c

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/blink/leds-bcm63138.c`
- Purpose: MMIO platform driver for the Broadcom BCM63138-family LED controller, exposing per-pin LED class devices with hardware blink support.
- Important symbols/configuration: `struct bcm63138_leds` owns the register base and spinlock; `struct bcm63138_led` holds per-LED metadata. Key registers are `BCM63138_*_CTRL`, polarity registers, `SW_DATA`, and the per-bank flash/brightness registers. Brightness is capped at `BCM63138_MAX_BRIGHTNESS = 9`.
- Dependencies/integration: DT-compatible `"brcm,bcm63138-leds"`; child nodes provide `reg` and optional `active-low`. LEDs register through `devm_led_classdev_register_ext()`, use pinctrl default states, and rely on the generic LED class callbacks `brightness_set` and `blink_set`.
- Risks/study notes: blinking only supports a small discrete set of equal on/off delays; unsupported periods return `-EINVAL`. Initialization writes controller-global polarity/state registers and disables HW LED ownership, so the driver assumes exclusive control. No explicit duplicate-pin detection across child nodes is visible. Register field math uses `fls(BCM63138_LEDS_PER_REG - 1)` to derive the bank index; that works for 8 LEDs/register but is worth checking if the hardware model ever changes.
