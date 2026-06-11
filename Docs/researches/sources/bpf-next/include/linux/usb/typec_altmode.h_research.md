# Research: sources/bpf-next/include/linux/usb/typec_altmode.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/usb/typec_altmode.h`
Purpose: alternate-mode device/driver API layered on Type-C core. Important symbols: `struct typec_altmode`, `typec_altmode_ops`, `typec_cable_ops`, `typec_altmode_driver`, modal state enums, mode-selection orchestration APIs. Dependencies: `typec.h`, Linux device model, `mod_devicetable.h`. Integration role: binds SVID/mode-specific drivers (e.g. DP/TBT) to partner/plug/port altmode devices and mediates VDM/Enter/Exit/Attention flows. Risks: port/plug/partner altmodes are different device types; some helpers derive state via `typec_altmode2port()`, so callers must only use real altmode objects tied to a port; async mode selection requires matching `typec_altmode_state_update()`. Study notes: `mode_selection` and `priority` control auto-entry; modal state values overlap with mux mode values by design.
