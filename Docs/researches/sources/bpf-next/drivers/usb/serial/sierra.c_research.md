# Research: sources/bpf-next/drivers/usb/serial/sierra.c

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/sierra.c`
- Purpose: full-featured Sierra Wireless modem driver with custom port counting, interface filtering, autosuspend handling, modem-signal tracking, and multi-URB RX/TX management.
- Important symbols: `sierra_intf_private` tracks suspend state, open ports, and in-flight writes; `sierra_port_private` tracks active/delayed anchors, outstanding URBs, RX URB arrays, and modem line state; `sierra_probe()` filters ignored interfaces via `driver_info`.
- Configuration: `nmea` module param can send vendor request `SWIMS_USB_REQUEST_SetNmea`; `sierra_calc_num_ports()` derives port count from interface endpoint layout; “high memory” interface lists increase URB counts.
- Dependencies/integration: custom `open/close/write/write_room/chars_in_buffer`, custom interrupt status handling in `sierra_instat_callback()`, and PM hooks `sierra_suspend()/resume()`. Uses usb-serial core only as a framework.
- Risks: suspend/resume correctness depends on the `active`/`delayed` anchors and `in_flight` accounting. Write throttling is heuristic (`outstanding_urbs` vs configured limit). Interface-number heuristics and alternate-setting selection are device-family specific and brittle.
- Study notes: this is a representative WWAN-style driver before the shared `usb_wwan` helper path; compare its suspend/write anchoring with `usb_wwan.c`.
