# Research: sources/bpf-next/drivers/hid/hid-lg.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lg.c`
- Purpose: central Logitech HID quirk driver for “special” devices: unusual keyboards/remotes, SpaceNavigator-style descriptor fixes, wheels/joysticks, and force-feedback-capable hardware delegated to submodules.
- Important symbols/config: quirk bitmask defines behavior (`LG_RDESC`, `LG_WIRELESS`, `LG_FF4`, etc.); large static replacement report descriptors fix several wheel devices; `lg_report_fixup()` swaps descriptors or patches descriptor bytes; `lg_input_mapping()` / `lg_input_mapped()` correct key mappings and field semantics; `lg_probe()` parses, starts HID, applies quirks, performs Wii-wheel setup, and calls `lgff_init()`, `lg2ff_init()`, `lg3ff_init()`, or `lg4ff_init()`.
- Dependencies: generic HID, USB HID internals (`usbhid.h`), local FF modules (`hid-lg.h`, `hid-lg4ff.h`), and Logitech IDs. This file is the glue between generic HID and Logitech-specific FF backends.
- Integration role: registered as `logitech`; it owns probe/remove and shared callbacks while per-generation FF code hangs off `lg_drv_data`. It also exposes the `lg4ff_no_autoswitch` module parameter when `CONFIG_LOGIWHEELS_FF` is enabled.
- Risks: descriptor fixups use exact size/offset checks and may silently fail on firmware variants; `lg_event()` can rewrite incoming wheel events before input sees them; the Wii wheel setup uses bespoke feature reports and a timed wait, which is protocol-fragile.
- Study notes: separate “quirk handling” from “force feedback delegation.” Most non-FF behavior lives here; most wheel FF/stateful sysfs behavior lives in `hid-lg4ff.c`.
