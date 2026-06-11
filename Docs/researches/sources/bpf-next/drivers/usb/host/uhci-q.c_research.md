# Research: sources/bpf-next/drivers/usb/host/uhci-q.c

Source group: `group-003437-71b286a0c7a5`
Grouped report: `Docs/researches/groups/group-003437-71b286a0c7a5_research.md`

## `sources/bpf-next/drivers/usb/host/uhci-q.c`
UHCI schedule/queue engine: FSBR management, TD/QH allocation/freeing, frame-list insertion for isochronous TDs, bandwidth reservation, URB-private allocation, submit paths for control/bulk/interrupt/iso, dequeue/unlink handling, result parsing, toggle fixups, and the main schedule scanner (`uhci_scan_schedule`). Important symbols are `uhci_activate_qh`, `uhci_unlink_qh`, `uhci_submit_*`, `uhci_result_*`, `uhci_fixup_toggles`, and the unlink/idle state transitions on `struct uhci_qh`. This is the most timing-sensitive part of UHCI integration with usbcore; visible risks are controller races around asynchronous QH/TD updates, Intel stuck-element workaround logic, FSBR timeout interactions, and complex unlink/giveback correctness under concurrent IRQ and urb_dequeue paths.
