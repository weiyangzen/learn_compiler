# Research: sources/bpf-next/include/linux/usb/gadget.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/gadget.h`
- Purpose: core public header for the USB gadget/device-side stack; defines endpoint/request abstractions, gadget controller ops, gadget driver registration, descriptor helpers, DMA mapping helpers, and UDC-facing utility APIs.
- Important symbols: `struct usb_request`, `struct usb_ep_ops`, `struct usb_ep`, `struct usb_gadget_ops`, `struct usb_gadget`, `struct usb_gadget_driver`; helpers like `usb_ep_queue()`, `usb_gadget_connect()`, `usb_ep_align[_maybe]()`, `gadget_is_*()`, descriptor copy/free helpers, and DMA map/unmap wrappers.
- Dependencies/integration: pulls in device-model, list, workqueue, configfs, scatterlist, and USB chapter-9 types; it is the contract between gadget function drivers and hardware-specific UDC drivers, with many APIs compiled to no-op stubs when `CONFIG_USB_GADGET` or `CONFIG_HAS_DMA` is off.
- Risks/study notes: many callbacks are interrupt-context/non-sleeping; `usb_request` ownership is subtle (`complete` runs with IRQs disabled, `free_usb_request()` also frees `req->buf`); quirk bits in `usb_gadget` materially change buffer alignment, stall, altsetting, and ZLP behavior.
