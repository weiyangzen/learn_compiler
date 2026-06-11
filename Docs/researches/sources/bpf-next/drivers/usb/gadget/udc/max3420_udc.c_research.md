# Research: sources/bpf-next/drivers/usb/gadget/udc/max3420_udc.c

Source group: `group-003426-1fb5f72eb5a8`
Grouped report: `Docs/researches/groups/group-003426-1fb5f72eb5a8_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/max3420_udc.c`
- Purpose: SPI-based USB device-mode driver for MAX3420/MAX3421, exposing one control endpoint plus three bulk data endpoints and offloading all controller access to SPI register transactions.
- Important symbols/configuration:
  - `struct max3420_udc`: gadget state, SPI device, worker thread, VBUS/softconnect/suspend flags, setup packet cache, and a `todo` bitfield for deferred operations.
  - `struct max3420_ep` / `struct max3420_req`: endpoint/request wrappers with per-endpoint queue and `todo` state.
  - Register definitions cover MAX3420 SPI commands, endpoint FIFO/count registers, interrupt status/enables, USB control, and pin control.
  - `max3420_thread()`: the core execution model. IRQ handlers mostly set bits and wake this thread, which serializes SPI traffic and state transitions under `spi_bus_mutex`.
  - Endpoint topology is fixed: EP0 control, EP1 bulk OUT, EP2/EP3 bulk IN.
  - OF compatibles: `"maxim,max3420-udc"` and `"maxim,max3421-udc"`.
- Dependencies:
  - SPI full-duplex controller requirement (`SPI_CONTROLLER_HALF_DUPLEX` is rejected).
  - Device-tree IRQ names `"udc"` and optionally `"vbus"`.
  - Gadget core registration via `usb_add_gadget_udc`.
- Integration role:
  - `probe()` sets SPI mode, allocates controller state, initializes gadget/endpoints, requests IRQs, and spawns a kernel thread that handles start/stop, interrupts, remote wakeup, endpoint enable/stall changes, and data movement.
  - Self-powered designs are inferred from missing VBUS IRQ; otherwise VBUS transitions arrive through a separate IRQ handler.
  - EP0 standard requests handled in-driver: `GET_STATUS`, `SET_ADDRESS`, and `SET/CLEAR_FEATURE`; others are forwarded to the gadget driver `setup()` callback.
- Risks:
  - `max3420_req_done()` calls the request’s completion callback directly instead of `usb_gadget_giveback_request()`, which is unusual for gadget drivers and may bypass expected core conventions.
  - `max3420_remove()` takes `udc->lock` and then calls `kthread_stop()`, while the thread also acquires `udc->lock`; visible deadlock risk.
  - Setup packet endianness handling is inconsistent: fields are reassigned with `cpu_to_le16()` and later compared/indexed without `le16_to_cpu()`, which is fragile outside little-endian assumptions.
  - `max3420_ep_queue()` performs minimal validation: no enabled-endpoint check, no callback/buffer check, and no speed/state rejection beyond whatever later paths do.
- Study notes:
  - The driver is built around deferred state machines, not direct IRQ completion. Read it as “IRQ sets work bits; worker thread performs SPI and request progress”.
  - Hardware capabilities are intentionally narrow here: fixed endpoint directions/types and full-speed only.
