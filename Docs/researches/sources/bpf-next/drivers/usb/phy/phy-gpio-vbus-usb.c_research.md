# Research: sources/bpf-next/drivers/usb/phy/phy-gpio-vbus-usb.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-gpio-vbus-usb.c`
- Purpose: simple B-device-only GPIO VBUS sensing transceiver with optional D+ pullup GPIO and VBUS current-limit regulator.
- Important symbols: `struct gpio_vbus_data`, `gpio_vbus_work`, `gpio_vbus_irq`, `gpio_vbus_set_peripheral`, `gpio_vbus_set_power`, `gpio_vbus_probe`.
- Dependencies/configuration: uses GPIO descriptors, optional `vbus_draw` regulator, gadget APIs, legacy `usb_phy`, and OF match `"gpio-usb-b-connector"`.
- Integration role: provides a minimal PHY-like object for gadget controllers with internal transceivers but no role-switch support. It translates VBUS GPIO changes into gadget connect/disconnect and notifier events.
- Risks: intentionally delayed 100 ms debounce means state changes are not immediate. It assumes peripheral-only behavior; no host role logic exists. Current draw handling is simplistic but explicit.
- Study notes: all interesting behavior is in `gpio_vbus_work()`, which is where actual OTG/gadget state changes happen after IRQ scheduling.
