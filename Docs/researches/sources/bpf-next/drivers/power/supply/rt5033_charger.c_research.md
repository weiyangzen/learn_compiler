# Research: sources/bpf-next/drivers/power/supply/rt5033_charger.c

Source group: `group-003109-b1ddf4c7bba8`
Grouped report: `Docs/researches/groups/group-003109-b1ddf4c7bba8_research.md`

## `sources/bpf-next/drivers/power/supply/rt5033_charger.c`
- Purpose: RT5033 charger driver that programs pre/fast/constant-charge parameters from battery info and switches among charging, USB-limited charging, OTG boost, and disconnect states based on extcon notifications.
- Important symbols/config: `struct rt5033_charger`; `rt5033_charger_data` carries battery-info-derived limits; `rt5033_charger_reg_init()` performs core charger setup; extcon state changes are funneled through `rt5033_charger_extcon_work()`.
- Dependencies/integration: parent MFD `regmap`, `power_supply_get_battery_info()`, `extcon` connector discovery via `richtek,usb-connector`, and workqueue-based deferred mode switching.
- Risks: charger `online`, `otg`, and `mivr_enabled` are software-tracked flags, so extcon correctness is central; if no extcon is found, the driver keeps the programmed charger setup but loses automatic source/OTG state transitions; the extcon worker assumes a scan from `EXTCON_USB_HOST` through `EXTCON_CHG_USB_PD` is meaningful for finding the active connector.
- Study notes: the file separates register programming from policy. The interesting part is not property handling but how SDP enables MIVR, host mode enables OTG, and all other charger-like connectors use normal charging.
