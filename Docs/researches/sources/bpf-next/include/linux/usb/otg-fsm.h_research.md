# Research: sources/bpf-next/include/linux/usb/otg-fsm.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/otg-fsm.h`
- Purpose: OTG finite-state-machine interface and helper wrappers implementing OTG state inputs/outputs/timers.
- Important symbols: `struct otg_fsm`, `struct otg_fsm_ops`, timer enum `otg_fsm_timer`, protocol constants, and inline action helpers like `otg_drv_vbus()`, `otg_start_host()`, `otg_add_timer()`, plus `otg_statemachine()`.
- Dependencies/integration: coordinates OTG controller, host, and gadget roles through callback ops and a linked `struct usb_otg`; uses mutex and delayed work.
- Risks/study notes: many fields mirror spec language directly and are state-machine inputs, not generic status; helpers mutate cached output flags before invoking ops, so side effects and state coherence matter.
