# Research: sources/bpf-next/drivers/platform/arm64/lenovo-thinkpad-t14s.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/arm64/lenovo-thinkpad-t14s.c`
Lenovo ThinkPad T14s EC driver: it uses a custom I2C+regmap transport to expose chassis LEDs, keyboard backlight, audio mute LEDs, sparse-keymap hotkeys, and modern-standby sequencing. Important symbols are the EC command/register/event constants, `t14s_ec_regmap_bus`, LED helpers (`t14s_led_*`, `t14s_kbd_bl_*`), `t14s_keymap`, and `t14s_ec_irq_handler()`. It integrates with regmap, LED class, sparse-keymap input, PM, and threaded IRQs. Risks/study notes: `brightness_get`-style helpers return negative errors through `enum led_brightness`-typed functions, which is awkward for callers; many EC events are logged only, not surfaced; wakeup is intentionally disabled because event masking is unsupported.
