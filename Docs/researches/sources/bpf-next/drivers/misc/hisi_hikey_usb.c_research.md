# Research: sources/bpf-next/drivers/misc/hisi_hikey_usb.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/hisi_hikey_usb.c`
- Purpose: platform glue for HiKey USB topology, switching between onboard hub and Type-C/OTG paths while coordinating VBUS power and USB role-switch state.
- Important symbols/configuration: GPIO/regulator helpers `hub_power_ctrl()`, `usb_switch_ctrl()`, `usb_typec_power_ctrl()`; workqueue callback `relay_set_role_switch()` serializes hardware changes before calling downstream `usb_role_switch_set_role()`; `hisi_hikey_usb_of_role_switch()` discovers GPIOs and role switches from firmware properties.
- Dependencies/integration: depends on generic GPIO, regulator, device-property, and `usb_role_switch` frameworks. It registers its own hub-side role switch and relays role changes to another role switch representing the device side.
- Risks/study notes: state changes are deferred to a work item, so remove/shutdown paths should be checked with pending work in mind; the optional `reset` GPIO is fetched but not otherwise used in visible code.
