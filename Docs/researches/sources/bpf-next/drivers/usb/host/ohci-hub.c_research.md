# Research: sources/bpf-next/drivers/usb/host/ohci-hub.c

Source group: `group-003435-0f437c124afd`
Grouped report: `Docs/researches/groups/group-003435-0f437c124afd_research.md`

## `sources/bpf-next/drivers/usb/host/ohci-hub.c`
- Implements OHCI root-hub behavior: suspend/resume/autostop policy, hub status bitmap generation, hub descriptor synthesis, port reset sequencing, and standard `hub_control` request handling.
- Important symbols/config: `OHCI_SCHED_ENABLES`, `ohci_rh_suspend()`, `ohci_rh_resume()`, `ohci_root_hub_state_changes()`, `ohci_hub_status_data()`, `ohci_hub_control()`, `root_port_reset()`, optional `ohci_start_port_reset` under `CONFIG_USB_OTG`, and PM-gated logic under `CONFIG_PM`.
- Dependencies/integration: relies on core helpers from `ohci.h` plus `update_done_list()`/`ohci_work()` from queue logic; exposed through `hc_driver.hub_status_data`, `hub_control`, `bus_suspend`, `bus_resume`, and `start_port_reset`. Risks/study notes: subtle RHSC polling/interrupt re-enable rules, autostop state transitions, and reset timing (`PORT_RESET_MSEC`, `PORT_RESET_HW_MSEC`) are likely sources of regressions.
