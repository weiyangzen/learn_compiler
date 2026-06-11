# Research: sources/bpf-next/drivers/usb/common/usb-otg-fsm.c

Source group: `group-003402-9d0a4aa93531`
Grouped report: `Docs/researches/groups/group-003402-9d0a4aa93531_research.md`

## `sources/bpf-next/drivers/usb/common/usb-otg-fsm.c`
- Purpose: software implementation of the USB 2.0 OTG finite state machine.
- Important symbols: `otg_set_protocol`, `otg_leave_state`, `otg_set_state`, `otg_statemachine`, and HNP polling helpers. State transitions are driven by `struct otg_fsm` flags and timers such as `A_WAIT_VRISE`, `B_SE0_SRP`, `A_AIDL_BDIS`.
- Dependencies/config: depends on OTG/gadget/host abstractions from `<linux/usb/otg*.h>`, controller-provided callbacks like `otg_start_host`, `otg_drv_vbus`, and timer helpers/macros defined elsewhere.
- Integration role: acts as the policy engine for dual-role devices, coordinating host/gadget startup, VBUS drive/charge, local connect/SOF, ADP/SRP/HNP timers, and state exposure in `fsm->otg->state`.
- Risks: correctness is almost entirely in transition conditions and side effects; timer cleanup on state exit is critical; host/gadget callbacks can fail, so protocol changes are not pure state flips.
- Study notes: best read alongside the OTG state enum. `otg_statemachine()` is the transition table; `otg_set_state()` is the action table.
