# Research: sources/bpf-next/drivers/usb/core/ledtrig-usbport.c

Source group: `group-003404-07517b1e82c1`
Grouped report: `Docs/researches/groups/group-003404-07517b1e82c1_research.md`

## `sources/bpf-next/drivers/usb/core/ledtrig-usbport.c`
- Purpose: LED trigger that lights an LED when any currently connected USB device is attached to a configured set of observed hub ports.
- Important symbols/config:
  - `struct usbport_trig_data`: trigger instance state, tracked port list, USB notifier, current match count, target `led_classdev`.
  - `struct usbport_trig_port`: one observed/known hub port, with backing hub pointer, port number, generated sysfs attribute, and `observed` flag.
  - Activation path: `usbport_trig_activate()` creates the `ports` sysfs group, enumerates all current USB devices with `usb_for_each_dev()`, initializes count, and registers a USB notifier.
  - Runtime update path: `usbport_trig_notify()` reacts to `USB_DEVICE_ADD`/`USB_DEVICE_REMOVE`, mutates the tracked port list, updates `count`, and sets LED brightness.
  - Device-tree matching: `usbport_trig_port_observed()` checks LED node `trigger-sources` phandles against the USB port node returned by `usb_of_get_device_node()`.
- Dependencies/integration:
  - Integrates LED trigger framework, USB notifier chain, USB device iteration, sysfs attribute groups, and Open Firmware helpers.
  - It does not own port discovery itself; instead it mirrors the currently existing USB topology and exposes per-port toggles under the LED device’s `ports/` sysfs group.
- Risks:
  - The code comment in `usbport_trig_port_observed()` says the OF node fetched is really the connected device node, not a true port node; matching semantics may therefore be surprising or platform-dependent.
  - `usbport_trig_port_show()` returns `sysfs_emit(...) + 1`, which looks suspicious because `sysfs_emit()` already returns the written length.
  - `usbport_trig_add_usb_dev_ports()` ignores failures from `usbport_trig_add_port()`, so partial sysfs population is possible without surfacing an error.
  - `count` is maintained by notifier increments/decrements plus full rescans on manual sysfs toggles; correctness depends on notifier ordering and stable topology.
- Study notes:
  - Conceptually this is “LED on if any matching observed port currently has a child device”.
  - Read flow as: activation scan -> per-hub port objects/sysfs files -> notifier-driven count maintenance -> LED brightness updates.
