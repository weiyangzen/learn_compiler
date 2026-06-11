# Research: sources/bpf-next/drivers/usb/gadget/udc/atmel_usba_udc.c

Source group: `group-003422-4f506cbf6f7c`
Grouped report: `Docs/researches/groups/group-003422-4f506cbf6f7c_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/atmel_usba_udc.c`
- Purpose: high-speed Atmel/Microchip USBA gadget driver with endpoint autoconfiguration, FIFO or DMA request submission, debugfs inspection, VBUS-aware start/stop, suspend/resume handling, and EP0 protocol processing including USB test modes.
- Important symbols: FIFO-mode tables `mode_*_cfg`, request pipeline helpers `submit_request()`, `submit_next_request()`, `receive_data()`, `request_complete()`, DMA helpers `queue_dma()`/`stop_dma()`, endpoint ops `usba_ep_*`, EP0 handler `handle_ep0_setup()`, and IRQ split between control, endpoint, and DMA paths.
- Configuration: module parameter `fifo_mode` selects fixed endpoint/fifo layouts or autoconfig; DT `compatible` entries choose endpoint capabilities and errata hooks; optional VBUS GPIO gates controller start/stop.
- Dependencies: `atmel_usba_udc.h` register/bitfield macros and structure types, Linux gadget and DMA APIs, debugfs, PM wakeup, clocks, GPIOs, syscon/regmap for PMC bias errata workarounds.
- Integration role: this is a more capable UDC than `at91_udc`, exposing HS gadget functionality with per-endpoint DMA and dynamic endpoint matching through `match_ep`.
- Risks: queueing/completion paths depend on correct DMA unmapping in `request_complete()`; reset and suspend flows aggressively reset endpoints and may complete queued requests with connection-reset errors; EP0 state machine is dense and mixes direct FIFO replies with delegated gadget-driver setup handling; VBUS IRQ thread can call `driver->disconnect()` directly on drop.
