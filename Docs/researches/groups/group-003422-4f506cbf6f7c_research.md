## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/epn.c`
- Purpose: implements non-EP0 endpoint lifecycle for the Aspeed vHub gadget driver: enable/disable, queue/dequeue, DMA kick/ack handling, stall/wedge control, and endpoint allocation from the shared endpoint pool.
- Important symbols: `ast_vhub_epn_kick()` and `ast_vhub_epn_handle_ack()` are the single-stage DMA path; `ast_vhub_epn_kick_desc()` and `ast_vhub_epn_handle_ack_desc()` are the descriptor-ring path; `ast_vhub_stop_active_req()` forcibly stops DMA and optionally restarts the endpoint; `ast_vhub_epn_ops` exposes the gadget API.
- Configuration and constraints: descriptor mode is enabled only for IN endpoints when `ep->epn.descs` exists; single-stage DMA requires aligned buffers or size constraints, otherwise the code falls back to the coherent staging buffer `ep->buf`; `chunk_max` is derived from maxpacket and capped to the hardware descriptor limit.
- Dependencies: tightly coupled to `vhub.h` register definitions/macros, Linux gadget APIs (`usb_ep_ops`, request mapping), coherent DMA allocation, and helper routines declared in `vhub.h` such as `ast_vhub_done()`, `ast_vhub_nuke()`, and `vhub_dma_workaround()`.
- Integration role: this is the data-plane engine for downstream gadget endpoints behind the virtual hub; `hub.c`/EP0 handle control requests, while this file handles bulk/int/iso traffic for allocated EPn instances.
- Risks: descriptor mode explicitly assumes at most one request occupies the ring at a time; dequeue/completion paths rely on `ast_vhub_done()` dropping and reacquiring the shared lock; OUT single-stage DMA avoids direct DMA unless request length is packet-multiple to prevent controller overrun; stop/reset paths only poll for 1000 usec before warning.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/hub.c`
- Purpose: implements the root virtual hub personality exposed upstream: descriptors, string tables, standard/class hub requests, port status/change bookkeeping, suspend/resume/reset behavior, and DT-driven descriptor customization.
- Important symbols: static descriptor templates (`ast_vhub_dev_desc`, `ast_vhub_conf_desc`, `ast_vhub_hub_desc`, `ast_vhub_qual_desc`); request handlers `ast_vhub_std_hub_request()` and `ast_vhub_class_hub_request()`; port state helpers `ast_vhub_change_port_stat()`, `ast_vhub_update_hub_ep1()`, and `ast_vhub_port_reset()`.
- Configuration: device-tree properties `vhub-vendor-id`, `vhub-product-id`, `vhub-device-revision`, and child node `vhub-strings` can override default hub descriptors/strings; `force_usb1` rewrites the device descriptor to USB 1.0 semantics.
- Dependencies: uses `vhub.h` structures, Linux USB descriptor helpers (`usb_gadget_get_string`, `usb_validate_langid`), workqueues for remote wake propagation, and downstream device helpers `ast_vhub_dev_suspend()`, `ast_vhub_dev_resume()`, `ast_vhub_dev_reset()`.
- Integration role: this is the control-plane for the root hub seen by the host, coordinating per-port gadget devices in `struct ast_vhub_port` and syncing software state with EP1 status-change signaling registers.
- Risks: remote wake/test mode handling directly pokes hardware control bits with little validation beyond request decoding; port change-bit logic intentionally deviates for `C_ENABLE` to satisfy host behavior; descriptor replies rely on EP0 buffer size invariants enforced via `BUILD_BUG_ON()`.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/vhub.h`
- Purpose: central hardware/software contract for the Aspeed vHub driver family: MMIO register map, bitfields, DMA descriptor layout, per-endpoint/device/hub data structures, debug macros, and shared function prototypes.
- Important symbols: register definitions for root hub, per-device EP0, and generic EP DMA (`AST_VHUB_*`, `VHUB_*`); core objects `struct ast_vhub`, `struct ast_vhub_dev`, `struct ast_vhub_ep`, `struct ast_vhub_req`; request result enum `enum std_req_rc`.
- ABI/tooling relevance: the bitfield macros encode the binary interface to the controller, especially DMA ring pointer fields, endpoint config fields, hub IRQ masks, and descriptor word layout (`VHUB_DSC1_IN_*`).
- Dependencies: Linux USB core types (`usb_gadget`, `usb_request`, descriptors), workqueues, DMA APIs, and platform resources; the header also defines cross-file entry points for `core.c`, `ep0.c`, `hub.c`, `dev.c`, and `epn.c`.
- Integration role: all three Aspeed vHub source files depend on this header for shared state layout, so changes here affect lock assumptions, DMA ownership, and register programming across the driver.
- Risks/study notes: `vhub_dma_workaround()` is critical and hardware-specific, forcing an ordering read before MMIO kicks; comments document assumptions such as descriptor count choices and EP0 register similarity; several functions are only prototyped here, so behavior of completion/reset helpers must be checked in their implementation files before refactoring.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed_udc.c`
- Purpose: standalone Aspeed AST2600 USB device-controller driver, separate from the virtual-hub driver; provides one EP0 plus four programmable endpoints with optional descriptor-mode DMA.
- Important symbols: `struct ast_udc_dev`, `struct ast_udc_ep`, `struct ast_udc_request`; queue/completion helpers `ast_udc_done()`, `ast_udc_nuke()`, `ast_udc_epn_kick[_desc]()`; EP0 setup/data handlers; `ast_udc_isr()` and platform probe/remove paths.
- Configuration: hard-coded endpoint count and descriptor mode defaults (`AST_UDC_NUM_ENDPOINTS`, `AST_UDC_DESCS_COUNT`, `AST_UDC_DESC_MODE`); `force_usb1` is detected from `usb_get_maximum_speed()` but visible code does not program an FS-only control bit from it.
- Dependencies: Linux gadget framework, DMA mapping, platform clocks/IRQs, and direct MMIO register programming through the local register macros. The driver is largely self-contained and does not share the vHub header.
- Integration role: exposes a gadget UDC to gadget drivers via `usb_add_gadget_udc()`, handling bus reset/suspend/resume, endpoint request flow, and remote wakeup for a single-function device controller.
- Risks: `ast_udc_ep_queue()` adds the request to the endpoint queue before `usb_gadget_map_request()` and does not remove it on map failure; `ast_udc_ep_dequeue()` uses `req` after the loop without guaranteed initialization if the queue is empty; `ast_udc_ep_set_halt()` reads `AST_UDC_EP_CONFIG` from the controller base instead of the endpoint register block for non-EP0; `ast_udc_remove()` explicitly documents broken behavior if a gadget driver is still bound.

## `sources/bpf-next/drivers/usb/gadget/udc/at91_udc.c`
- Purpose: full-speed, PIO-only UDC driver for several AT91 USB peripheral controllers, with GPIO-managed VBUS/pullup, endpoint FIFO handling, control-transfer state handling, and optional `/proc` debug output.
- Important symbols: request completion path `done()`/`nuke()`, FIFO primitives `read_fifo()` and `write_fifo()`, endpoint ops `at91_ep_*`, EP0 setup engine `handle_setup()`/`handle_ep0()`, IRQ handler `at91_udc_irq()`, and board-variant init/pullup hooks.
- Configuration: endpoint capabilities and names come from `ep_info[]`; SoC-specific init functions set per-endpoint maxpacket sizes and pullup strategy; DT parsing wires `atmel,vbus`, `atmel,pullup`, and `atmel,vbus-polled`.
- Dependencies: relies on `at91_udc.h` register definitions/state structs, raw MMIO accessors, clocks, GPIO descriptors, optional syscon/regmap for matrix pullup control, and gadget driver callbacks.
- Integration role: bridges legacy AT91 UDP hardware to the Linux gadget API, with clock gating and VBUS session management tightly coupled to suspend/resume and pullup visibility.
- Risks: control-OUT “deferred response” mode is explicitly unsupported and will stall; endpoint CSR bits have hazardous read/modify/write semantics, so helper comments are important for safe changes; many paths assume single-lock serialization and clocked hardware state.

## `sources/bpf-next/drivers/usb/gadget/udc/at91_udc.h`
- Purpose: register map and shared data definitions for the AT91 UDP gadget driver.
- Important symbols: UDP register offsets/bitfields (`AT91_UDP_*`), endpoint state structs `struct at91_ep`, controller struct `struct at91_udc`, SoC capability hooks `struct at91_udc_caps`, and queue object `struct at91_request`.
- ABI/tooling relevance: this header captures the binary register contract for frame/status/CSR/FIFO handling, including endpoint type encoding and interrupt masks used throughout `at91_udc.c`.
- Dependencies: Linux gadget core types, GPIO descriptors, clocks, timers/workqueues, regmap, and platform glue.
- Integration role: `at91_udc.c` depends on the exact layout of these structs for endpoint arrays, lock ownership, VBUS handling, suspend state, and address/config ACK deferral.
- Risks/study notes: `MINIMUS_INTERRUPTUS` encodes the minimal IRQ set expected after reset; debug macros (`DBG`, `VDBG`, `PACKET`) are compile-time filtered; CSR bits have overloaded meanings for non-iso vs iso endpoints, so changes must track endpoint type carefully.

## `sources/bpf-next/drivers/usb/gadget/udc/atmel_usba_udc.c`
- Purpose: high-speed Atmel/Microchip USBA gadget driver with endpoint autoconfiguration, FIFO or DMA request submission, debugfs inspection, VBUS-aware start/stop, suspend/resume handling, and EP0 protocol processing including USB test modes.
- Important symbols: FIFO-mode tables `mode_*_cfg`, request pipeline helpers `submit_request()`, `submit_next_request()`, `receive_data()`, `request_complete()`, DMA helpers `queue_dma()`/`stop_dma()`, endpoint ops `usba_ep_*`, EP0 handler `handle_ep0_setup()`, and IRQ split between control, endpoint, and DMA paths.
- Configuration: module parameter `fifo_mode` selects fixed endpoint/fifo layouts or autoconfig; DT `compatible` entries choose endpoint capabilities and errata hooks; optional VBUS GPIO gates controller start/stop.
- Dependencies: `atmel_usba_udc.h` register/bitfield macros and structure types, Linux gadget and DMA APIs, debugfs, PM wakeup, clocks, GPIOs, syscon/regmap for PMC bias errata workarounds.
- Integration role: this is a more capable UDC than `at91_udc`, exposing HS gadget functionality with per-endpoint DMA and dynamic endpoint matching through `match_ep`.
- Risks: queueing/completion paths depend on correct DMA unmapping in `request_complete()`; reset and suspend flows aggressively reset endpoints and may complete queued requests with connection-reset errors; EP0 state machine is dense and mixes direct FIFO replies with delegated gadget-driver setup handling; VBUS IRQ thread can call `driver->disconnect()` directly on drop.

## `sources/bpf-next/drivers/usb/gadget/udc/atmel_usba_udc.h`
- Purpose: shared hardware definitions and driver-private structure layout for the USBA UDC driver.
- Important symbols: register offsets (`USBA_*`), bitfield helpers `USBA_BF/USBA_BFEXT/USBA_BFINS`, endpoint/DMA access macros, control-state enum `enum usba_ctrl_state`, and core objects `struct usba_ep`, `struct usba_request`, `struct usba_udc`.
- ABI/tooling relevance: this header defines the encoded register interface for endpoint config, endpoint status, DMA control/status, suspend/reset/wakeup interrupts, and FIFO addressing. Any tooling that decodes controller state needs these constants.
- Dependencies: Linux gadget framework, GPIO descriptors, clocks, regmap, and platform device infrastructure.
- Integration role: `atmel_usba_udc.c` uses these layouts for debugfs snapshots, endpoint matching, DMA bookkeeping, VBUS state, and errata hooks.
- Risks/study notes: `DEBUG_LEVEL` is compile-time fixed to `DBG_ERR`; `struct usba_dma_desc` exists but visible code mostly uses single-buffer DMA control rather than linked descriptors; macro `ep_is_idle(ep)` references `EP_STATE_IDLE`, which is not defined in the visible enum and looks stale/unused.
