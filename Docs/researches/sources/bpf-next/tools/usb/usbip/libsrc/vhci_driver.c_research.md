# Research: sources/bpf-next/tools/usb/usbip/libsrc/vhci_driver.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/libsrc/vhci_driver.c`
**Purpose:** manages the client-side virtual host controller (`vhci_hcd`) state, imported device list, and attach/detach sysfs writes. **Important symbols:** globals `vhci_driver` and `udev_context`, `parse_status()`, `refresh_imported_device_list()`, `usbip_vhci_driver_open()/close()`, `usbip_vhci_get_free_port()`, `usbip_vhci_attach_device2()`, `usbip_vhci_detach_device()`, `usbip_vhci_imported_device_dump()`. **Dependencies/integration:** reads vhci sysfs attributes, per-port state files under `VHCI_STATE_PATH`, and uses common usb-device decoding/name formatting. **Risks/study notes:** protocol/sysfs parsing is text-format fragile; legacy `usbip_vhci_attach_device()` truncates bus/device numbers to `uint8_t`; several format strings and integer widths are narrow relative to stored values.
