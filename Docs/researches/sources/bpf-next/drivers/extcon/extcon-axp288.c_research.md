# Research: sources/bpf-next/drivers/extcon/extcon-axp288.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-axp288.c`
- Purpose: AXP288 PMIC extcon/BC1.2 charger detection driver with optional USB role-switch control on Intel Cherry Trail systems.
- Important symbols: `struct axp288_extcon_info`, `axp288_handle_chrg_det_event()` for BC1.2 result decoding, `axp288_usb_role_work()` for host/device/none muxing, and `axp288_extcon_enable()` to start charger detection logic.
- Integration/deps: parent `axp20x` MFD/regmap IRQ domain, `iosf_mbi` punit I2C arbitration, extcon, optional `usb_role_switch`, optional `INT3496` extcon notifier, and four PMIC IRQ lines.
- Risks/study notes: role switching is intentionally colocated here because BC1.2 detection depends on correct mux state. Unknown or failed charger detection falls back to SDP. Extcon state transitions clear `previous_cable` before setting the new one; the code assumes that only one cable type is active at once.
