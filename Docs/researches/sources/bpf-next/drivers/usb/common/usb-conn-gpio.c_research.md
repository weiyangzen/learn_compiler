# Research: sources/bpf-next/drivers/usb/common/usb-conn-gpio.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/common/usb-conn-gpio.c`
- Purpose: platform driver that infers USB role from GPIO ID/VBUS signals and drives a `usb_role_switch`, optional VBUS regulator, and a charger `power_supply`.
- Important symbols: `usb_conn_info`, `usb_conn_detect_cable()`, `usb_conn_isr()`, `usb_conn_psy_register()`, PM ops, and OF match `"gpio-usb-b-connector"`.
- Dependencies/config: uses GPIO descriptors, threaded IRQs, delayed work, `usb_role_switch`, optional regulator named `"vbus"`, power-supply registration, pinctrl PM helpers, and IDA for unique charger names.
- Integration role: debounces physical cable state into `USB_ROLE_NONE/HOST/DEVICE`, updates regulator state for host mode, and exposes ONLINE charger status when acting as device.
- Risks: role derivation intentionally prioritizes host when ID is asserted low even if VBUS is also present; repeated-role detection can suppress redundant work but may hide noisy inputs; suspend/resume correctness depends on IRQ wake configuration and delayed-work rescheduling.
- Study notes: the core logic is the four-state ID/VBUS truth table in the comment and `usb_conn_detect_cable()`. Everything else is plumbing around it.
