# Research: sources/bpf-next/drivers/usb/core/hub.h

Source group: `group-003404-07517b1e82c1`
Grouped report: `Docs/researches/groups/group-003404-07517b1e82c1_research.md`

## `sources/bpf-next/drivers/usb/core/hub.h`
- Purpose: shared hub-core declarations and the main in-memory models for hubs and ports.
- Important symbols/config:
  - `struct usb_hub`: owns hub interrupt URB state, status buffers, event/change/wakeup/power bitmaps, TT state, delayed works, timer, per-port array, and quirk flags.
  - `struct usb_port`: per-port runtime object with attached child pointer, sysfs-facing `struct device`, port ownership, Type-C connector, PM QoS hook, connect type, state mirror, status lock, over-current counter, quirks, and LPM permission bits.
  - Inline helpers: `hub_is_port_power_switchable()`, `hub_is_superspeed()`, `hub_is_superspeedplus()`, `hub_power_on_good_delay()`, `hub_port_debounce_be_connected()`, `hub_port_debounce_be_stable()`.
  - External API surface for other core files: port-device creation/removal, power control, port status, debounce, hub refcounting, and hub lookup from `usb_device`.
- Dependencies/integration:
  - Pulls in USB core, ch11 hub definitions, HCD, Type-C, and internal `usb.h`.
  - `struct usb_hub` is the central state object consumed throughout `hub.c`; `struct usb_port` bridges hub logic with sysfs/PM/connector-level integration.
- Risks:
  - `event_bits[]` and related arrays are single-word bitmaps with a compile-time assumption `USB_MAXCHILDREN <= 31`; layout depends on bit 0 being reserved.
  - Many helpers assume `hub->descriptor` and `hdev->bos` are already populated; calling too early would be unsafe.
  - `portnum` is explicitly 1-based, matching USB port numbering but easy to mismatch with C array indices.
- Study notes:
  - Treat `usb_hub` as hub-global control-plane state and `usb_port` as per-port policy/state wrapper.
  - The `status_lock` on `usb_port` is the main serialization point between asynchronous port events and PM suspend/resume paths.
