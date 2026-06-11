# Research: sources/bpf-next/drivers/usb/host/uhci-hub.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-hub.c`
UHCI virtual root-hub implementation: static hub descriptor template, port-change/status collection, port reset/suspend/resume state handling, auto-stop eligibility (`any_ports_active`), and `uhci_hub_status_data`/`uhci_hub_control` request dispatch. It integrates with the core root-hub state machine from `uhci-hcd.c`, uses `uhci_check_ports()` to finish timed reset/resume actions, and translates raw `USBPORTSC*` bits into hub-class responses. Risks are controller-specific oddities handled in software only, especially overcurrent polarity, HP reset delay, auto-stop timing, and the need to poll because UHCI does not complete resume/reset signaling autonomously.
