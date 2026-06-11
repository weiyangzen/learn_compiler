# Research: sources/bpf-next/drivers/hid/hid-kensington.c

Source group: `group-001860-eb86d6ddcf71`
Grouped report: `Docs/researches/groups/group-001860-eb86d6ddcf71_research.md`

## `sources/bpf-next/drivers/hid/hid-kensington.c`
- Purpose: custom mapping for Kensington Slimblade Trackball vendor usages.
- Important symbols: `ks_input_mapping()` watches `HID_UP_MSVENDOR` and maps usage `0x01` to `BTN_MIDDLE`, `0x02` to `BTN_SIDE`.
- Dependencies: HID input mapping callback and generic HID/input code.
- Integration role: overrides two otherwise vendor-specific controls so the trackball exposes normal Linux button semantics.
- Risks: only two usages are handled; unknown vendor usages fall back to generic handling, which may still ignore them or map them poorly depending on descriptor shape.
