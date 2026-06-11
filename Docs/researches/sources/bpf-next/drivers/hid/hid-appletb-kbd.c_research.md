# Research: sources/bpf-next/drivers/hid/hid-appletb-kbd.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-appletb-kbd.c`
- Purpose: Apple Touch Bar mode driver for MacBook Pro Touch Bar devices; switches Touch Bar between `ESC`, `FN`, `SPCL`, and `OFF`, remaps F-keys to media/brightness actions, and manages backlight dim/off on inactivity.
- Important symbols/config: module params `mode`, `fntoggle`, `autodim`, `dim_timeout`, `idle_timeout`; `struct appletb_kbd` holds HID mode field, input handles, backlight device, timer state; sysfs `mode` attribute exposes runtime mode changes.
- Dependencies: HID core (`hid_parse`, `hid_hw_start/open`, `hid_set_field`, `hid_hw_request`), input subsystem with `sparse_keymap`, backlight subsystem via named device `"appletb_backlight"`, separate Apple backlight driver via `MODULE_SOFTDEP("pre: hid_appletb_bl")`.
- Integration role: `probe` locates the output field `HID_USAGE_MODE`, registers an `input_handler` to watch the internal Apple keyboard/trackpad, intercepts Touch Bar HID key events in `appletb_kbd_hid_event`, and temporarily toggles SPCL/FN mode on `KEY_FN`.
- Risks/study notes: relies on product-string matching `"Internal Keyboard"` for companion device detection; backlight lookup failure is non-fatal but changes behavior; `saved_mode/current_mode` interactions across suspend and Fn-toggle are worth tracing if mode restoration bugs appear.
