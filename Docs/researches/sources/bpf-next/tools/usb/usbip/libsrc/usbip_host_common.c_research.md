# Research: sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_common.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/usbip_host_common.c`
**Purpose:** shared implementation for discovering/exporting usbip-capable devices through libudev and sysfs. **Important symbols:** `read_attr_usbip_status()`, `usbip_exported_device_new()`, `refresh_exported_devices()`, `usbip_generic_driver_open()/close()/refresh_device_list()`, `usbip_export_device()`, `usbip_generic_get_device()`. **Dependencies/integration:** underpins both physical-host and vUDC backends via `usbip_host_driver_ops`. **Risks/study notes:** several libudev objects are not obviously unref’d on success paths (`edev->sudev`, temporary enumerated `dev`), so there are lifetime leaks; interface-read failures are ignored during population.
