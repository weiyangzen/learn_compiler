# Research: sources/bpf-next/drivers/hid/hid-lg4ff.h

Source group: `group-001861-f9f539435140`
Grouped report: `Docs/researches/groups/group-001861-f9f539435140_research.md`

## `sources/bpf-next/drivers/hid/hid-lg4ff.h`
- Purpose: public header for the `lg4ff` wheel backend.
- Important symbols/config: when `CONFIG_LOGIWHEELS_FF` is enabled it exports `lg4ff_no_autoswitch`, plus `lg4ff_adjust_input_event()`, `lg4ff_raw_event()`, `lg4ff_init()`, and `lg4ff_deinit()`. Otherwise it provides no-op/stub inline versions.
- Dependencies: tied to `struct lg_drv_data` from `hid-lg.h` and the HID core types.
- Integration role: used by `hid-lg.c` to optionally delegate wheel-specific input rewriting, raw-event rewriting, init, and teardown while keeping build-time FF support configurable.
- Risks: stubbed functions return success-like zeros for event hooks and `-1` for init/deinit, so callers must already have coherent config/quirk gating.
- Study notes: small but essential for understanding how the generic Logitech driver compiles with or without wheel FF support.
