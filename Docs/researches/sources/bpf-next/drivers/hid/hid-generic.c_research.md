# Research: sources/bpf-next/drivers/hid/hid-generic.c

Source group: `group-001859-39c4a38d3978`
Grouped report: `Docs/researches/groups/group-001859-39c4a38d3978_research.md`

## `sources/bpf-next/drivers/hid/hid-generic.c`
Purpose: fallback generic HID driver used when no more specific HID driver should claim a device.

- Important symbols/config: `hid_generic_match()` enforces fallback rules using quirks and a scan across all HID drivers; `hid_generic_probe()` sets `HID_QUIRK_INPUT_PER_APP`.
- Dependencies: HID bus driver iteration (`bus_for_each_drv`), HID quirks, standard parse/start helpers.
- Integration role: catches `HID_BUS_ANY/HID_GROUP_ANY/HID_ANY_ID` devices after special-driver filtering, then exposes them through normal HID input plumbing.
- Risks: correctness depends on special drivers advertising proper match tables/quirks; overly broad generic binding would otherwise steal devices.
- Study notes: `__check_hid_generic()` and `hid_generic_match()` are the main policy logic; the rest is intentionally tiny.
