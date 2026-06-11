# Research: sources/bpf-next/drivers/power/supply/wm831x_power.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/power/supply/wm831x_power.c`
- Purpose/integration: WM831x PMU power-supply driver registering wall, USB, and optional battery supplies; configures battery charging from platform data, handles PMIC IRQs for source/battery events, and listens to USB PHY current-limit notifications.
- Key points/risks: battery health/type/status come from charger/system-status registers, while `wm831x_usb_limit_change()` maps notifier mA limits to `WM831X_USB_ILIM_MASK`. IRQ management is manual `request_threaded_irq/free_irq` rather than devm, so review unwind paths carefully; also `snprintf()` for battery/USB names uses `sizeof(power->wall_name)` repeatedly, which is safe here only because the arrays are same size.
