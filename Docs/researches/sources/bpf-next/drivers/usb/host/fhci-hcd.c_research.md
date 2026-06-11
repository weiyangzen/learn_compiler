# Research: sources/bpf-next/drivers/usb/host/fhci-hcd.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/fhci-hcd.c`
- Purpose: top-level Freescale QUICC Engine FHCI host-controller driver glue. It wires the low-level FHCI engine into Linux `usb_hcd`, owns probe/remove, controller start/stop, IRQ/timer setup, memory pools, and URB entry points.
- Important symbols/config: `fhci_start/stop_sof_timer()`, `fhci_usb_enable/disable_interrupt()`, `fhci_usb_enable()/fhci_usb_disable()`, `fhci_mem_init()/fhci_mem_free()`, `fhci_usb_init()`, `fhci_start()/fhci_stop()`, `fhci_urb_enqueue()/dequeue()`, `fhci_endpoint_disable()`, `fhci_driver`, `of_fhci_probe()`. Device-tree properties used here include `mode`, `hub-power-budget`, `reg`, `fsl,fullspeed-clock`, and `fsl,lowspeed-clock`.
- Dependencies: Linux USB HCD core, OF/platform APIs, Freescale QE APIs (`qe_issue_cmd`, `qe_clock_source`, `qe_usb_clock_set`, `qe_pin_request`), CPM MURAM allocators, GTM timer API, GPIO descriptors, and many FHCI-local helpers from `fhci.h`.
- Integration role: allocates MMIO + parameter RAM, requests QE pins/GPIOs/timer IRQs, creates the low-level `fhci_usb`, initializes endpoint zero/rings, then hands controller ownership to USB core via `usb_add_hcd()`. URB enqueue computes TD counts by pipe type before deferring real scheduling to `fhci_queue_urb()`.
- Risks/study notes: interrupt nesting is manual via `intr_nesting_cnt` and can report “unbalanced” nesting; cleanup paths in probe are long and resource-order sensitive; `fhci_stop()` calls both interrupt-disable helpers and controller-disable logic, so shutdown ordering matters; control/bulk TD sizing has nontrivial zero-packet handling worth tracing alongside `fhci_queue_urb()`.
