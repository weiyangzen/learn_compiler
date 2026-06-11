# Research: sources/bpf-next/drivers/hid/hid-lg4ff.c

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lg4ff.c`
- Purpose: advanced FF and configuration backend for Logitech gaming wheels, including multimode wheel detection/switching, pedal combining, steering-range control, optional RPM LEDs, and input/raw-event adjustments.
- Important symbols/config: `struct lg4ff_device_entry` and nested `lg4ff_wheel_data` hold the report pointer, locking, current range/combine mode, real-vs-reported product identity, and LED state; `lg4ff_devices[]` defines FF/range capabilities; `lg4ff_multimode_wheels[]` and compatibility-switch command tables implement mode switching; `lg4ff_play()`, `lg4ff_set_autocenter_*()`, `lg4ff_set_range_*()`, `lg4ff_adjust_input_event()`, and `lg4ff_raw_event()` handle runtime behavior; sysfs attrs expose `combine_pedals`, `range`, `real_id`, and `alternate_modes`.
- Dependencies: HID core, USB descriptor access, local `hid-lg.h` ownership state, and optional LED class support. It is entered through hooks in `hid-lg.c`.
- Integration role: this is the stateful wheel backend for `LG_FF4`. It augments input FF, rewrites some input events, rewrites raw reports for combined pedals, may switch wheel compatibility mode during init, and registers per-device sysfs/LED interfaces.
- Risks: extensive device-specific magic command sequences and raw-byte offsets; sysfs stores use permissive parsing (`simple_strtoul`) and can silently clamp/ignore invalid values; multimode switching can trigger USB reset during init, which makes lifetime/order subtle.
- Study notes: there are three distinct concerns here: FF command emission, multimode identity/switching, and user-facing sysfs/LED control. Reading it in that order is easier than following the file linearly.
