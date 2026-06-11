# Research: sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb-leds.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/rtl8366rb-leds.c`
- Purpose: optional LED-class integration for RTL8366RB port LEDs, exposing per-port/per-group LEDs as Linux LED class devices when configured.
- Important symbols/configuration: `rtl8366rb_led_group_port_mask()` maps LED group/port to register bits; `rb8366rb_get_port_led()` and `rb8366rb_set_port_led()` read/write manual LED state; `rtl8366rb_setup_led()` builds `led_classdev` instances from firmware child nodes; `rtl8366rb_setup_leds()` walks DSA ports and `leds` OF subnodes.
- Dependencies: regmap, LED subsystem, DSA port objects, OF/fwnode properties, and RTL8366RB LED register/macros from `rtl8366rb.h`; depends on `rb8366rb_set_ledgroup_mode()` from the core chip driver.
- Integration role: converts static DT LED descriptions into runtime LED devices, and forces LED groups into manual mode when a user-controlled LED is toggled.
- Risks: manual LED control changes the whole LED group mode shared across ports, so one LED class device can affect hardware-trigger behavior for the entire group; setup performs immediate hardware writes based on default state; error strings swap port/group argument order in at least one path.
- Study notes: useful to pair with `rtl8366rb.h` to understand shared-group semantics and why `realtek,disable-leds` exists in the common probe path.
