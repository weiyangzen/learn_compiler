# Research: sources/coccinelle/demos/usb_submit_urb.c

## Purpose
A substantial kernel-derived demo centered on URB submission patterns in USB networking code. It provides several realistic call sites and control-flow contexts for rules that transform or validate `usb_submit_urb` usage.

## Important APIs/Data Structures
- Concrete call/definition surface includes `gl_interrupt_read`, `usb_submit_urb`, `dbg`, `rx_submit`, `FRAMED_SIZE`, `alloc_skb`, `tasklet_schedule`, `usb_free_urb`, `FILL_BULK_URB`, `usb_rcvbulkpipe`, `spin_lock_irqsave`, `netif_running`, `__skb_queue_tail`, `spin_unlock_irqrestore`.
- Named record types appearing in the file include `usbnet`, `gl_priv`, `urb`, `sk_buff`, `skb_data`, `ethhdr`, `net_device`, `driver_info`, `nc_header`, `nc_trailer`.

## Control Flow
`gl_interrupt_read` conditionally submits `priv->irq_urb` and logs success or failure. `rx_submit` computes buffer size from driver flags, allocates an skb, fills the URB, conditionally submits it under a spinlock, and frees resources on error. `usbnet_start_xmit` prepares transmit state, applies optional framing fixups, allocates a URB, and continues through feature-gated framing logic.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `gl_interrupt_read`, `usb_submit_urb`, `dbg`, `rx_submit`, `FRAMED_SIZE`, `alloc_skb`, `tasklet_schedule`, `usb_free_urb`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
