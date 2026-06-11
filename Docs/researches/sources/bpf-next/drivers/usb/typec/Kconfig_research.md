# Research: sources/bpf-next/drivers/usb/typec/Kconfig

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/typec/Kconfig`
- Purpose: Kconfig menu for the USB Type-C subsystem and several controller drivers.
- Important configuration: top-level `TYPEC` tristate; subordinate `source` inclusions for `tcpm`, `ucsi`, `tipd`, `mux`, and `altmodes`; individual driver options like `TYPEC_ANX7411`, `TYPEC_RT1719`, `TYPEC_HD3SS3220`, `TYPEC_STUSB160X`, `TYPEC_WUSB3801`.
- Dependencies: many entries depend on `I2C`, `USB_ROLE_SWITCH`, `POWER_SUPPLY`, or select `REGMAP_I2C`.
- Integration role: build-time entry point deciding whether Type-C class/core and controller-specific drivers are compiled.
- Risk/study note: the help text distinguishes hardware that needs OS-managed state machines versus autonomous controllers; that policy matters when deciding whether the class is needed at all.
