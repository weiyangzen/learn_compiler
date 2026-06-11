# Research: sources/bpf-next/drivers/hid/hid-cougar.c

Source group: `group-001857-5fabc1ce81d8`
Grouped report: `Docs/researches/groups/group-001857-5fabc1ce81d8_research.md`

## `sources/bpf-next/drivers/hid/hid-cougar.c`
- Purpose: Supports Cougar 500K/700K keyboards by translating a vendor HID interface’s special-key packets into normal key events, sharing state between multiple HID interfaces on the same USB device.
- Important symbols/config: module param `g6_is_space` dynamically changes mapping of G6 between `KEY_SPACE` and `KEY_F18`; `cougar_mapping` defines vendor-code to keycode translation; `struct cougar_shared` carries the shared keyboard `input_dev` and enable state across sibling interfaces.
- Dependencies: HID report fixup, raw-event interception, shared-device matching via `hid_compare_device_paths`, devm action cleanup, and standard hid-core open/start helpers.
- Integration role: keyboard interface exposes the real `input_dev`; special vendor interface is opened with `HID_CONNECT_HIDRAW`, receives raw packets, and injects translated `EV_KEY` events into the shared keyboard input device.
- Risks/study notes: shared-interface discovery depends on matching physical paths and list bookkeeping under a mutex; `raw_event` always returns `-EPERM` for the vendor interface to block further handling, so mapping completeness directly affects visible key behavior.
