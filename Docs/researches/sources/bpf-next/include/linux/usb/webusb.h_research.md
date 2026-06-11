# Research: sources/bpf-next/include/linux/usb/webusb.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/webusb.h`
Purpose: WebUSB BOS/platform capability and URL descriptor definitions. Important symbols: `WEBUSB_UUID`, `usb_webusb_cap_data`, `WEBUSB_GET_URL`, `webusb_url_descriptor`, URL scheme constants. Dependencies: USB chapter 9 UAPI and `GUID_INIT`. Integration role: lets gadget/device-side code expose WebUSB descriptors with correct kernel-side structures/constants. Risks: descriptor sizes are fixed ABI; `WEBUSB_URL_RAW_MAX_LENGTH` assumes possible scheme prefix restoration; landing-page constants encode specific index conventions. Study notes: UUID is little-endian platform capability format, matching BOS capability descriptors rather than textual UUID order.
