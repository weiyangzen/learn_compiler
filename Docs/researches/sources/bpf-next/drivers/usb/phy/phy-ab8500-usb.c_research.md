# Research: sources/bpf-next/drivers/usb/phy/phy-ab8500-usb.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-ab8500-usb.c`
- Purpose: AB8500/AB8505 USB transceiver driver implementing PHY power, regulator setup, link-status decoding, notifier fanout, and OTG role changes for UX500-class systems.
- Important symbols: `struct ab8500_usb`, link-status enums for AB8500/AB8505, `ab8500_usb_phy_enable/disable`, `abx500_usb_link_status_update`, IRQ handlers, `ab8500_usb_set_host/peripheral`, tuning helpers.
- Dependencies/configuration: depends on ABX500 register access APIs, regulators, pinctrl, clocks, USB PHY core, and notifier consumers expecting `UX500_MUSB_*` events. Registered under platform name `"abx5x0-usb"`.
- Integration role: this is the external PHY/transceiver side that drives UX500 MUSB role detection and power sequencing. It decides whether the system is host, peripheral, dedicated charger, or UART-like cable mode, then notifies the controller.
- Risks: many silicon-revision-specific workarounds, register timing delays, and state transitions. Some disabling is deferred to workqueue context because callers may be atomic. Charger/UART handling is partial and explicitly relies on firmware or external behavior in places.
- Study notes: the core logic is the link-status state machine in `ab8500_usb_link_status_update()`/`ab8505_usb_link_status_update()`. Read those after skimming the regulator/PHY enable helpers.
