# Research: sources/bpf-next/drivers/usb/musb/musb_gadget.c

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_gadget.c`
- Purpose: main peripheral-mode data path and lifecycle for MUSB gadget endpoints; handles request queueing, PIO/DMA TX/RX, endpoint enable/disable, pullup, wakeup, suspend/resume, reset, and UDC registration.
- Important symbols: `map_dma_buffer()` / `unmap_dma_buffer()` manage `musb_request.map_state`; `musb_g_giveback()` is the central completion path; `txstate()` and `rxstate()` implement endpoint I/O; `musb_g_tx()` / `musb_g_rx()` are IRQ-side state handlers; `musb_gadget_enable()/disable()/queue()/dequeue()/set_halt()` back `musb_ep_ops`; `musb_gadget_start()/stop()` back `usb_gadget_ops`.
- Dependencies: Linux gadget core (`usb_ep`, `usb_gadget`, `usb_add_gadget_udc()`), runtime PM, delayed work, `musb_core.h` register/OTG helpers, DMA controller callbacks (`channel_alloc/program/abort/release`), and tracepoints from `musb_trace.h`.
- Integration role: bridges gadget-driver requests to hardware FIFOs and DMA engines, while coordinating OTG/device state with platform code via `musb_start/stop`, `musb_platform_try_idle`, `usb_phy_set_power`, and transceiver/PHY hooks.
- Risks: heavy dependence on precise CSR bit ordering and WZC semantics; repeated “should not happen” DMA busy cases; lock dropping in giveback requires endpoint reselect to avoid SMP `INDEX` races; fallback between DMA and PIO can be subtle; shared FIFO/high-bandwidth handling is hardware-specific and easy to regress.
- Study notes: follow request lifetime from `musb_gadget_queue()` to `musb_ep_restart()` to `txstate/rxstate` to `musb_g_giveback()`; compare the separate DMA branches for Inventra, CPPI, UX500, and TUSB/OMAP; watch how `softconnect`, `is_active`, `is_suspended`, and OTG state are updated across reset/disconnect/wakeup paths.
