# Research: sources/bpf-next/drivers/usb/usbip/vhci_hcd.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/vhci_hcd.c`
- Purpose: USB HCD implementation that exposes remote USB/IP devices as local virtual USB2/USB3 root-hub ports.
- Important symbols: root-hub emulation (`vhci_hub_status`, `vhci_hub_control`, `rh_port_connect`, `rh_port_disconnect`), URB paths (`vhci_urb_enqueue`, `vhci_urb_dequeue`), event callbacks (`vhci_shutdown_connection`, `vhci_device_reset`), module init that creates platform devices/HCDs.
- Dependencies: USB HCD framework, platform bus, USB/IP core, sysfs support from `vhci_sysfs.c`.
- Integration role: this is the client-side USB controller seen by the rest of the kernel. Userspace attaches a socket/devid/speed via sysfs, VHCI marks a root-hub port connected, and URBs are shipped to the remote exporter.
- Risks: root-hub emulation is intentionally synthetic and incomplete; devnum-0 enumeration has special-case local completion logic; teardown relies on USB core disabling endpoints after synthetic disconnect; suspend support is minimal and mostly blocks when attachments exist.
- Study notes: two HCDs are created per controller: primary USB2 and shared USB3; only controller 0 primary HCD publishes the sysfs management interface.
