# Research: sources/bpf-next/drivers/power/supply/axp20x_usb_power.c

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/axp20x_usb_power.c`
- Purpose: USB/VBUS power-supply driver for AXP192/202/221/223/717/813, exposing cable presence, online state, input current limit, voltage limit, optional ADC readings, and USB BC1.2 type where supported.
- Important symbols/configuration: `struct axp_data` describes per-variant power-supply descriptors, IRQ name sets, current-limit tables, optional `regmap_field`s, polling behavior, and ADC/IIO configuration callbacks; `struct axp20x_usb_power` keeps cached status plus a debounced `delayed_work`.
- Dependencies: parent `axp20x_dev`, regmap/regmap-field, power-supply core, optional IIO channels (`vbus_v`, `vbus_i`) or raw ADC helpers, named platform IRQs, and device properties like `input-current-limit-microamp`.
- Integration role: `probe()` allocates optional bitfields, enables VBUS monitoring / USB BC detection when available, registers the power supply, wires regmap-backed virqs, and starts polling on variants where offline VBUS state is unreliable without it.
- Risks/study notes: current-limit tables contain `-1` placeholders and are read back verbatim through `INPUT_CURRENT_LIMIT`; AXP813/AXP288-style “disable VBUS” semantics differ from older AXP20x/22x hardware and are explicitly gated before exposing writable `ONLINE`; BC1.2 detection is intentionally disabled before manual current-limit writes to avoid hardware races.
