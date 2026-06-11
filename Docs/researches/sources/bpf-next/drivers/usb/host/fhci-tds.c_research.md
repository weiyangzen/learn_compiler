# Research: sources/bpf-next/drivers/usb/host/fhci-tds.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fhci-tds.c`
- Purpose: hardware buffer-descriptor/ring management for FHCI endpoint 0 transport and TX confirmation processing.
- Important symbols/config: local BD bit definitions (`TD_R`, `TD_W`, `TD_I`, `TD_TC`, error bits, PID bits), `struct usb_td`, `fhci_push_dummy_bd()`, `fhci_ep0_free()`, `fhci_create_ep()`, `fhci_init_ep_registers()`, `fhci_host_transaction()`, `fhci_flush_bds()`, `fhci_flush_actual_frame()`, `fhci_tx_conf_interrupt()`, `fhci_host_transmit_actual_frame()`. Dummy markers `DUMMY_BD_BUFFER`/`DUMMY2_BD_BUFFER` are used to manage ring gaps.
- Dependencies: CPM MURAM allocation, kfifo-based packet queues, QE USB endpoint/PRAM registers, memory-mapped big-endian IO helpers, and scheduler callbacks through `fhci_transaction_confirm()`.
- Integration role: bridges FHCI software TDs/packets to the actual QE transmit BD ring. It creates the ring, formats descriptors, starts FIFO transmission, and converts hardware completion/error bits back into packet status.
- Risks/study notes: uses `virt_to_phys(pkt->data)` directly, so DMA/memory assumptions are embedded here. The ring/dummy-BD protocol is subtle and central to correctness. `fhci_create_ep()` frees via `fhci_ep0_free()` and then also `kfree(ep)` on error, so the exact `usb->ep0` assignment timing matters when auditing double-free safety.
