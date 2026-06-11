# Research: sources/bpf-next/drivers/hid/hid-a4tech.c

Source group: `group-001856-6145804197f6`
Grouped report: `Docs/researches/groups/group-001856-6145804197f6_research.md`

## `sources/bpf-next/drivers/hid/hid-a4tech.c`
Small quirk driver for specific A4Tech mice that expose nonstandard second-wheel behavior. It intercepts HID mapping and runtime events to synthesize horizontal wheel events from vendor-odd reports.

Important symbols/configuration:
- Quirk bits: `A4_2WHEEL_MOUSE_HACK_7`, `A4_2WHEEL_MOUSE_HACK_B8`.
- `A4_WHEEL_ORIENTATION` is a nonstandard Generic Desktop usage used as an orientation selector.
- `struct a4tech_sc` keeps per-device quirk flags, a latched horizontal-wheel mode (`hw_wheel`), and a delayed wheel value.

Dependencies/integration:
- Uses HID core callbacks: `.input_mapping`, `.input_mapped`, `.event`, `.probe`.
- `a4_input_mapping()` suppresses direct mapping of the orientation usage so it can be handled in `a4_event()`.
- `a4_input_mapped()` adds `REL_HWHEEL`/`REL_HWHEEL_HI_RES` capability when high-res wheel is present.
- `a4_event()` rewrites wheel semantics at input-event time and emits synthesized `REL_HWHEEL*` events.
- Device binding is table-driven via `hid_device_id` entries from `hid-ids.h`.

Risks/study notes:
- Behavior depends on strict report ordering: for the `B8` quirk, the wheel delta must arrive before the orientation usage.
- Hardcoded magic usage `0x00090007` for the `HACK_7` path is opaque and worth tracing against the device descriptor if debugging.
- Driver is intentionally narrow: it does not generalize beyond listed product IDs.
