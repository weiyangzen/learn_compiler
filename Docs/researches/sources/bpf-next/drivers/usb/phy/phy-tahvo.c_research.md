# Research: sources/bpf-next/drivers/usb/phy/phy-tahvo.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/phy/phy-tahvo.c`
- Purpose: Tahvo USB transceiver driver for Nokia platforms, handling host/peripheral mode selection, VBUS sensing, extcon updates, and a sysfs OTG mode switch.
- Important symbols: `struct tahvo_usb`, `check_vbus_state`, `tahvo_usb_become_host/peripheral`, `tahvo_usb_power_off`, `tahvo_usb_set_host/peripheral`, sysfs attrs `vbus` and `otg_mode`.
- Dependencies/configuration: depends on Retu/Tahvo MFD register access, extcon provider APIs, gadget APIs, an optional clock, a platform IRQ, and legacy `usb_phy`.
- Integration role: exposes a USB transceiver and user-visible mode control on hardware where the transceiver power/muxing is done through Tahvo registers.
- Risks: mode changes are serialized with a mutex but still depend on whether host/gadget drivers are already registered. The driver mixes sysfs policy, extcon state, and PHY state in one object. It uses legacy non-devm IRQ request/free paths.
- Study notes: the two main axes are role selection (`otg_mode_store()`) and VBUS transition handling (`check_vbus_state()`).
