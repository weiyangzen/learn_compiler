# Research: sources/bpf-next/drivers/usb/c67x00/c67x00-hcd.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/c67x00/c67x00-hcd.c`
- Purpose: USB host-controller driver layer for a C67X00 SIE, including root-hub emulation, port reset/control, interrupt dispatch, and registration with the USB HCD core.
- Important symbols: root-hub descriptor `c67x00_hub_des`, `c67x00_hub_control()`, `c67x00_hub_status_data()`, `c67x00_hcd_irq()`, `c67x00_hcd_probe()`, `c67x00_hcd_remove()`, `c67x00_hc_driver`.
- Dependencies/integration: plugs into USB HCD APIs (`usb_create_hcd`, `usb_add_hcd`, `usb_remove_hcd`) and delegates schedule activity to `c67x00_sched_*`; interacts with low-level register helpers for frame, port, and interrupt state.
- Risks/study notes: only USB1.1 host mode is exposed (`HCD_USB11 | HCD_MEMORY`); many hub requests are stubbed/minimal; periodic scheduling behavior depends on unseen scheduler code and the bandwidth constants from the header.
