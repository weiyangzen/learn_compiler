# Research: sources/bpf-next/include/uapi/linux/usb/charger.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/usb/charger.h`
Small enum-only header defining USB charger types and presence states. `enum usb_charger_type` and `enum usb_charger_state` provide a simple shared vocabulary for USB charging APIs. No extra dependencies or structs are present. Risk is mostly semantic interpretation; numeric values are ABI-stable once exposed.
