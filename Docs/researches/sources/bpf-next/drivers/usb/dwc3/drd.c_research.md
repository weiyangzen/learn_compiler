# Research: sources/bpf-next/drivers/usb/dwc3/drd.c

Source group: `group-003410-cf2dcc4ea692`
Grouped report: `Docs/researches/groups/group-003410-cf2dcc4ea692_research.md`

## `sources/bpf-next/drivers/usb/dwc3/drd.c`
- Purpose: dual-role and OTG orchestration layer handling extcon notifications, USB role switch integration, OTG IRQ processing, and host/device sub-mode transitions within OTG mode.
- Important symbols/config: `dwc3_drd_init/exit`, `dwc3_otg_init/exit/update`, `dwc3_drd_notifier`, `dwc3_usb_role_switch_set/get`, OTG event masks like `DWC3_OTG_ALL_EVENTS`, and OTG register setup helpers.
- Dependencies: extcon, platform IRQ APIs, role-switch framework, OTG register definitions from `core.h`, and core/host/gadget entry points.
- Integration role: bridges external cable/role signals to the core’s `desired_dr_role` and OTG-role state; when no extcon is present it falls back to the hardware OTG block and its interrupts.
- Risks: state is split between `current_dr_role` and `current_otg_role`; cleanup and re-entry paths mix spinlocked register updates with host/gadget subsystem calls; notifier and IRQ-driven mode changes can race with debugfs-driven mode writes or PM transitions.
- Study notes: separate “DRD” from “OTG”: DRD is the policy/plumbing entry, while OTG helpers directly program `OCFG/OCTL/OEVTEN` and manage A-device/B-device flows.
