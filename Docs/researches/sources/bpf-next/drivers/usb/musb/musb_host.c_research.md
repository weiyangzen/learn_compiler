# Research: sources/bpf-next/drivers/usb/musb/musb_host.c

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_host.c`
- Purpose: host-mode HCD implementation for MUSB, covering URB scheduling, endpoint programming, IRQ completion, root-hub integration hooks, and DMA/PIO data paths.
- Important symbols: `struct musb_qh` usage is central; `musb_start_urb()` binds a queued transfer to hardware; `musb_ep_program()` programs endpoint registers and DMA; `musb_host_tx()` / `musb_host_rx()` are non-ep0 IRQ handlers; `musb_h_ep0_irq()` handles host control transfers; `musb_urb_enqueue()/dequeue()` integrate with usbcore; `musb_schedule()` assigns transfers to hardware endpoints; `musb_hc_driver` defines the HCD ops.
- Dependencies: usbcore HCD APIs, scatter-gather iterators, DMA mapping, MUSB register helpers, tracepoints, `musb_virthub.c` root-hub helpers, and platform-specific DMA/PHY behavior.
- Integration role: translates usbcore URBs into MUSB hardware transactions, manages endpoint reuse/multiplexing, and cooperates with the virtual root hub for bus state and OTG host behavior.
- Risks: large amount of hardware-quirk-specific branching; duplicate cleanup/fault logic; queue-head lifetime depends on lock-dropping givebacks; data-toggle preservation is subtle; DMA completion vs FIFO-empty timing is fragile; many error paths are annotated as “should never happen”.
- Study notes: start with `musb_urb_enqueue()` -> `musb_schedule()` -> `musb_start_urb()` -> `musb_ep_program()`; then inspect the completion side in `musb_host_tx()`, `musb_host_rx()`, and `musb_advance_schedule()`. The temporary aligned-buffer hooks near the end explain why some DMA mapping is customized.
