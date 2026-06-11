# Research: sources/bpf-next/drivers/hid/hid-sony.c

Source group: `group-001866-4202dba8d694`
Grouped report: `Docs/researches/groups/group-001866-4202dba8d694_research.md`

## `sources/bpf-next/drivers/hid/hid-sony.c`
- Purpose: large multi-device Sony-family driver covering Sixaxis/Navigation/Move, PS3 BD remotes, Buzz controllers, touchpad remotes, and multiple instrument/dongle families, with custom mapping, descriptor replacement, LEDs, battery, FF, sensors, touchpad nodes, and transport-specific init.
- Key pieces: quirk bitmask definitions; massive `struct sony_sc`; hardcoded descriptors `motion_rdesc` and `ps3remote_rdesc`; mapping helpers (`sixaxis_mapping`, `navigation_mapping`, `ps3remote_mapping`, instrument/guitar/turntable mappings); transport/output helpers (`sixaxis_set_operational_*`, `*_send_output_report`); raw parsers (`sixaxis_parse_report`, `nsg_mrxu_parse_report`, `rb4_*_parse_report`); global duplicate-suppression via MAC list and `ida`.
- Dependencies/integration: integrates HID, input, multitouch, LEDs, power_supply, USB control URBs/timers, workqueues, and suspend/resume; `input_configured` is where most per-device ABI setup happens after hid-core created the input node.
- Risks/study notes: this file is highly protocol-specific and offset-driven; many behaviors hinge on packet size/report ID exact matches and on device-name-based quirk augmentation. The most important study path is `sony_probe()` → `sony_input_configured()` → `sony_raw_event()` plus the per-quirk output-report path.
