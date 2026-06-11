# Research: sources/bpf-next/drivers/usb/chipidea/otg.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/otg.c`
- Purpose: non-FSM OTG/event handling layer for ChipIdea: abstract OTGSC reads/writes, extcon/role-switch signal overriding, ID/VBUS-based role switching, and OTG worker management.
- Important symbols: `hw_read_otgsc()`, `hw_write_otgsc()`, `ci_otg_role()`, `ci_handle_vbus_change()`, `hw_wait_vbus_lower_bsv()`, `ci_handle_id_switch()`, `ci_otg_work()`, `ci_hdrc_otg_init()/destroy()`.
- Dependencies/integration: sits between hardware OTGSC bits and higher-level role logic in `core.c`; cooperates with extcon and USB role-switch by virtualizing ID/VBUS status.
- Risks/study notes: OTGSC access is intentionally overloaded when extcon or role-switch is present, so register reads may no longer reflect hardware pins directly. Role switching serializes through `ci->mutex` and may wait up to 5s for VBUS to fall before entering gadget mode.
