# Research: sources/bpf-next/drivers/usb/host/fhci-q.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fhci-q.c`
- Purpose: queue/list manipulation and URB completion bookkeeping for FHCI.
- Important symbols/config: `status_to_error()`, `fhci_add_td_to_frame()`, `fhci_add_tds_to_ed()`, `fhci_remove_td_from_frame()`, `fhci_remove_td_from_ed()`, `fhci_move_td_from_ed_to_done_list()`, `fhci_urb_complete_free()`, `fhci_done_td()`, `fhci_del_ed_list()`.
- Dependencies: FHCI ED/TD structures, Linux USB URB APIs (`usb_hcd_unlink_urb_from_ep`, `usb_hcd_giveback_urb`), and scheduler callbacks through `usb->transfer_confirm`.
- Integration role: turns low-level TD completion state into Linux URB semantics. It owns done-list movement, length/status aggregation, and resource recycling when URBs finish or are deleted.
- Risks/study notes: `fhci_urb_complete_free()` temporarily drops/reacquires `fhci->lock` around `usb_hcd_giveback_urb()`, so callers must be lock-aware. Iso vs non-iso completion rules differ substantially. `free_urb_priv()` assumes every `urb_priv->tds[i]` is valid and linked, so enqueue/completion symmetry is critical.
