# Research: sources/bpf-next/drivers/usb/dwc2/core_intr.c

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/dwc2/core_intr.c`
Purpose: common interrupt handling shared across host/device operation, covering OTG state changes, role transitions, suspend/resume/LPM events, disconnect/session request handling, and hibernation wake logic.

Important symbols/configuration:
- Top-level IRQ entry: `dwc2_handle_common_intr()`.
- Common interrupt mask source: `GINTMSK_COMMON` and `dwc2_read_common_intr()`.
- Major handlers:
  - `dwc2_handle_otg_intr()`
  - `dwc2_handle_conn_id_status_change_intr()`
  - `dwc2_handle_session_req_intr()`
  - `dwc2_handle_wakeup_detected_intr()`
  - `dwc2_handle_usb_suspend_intr()`
  - `dwc2_handle_lpm_intr()`
  - `dwc2_handle_gpwrdn_intr()` plus `dwc_handle_gpwrdn_disc_det()` for hibernation-only wake sources
- Uses `hsotg->op_state` and `hsotg->lx_state` as software-visible OTG/power-state machines.

Dependencies/integration:
- Calls into both host and gadget sides (`dwc2_hcd_start/connect/disconnect`, `dwc2_hsotg_disconnect`, `call_gadget(...)`, clock-gating and partial-power-down helpers).
- Relies on `core.h` compile-time stubs to keep common code buildable under host-only or gadget-only configs.
- Queues OTG work (`hsotg->wq_otg`, `wf_otg`) instead of doing all mode-change work in interrupt context.

Risks:
- Locking is delicate: several handlers intentionally drop `hsotg->lock` before invoking host/gadget transitions.
- Some branches are highly timing-sensitive (`udelay`, timers, wakeup windows, LPM checks).
- Hibernation and GPWRDN handling bypass normal `gintsts` flow and are easy to regress because they execute only in deep power states.
- Several comments document interrupt races, especially SOF disable during host/device role switches.

Study notes:
- Start with `dwc2_handle_common_intr()` to see dispatch order, then trace suspend/wakeup and OTG handlers.
- `op_state` and `lx_state` transitions are more informative than raw register bits for understanding behavior.
- This file is where compile-time host/gadget support becomes a runtime state machine.
