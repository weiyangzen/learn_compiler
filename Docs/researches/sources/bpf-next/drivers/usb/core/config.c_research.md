# Research: sources/bpf-next/drivers/usb/core/config.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/core/config.c`
- Purpose: parses raw USB configuration and BOS descriptors into kernel-side `usb_host_config`, interface cache, endpoint, and capability structures.
- Important symbols: `usb_get_configuration`, `usb_parse_configuration`, `usb_parse_interface`, `usb_parse_endpoint`, `usb_get_bos_descriptor`, `usb_destroy_configuration`, and `usb_release_interface_cache`.
- Dependencies/config: heavily uses USB descriptor structs/constants, device quirk flags, host-side caches, and endian helpers; logic varies by device speed and `bcdUSB`.
- Integration role: this is the central descriptor sanitization layer between raw device data and the rest of usbcore. It fixes bad intervals/maxpacket values, detects duplicate endpoints, parses SS/SSP/eUSB2 companion descriptors, and truncates malformed configs.
- Risks: this code intentionally tolerates many broken devices by rewriting descriptors; any change can affect device compatibility. Bounds handling is subtle throughout because descriptors are attacker-controlled input from hardware.
- Study notes: follow the pipeline: fetch raw config -> pre-scan descriptor stream to count interfaces/altsettings -> allocate caches -> parse interfaces/endpoints -> optionally fetch BOS. The numerous `dev_notice()` paths document the compatibility policy.
