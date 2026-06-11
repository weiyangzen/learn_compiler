# Research: sources/bpf-next/drivers/usb/host/ehci-hub.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/host/ehci-hub.c`
- Purpose: shared EHCI root-hub logic: descriptors, port status/change reporting, suspend/resume sequencing, port ownership handoff, reset completion, and hub control requests.
- Important symbols/config: `ehci_bus_suspend()`, `ehci_bus_resume()`, `ehci_hub_status_data()`, `ehci_hub_control()`, `ehci_adjust_port_wakeup_flags()`, `set_owner()`, `check_reset_complete()`, and wakeup mask handling via `PORT_WAKE_BITS`.
- Dependencies/integration: directly included into `ehci-hcd.c`; uses root-hub APIs (`usb_hcd_*`, `usb_root_hub_lost_power()`), EHCI port registers, and controller quirk flags exposed by the core structure.
- Risks: complex PM and handoff logic, especially around remote wakeup, companion-controller ownership, TDI PHY low-power mode, and reset/resume timing; hub control paths both read and mutate port registers under locks and timed waits.
- Study notes: this file explains most of the externally visible root-hub behavior of EHCI; it is the right place to trace suspend/resume and port-reset semantics.
