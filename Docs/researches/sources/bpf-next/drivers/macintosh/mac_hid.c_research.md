# Research: sources/bpf-next/drivers/macintosh/mac_hid.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/mac_hid.c`
Purpose: key-to-mouse-button emulation for Macintosh systems, exposing sysctl controls under `/proc/sys/dev/mac_hid`.

Important symbols/configuration: global knobs `mouse_emulate_buttons`, `mouse_button2_keycode`, `mouse_button3_keycode`; emulated input device `mac_hid_emumouse_dev`; handler/filter pair `mac_hid_emumouse_handler` / `mac_hid_emumouse_filter`; sysctl toggle handler `mac_hid_toggle_emumouse()`.

Dependencies: input subsystem, sysctl/procfs, slab allocation, keycode constants.

Integration role: when enabled, registers a synthetic mouse device plus an input handler that intercepts chosen key events from all other EV_KEY devices and re-emits `BTN_MIDDLE`/`BTN_RIGHT`.

Risks: global handler affects every matching key device; keycode sysctls are unchecked beyond integer parsing; dynamic enable/disable is serialized, but key remapping changes while active are not specially coordinated.

Study notes: `connect()` explicitly avoids binding to the synthetic device itself; the filter returns `true` for consumed key events, so matching keystrokes are suppressed from downstream handlers.
