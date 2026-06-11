# Research: sources/bpf-next/drivers/usb/host/xhci-hub.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-hub.c`
- Purpose: implements xHCI roothub behavior: hub/BOS descriptors, port status translation, port feature control, suspend/resume, test mode, compliance handling, and some USB4 tunnel detection.
- Important symbols: `xhci_create_usb3x_bos_desc()`, `xhci_port_state_to_neutral()`, `xhci_hub_control()`, `xhci_hub_status_data()`, `xhci_bus_suspend()`/`_resume()`, and helpers around link state, port power, remote wake, and resume timing.
- Dependencies: usbcore hub request semantics, xHCI port register helpers, extended-cap parsing, timers/completions, quirk flags, and endpoint-doorbell helpers.
- Integration role: this is the main adapter between usbcore’s roothub API and raw xHCI port state; almost every port-level policy funnels through here.
- Risks/study notes: many paths intentionally drop/reacquire `xhci->lock` around waits or ACPI calls; status synthesis hides internal xHCI-only states from usbcore; compliance/test-mode paths are invasive; quirk handling materially changes behavior, so read switches in `xhci_hub_control()` with the quirk bits in mind.
