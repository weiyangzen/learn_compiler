# Research: sources/bpf-next/drivers/usb/usbip/vhci_sysfs.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/vhci_sysfs.c`
- Purpose: sysfs control plane for listing VHCI ports and attaching/detaching remote devices.
- Important symbols: dynamic `status`/`status.N` attrs, `nports`, `attach`, `detach`, helper `valid_port()` hardened with `array_index_nospec()`.
- Dependencies: platform devices/HCD lookup, socket FD lookup, kernel threads, `usbip_common` debug attr, VHCI global arrays.
- Integration role: userspace writes `port sockfd devid speed` to `attach` to create a remote attachment, and writes a port number to `detach` to request shutdown.
- Risks: raw socket FDs are accepted from userspace and must already represent connected `SOCK_STREAM`s; port validation spans multiple controllers and both USB2/USB3 hub halves; status output is formatted text, not a structured ABI.
- Study notes: security hardening comment explains why status exposes `sockfd` rather than kernel socket addresses; attach chooses USB2 vs USB3 hub by `speed >= USB_SPEED_SUPER`.
