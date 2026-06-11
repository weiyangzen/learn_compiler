# Research: sources/bpf-next/drivers/usb/host/fhci-sched.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fhci-sched.c`
- Purpose: FHCI transaction scheduler, per-frame budgeting, connection/disconnection handling, and main IRQ path.
- Important symbols/config: `fhci_transaction_confirm()`, `fhci_flush_all_transmissions()`, `add_packet()`, `scan_ed_list()`, `rotate_frames()`, `fhci_schedule_transactions()`, `sof_interrupt()`, `fhci_device_connected_interrupt()`, `fhci_device_disconnected_interrupt()`, `fhci_frame_limit_timer_irq()`, `fhci_irq()`, `process_done_list()`, `fhci_queue_urb()`. Frame budgeting uses `MAX_BYTES_PER_FRAME`, `MAX_PERIODIC_FRAME_USAGE`, `FRAME_*` state bits, `sw_transaction_time`, and SOF timer counts.
- Dependencies: QE/GTM timer APIs, FHCI queue helpers, TD/ED helpers, low-level transmit/flush routines from `fhci-tds.c`, Linux tasklets, and USB core URB toggles.
- Integration role: this is the operational core of FHCI. It converts queued ED/TD state into hardware packets each frame, handles controller events, and schedules completion processing via a tasklet.
- Risks/study notes: frame-time admission logic is dense and depends on port speed, transaction type, and partial-transfer state. Interrupt handler mixes port-state machine transitions with transmit completion and reset/MSF/IDLE events; one suspicious line writes `usb->saved_msk` to `usb_usber` in the RESET/WAITING case, which is worth double-checking against expected register usage. `process_done_list()` disables both timer and USB IRQs around completion scanning.
