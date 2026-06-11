# Research: sources/bpf-next/drivers/usb/core/quirks.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/quirks.c`
- Purpose: defines static USB quirk tables, dynamic quirk overrides from a module/device parameter, and helpers to detect apply-time quirks.
- Important symbols: `quirks_param_set()` parses `quirks=VID:PID:flags[, ...]`; static tables `usb_quirk_list`, `usb_interface_quirk_list`, `usb_amd_resume_quirk_list`, `usb_endpoint_ignore`; detection helpers `usb_detect_quirks()`, `usb_detect_interface_quirks()`, `usb_endpoint_is_ignored()`.
- Dependencies/configuration: uses `device_param_cb` to expose the writable `quirks` parameter; dynamic flags map single-letter codes to `USB_QUIRK_*` bits. Static matching can be device-wide or interface-aware.
- Integration role: centralizes all enumeration-time/device-policy compatibility workarounds, including persist defaults and endpoint filtering for broken descriptors.
- Risks: dynamic quirks are XORed into static quirks, so the parameter can both add and clear bits; interface quirk matching walks only altsetting 0 of each interface cache; parser silently ignores unknown dynamic flag letters.
- Study notes: device quirks apply early, interface quirks later after configuration descriptors are available. `USB_QUIRK_ENDPOINT_IGNORE` is implemented by a separate address-specific table.
