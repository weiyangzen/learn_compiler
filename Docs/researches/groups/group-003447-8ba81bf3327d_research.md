## `sources/bpf-next/drivers/usb/musb/musb_gadget.c`
- Purpose: main peripheral-mode data path and lifecycle for MUSB gadget endpoints; handles request queueing, PIO/DMA TX/RX, endpoint enable/disable, pullup, wakeup, suspend/resume, reset, and UDC registration.
- Important symbols: `map_dma_buffer()` / `unmap_dma_buffer()` manage `musb_request.map_state`; `musb_g_giveback()` is the central completion path; `txstate()` and `rxstate()` implement endpoint I/O; `musb_g_tx()` / `musb_g_rx()` are IRQ-side state handlers; `musb_gadget_enable()/disable()/queue()/dequeue()/set_halt()` back `musb_ep_ops`; `musb_gadget_start()/stop()` back `usb_gadget_ops`.
- Dependencies: Linux gadget core (`usb_ep`, `usb_gadget`, `usb_add_gadget_udc()`), runtime PM, delayed work, `musb_core.h` register/OTG helpers, DMA controller callbacks (`channel_alloc/program/abort/release`), and tracepoints from `musb_trace.h`.
- Integration role: bridges gadget-driver requests to hardware FIFOs and DMA engines, while coordinating OTG/device state with platform code via `musb_start/stop`, `musb_platform_try_idle`, `usb_phy_set_power`, and transceiver/PHY hooks.
- Risks: heavy dependence on precise CSR bit ordering and WZC semantics; repeated “should not happen” DMA busy cases; lock dropping in giveback requires endpoint reselect to avoid SMP `INDEX` races; fallback between DMA and PIO can be subtle; shared FIFO/high-bandwidth handling is hardware-specific and easy to regress.
- Study notes: follow request lifetime from `musb_gadget_queue()` to `musb_ep_restart()` to `txstate/rxstate` to `musb_g_giveback()`; compare the separate DMA branches for Inventra, CPPI, UX500, and TUSB/OMAP; watch how `softconnect`, `is_active`, `is_suspended`, and OTG state are updated across reset/disconnect/wakeup paths.

## `sources/bpf-next/drivers/usb/musb/musb_gadget.h`
- Purpose: gadget-side public header defining request/endpoint wrappers and compile-time stubs when gadget support is disabled.
- Important symbols: `enum buffer_map_state`; `struct musb_request` extends `usb_request` with queue/DMA bookkeeping; `struct musb_ep` wraps `usb_ep` with hardware binding, request queue, stall/wedge state, and DMA channel; `next_request()` gets queue head.
- Dependencies: Linux list API, gadget core types, `struct musb` / `struct musb_hw_ep` from core headers.
- Integration role: shared contract between `musb_gadget.c`, `musb_gadget_ep0.c`, and the rest of the driver; exposes `musb_g_giveback()`, `musb_ep_restart()`, request alloc/free, and endpoint-0 ops.
- Risks: many fields are stateful and modified under the controller lock; misuse of `busy`, `wedged`, or `map_state` would break queue ordering or DMA cleanup.
- Study notes: this header is the fastest way to understand the gadget-side object model before reading the implementation files.

## `sources/bpf-next/drivers/usb/musb/musb_gadget_ep0.c`
- Purpose: peripheral control-endpoint state machine for SETUP, DATA, and STATUS handling on ep0.
- Important symbols: `decode_ep0stage()` documents the ep0 stage enum; `service_tx_status_request()`, `service_in_request()`, and `service_zero_data_request()` handle standard requests locally; `musb_read_setup()` parses and primes state; `musb_g_ep0_irq()` is the central IRQ-driven control-transfer state machine; `musb_g_ep0_queue()` and `musb_g_ep0_halt()` implement ep0 ops.
- Dependencies: gadget core callbacks (`setup`, request giveback), `musb_g_giveback()`, endpoint register helpers from `musb_core.h`.
- Integration role: handles standard USB control protocol details locally, delegating unsupported/class/vendor requests to the bound gadget driver via `forward_to_driver()`.
- Risks: `ackpend` and `ep0_state` are tightly coupled; callbacks drop the lock and can alter queues/state; only one queued ep0 request is accepted; dequeue is unsupported; wrong handling of `SETUPEND`, `DATAEND`, or address/test-mode timing would violate USB control semantics.
- Study notes: the file explicitly models three transfer sequences: no-data, IN-data, and OUT-data; read `musb_g_ep0_irq()` alongside `musb_read_setup()` and `musb_g_ep0_queue()` to understand how those sequences converge.

## `sources/bpf-next/drivers/usb/musb/musb_host.c`
- Purpose: host-mode HCD implementation for MUSB, covering URB scheduling, endpoint programming, IRQ completion, root-hub integration hooks, and DMA/PIO data paths.
- Important symbols: `struct musb_qh` usage is central; `musb_start_urb()` binds a queued transfer to hardware; `musb_ep_program()` programs endpoint registers and DMA; `musb_host_tx()` / `musb_host_rx()` are non-ep0 IRQ handlers; `musb_h_ep0_irq()` handles host control transfers; `musb_urb_enqueue()/dequeue()` integrate with usbcore; `musb_schedule()` assigns transfers to hardware endpoints; `musb_hc_driver` defines the HCD ops.
- Dependencies: usbcore HCD APIs, scatter-gather iterators, DMA mapping, MUSB register helpers, tracepoints, `musb_virthub.c` root-hub helpers, and platform-specific DMA/PHY behavior.
- Integration role: translates usbcore URBs into MUSB hardware transactions, manages endpoint reuse/multiplexing, and cooperates with the virtual root hub for bus state and OTG host behavior.
- Risks: large amount of hardware-quirk-specific branching; duplicate cleanup/fault logic; queue-head lifetime depends on lock-dropping givebacks; data-toggle preservation is subtle; DMA completion vs FIFO-empty timing is fragile; many error paths are annotated as “should never happen”.
- Study notes: start with `musb_urb_enqueue()` -> `musb_schedule()` -> `musb_start_urb()` -> `musb_ep_program()`; then inspect the completion side in `musb_host_tx()`, `musb_host_rx()`, and `musb_advance_schedule()`. The temporary aligned-buffer hooks near the end explain why some DMA mapping is customized.

## `sources/bpf-next/drivers/usb/musb/musb_host.h`
- Purpose: host-side public header defining the queue-head structure and exported host helpers/stubs.
- Important symbols: `struct musb_qh` stores endpoint binding, register precomputations, offsets, interval, hub addressing, SG iterator state, and periodic-transfer bookkeeping; `first_qh()` and `next_urb()` expose queue head access patterns.
- Dependencies: scatterlist API, usbcore endpoint/URB structures, core `struct musb`.
- Integration role: shared state definition for `musb_host.c`, root-hub code, and core code invoking host-mode entry points.
- Risks: `musb_qh` mixes long-lived scheduling metadata with per-transfer mutable fields like `offset`, `segsize`, and `iso_idx`; stale `hep->hcpriv` or `hw_ep` pointers would be dangerous after giveback/deschedule.
- Study notes: use this file to decode the queueing and muxing logic in `musb_host.c`; especially `mux`, `is_ready`, `hb_mult`, and SG-related fields.

## `sources/bpf-next/drivers/usb/musb/musb_io.h`
- Purpose: abstracts register-layout and FIFO/toggle operations behind platform-provided I/O callbacks.
- Important symbols: `struct musb_io` carries endpoint/fifo/busctl offset calculators, FIFO accessors, endpoint selector, and toggle helpers; `musb_ep_select` macro dispatches through `musb->io.ep_select`; global function pointers `musb_readb/writeb/readw/writew/...` are the generic register-access entry points.
- Dependencies: `linux/io.h`, forward declarations from core/host code.
- Integration role: lets the common driver work across normal indexed MUSB layouts and glue layers with remapped registers such as sunxi.
- Risks: the global read/write function-pointer model means wrong initialization affects the whole driver instance; offset helpers must match each platform’s register map exactly.
- Study notes: pair this with `musb_regs.h` and a glue file like `sunxi.c` to see how platform-specific layouts are normalized.

## `sources/bpf-next/drivers/usb/musb/musb_regs.h`
- Purpose: register offsets, bit definitions, WZC masks, test-mode constants, FIFO sizing constants, and helper accessors for busctl/multipoint registers.
- Important symbols: `MUSB_POWER_*`, `MUSB_DEVCTL_*`, `MUSB_CSR0_*`, `MUSB_TXCSR_*`, `MUSB_RXCSR_*`, `MUSB_CONFIGDATA_*`, register offsets like `MUSB_TXCSR`, `MUSB_RXCSR`, `MUSB_DEVCTL`, plus helpers such as `musb_read_configdata()` and `musb_write_{tx,rx}{fun,hub}addr/port()`.
- Dependencies: includes `tusb6010.h` and assumes `musb->io.busctl_offset()` plus generic `musb_readb/writeb`.
- Integration role: core ABI between the common driver and hardware; nearly every host/gadget/platform file depends on these definitions.
- Risks: several bits have mode-specific meanings; WZC masks are critical for safe register writes; some helpers intentionally write through indexed or platform-remapped accessors, so misuse can silently corrupt unrelated endpoints.
- Study notes: keep this open while reading transfer code; many “we must clear X before Y” comments in other files only make sense with these bit definitions.

## `sources/bpf-next/drivers/usb/musb/musb_trace.c`
- Purpose: implements `musb_dbg()` as a tracepoint-backed logger instead of direct printk-style output.
- Important symbols: `musb_dbg()` packages variadic arguments into `struct va_format` and emits `trace_musb_log()`.
- Dependencies: `musb_trace.h` tracepoint definitions and `struct musb`.
- Integration role: common debug path used across host, gadget, DMA, and platform code.
- Risks: no functional logic, but trace-only logging means visibility depends on trace infrastructure rather than normal console logging.
- Study notes: useful for understanding why many files call `musb_dbg()` even when no obvious print backend appears nearby.

## `sources/bpf-next/drivers/usb/musb/musb_trace.h`
- Purpose: tracepoint schema for MUSB controller logging, state transitions, register accesses, URBs, gadget requests, ISR snapshots, and optional CPPI41 DMA events.
- Important symbols: `TRACE_EVENT(musb_log)`, `musb_state`, register read/write event classes (`musb_regb/regw/regl`), `musb_isr`, URB event class (`musb_urb_*`), gadget request event class (`musb_req_*`), and conditional `musb_cppi41_*`.
- Dependencies: Linux tracepoint infrastructure, `musb_core.h`, `linux/usb.h`, optional `cppi_dma.h`.
- Integration role: instrumentation contract for the rest of the driver; `musb_trace.c` only instantiates these definitions.
- Risks: trace fields capture internal pointers and hardware addresses; format stability matters for tooling, and conditional CPPI41 events mean trace availability depends on config.
- Study notes: the trace event set mirrors the driver’s major object lifecycles; good reference for request/URB state fields considered important by maintainers.

## `sources/bpf-next/drivers/usb/musb/musb_virthub.c`
- Purpose: virtual root-hub support for host mode, including port suspend/resume/reset, disconnect handling, hub-status reporting, and class-specific hub control requests.
- Important symbols: `musb_host_finish_resume()`, `musb_port_suspend()`, `musb_port_reset()`, `musb_root_disconnect()`, `musb_hub_status_data()`, `musb_hub_control()`, and helper `musb_has_gadget()`.
- Dependencies: usbcore hub emulation API, MUSB OTG state helpers, delayed work/timers, platform hooks for VBUS and root-reset boundaries.
- Integration role: provides the `hub_status_data`, `hub_control`, `bus_suspend`, and related backing logic used by the host `hc_driver`.
- Risks: `port1_status` is the authoritative shadow state and must stay synchronized with hardware and OTG state; some behavior is intentionally simplified (single-port hub, no overcurrent reporting); `start_musb` is deferred until after lock release.
- Study notes: read together with `musb_host_setup()` and the OTG state transitions in host/gadget files to understand when root-hub requests actually start or stop the controller.

## `sources/bpf-next/drivers/usb/musb/musbhsdma.c`
- Purpose: implementation of Mentor’s built-in HSDMA engine as a `dma_controller` backend for MUSB.
- Important symbols: `struct musb_dma_controller`, `struct musb_dma_channel`; channel ops `dma_channel_allocate()`, `dma_channel_release()`, `dma_channel_program()`, `dma_channel_abort()`; IRQ handler `dma_controller_irq()`; constructors `musbhs_dma_controller_create()` / `_noirq()` and destructor `musbhs_dma_controller_destroy()`.
- Dependencies: `musb_core.h`, `musb_dma.h`, platform IRQ resources, register helpers for DMA block and endpoint CSRs.
- Integration role: plugs into common host/gadget code through the abstract DMA controller API; platform glue such as OMAP enables it via `platform_ops`.
- Risks: strict 4-byte alignment requirement for RTL >= 1.8, channel state machine depends on `status` transitions being correct, TX completion handling must manipulate `DMAENAB/DMAMODE/TXPKTRDY` in the required order, and spurious IRQ recovery scans channels heuristically.
- Study notes: compare this backend with the common DMA call sites in `musb_gadget.c` and `musb_host.c`; the `desired_mode` and `actual_len` semantics are what those higher layers consume.

## `sources/bpf-next/drivers/usb/musb/omap2430.c`
- Purpose: OMAP2+/2430 glue layer that instantiates/configures the common MUSB core, manages PHY/transceiver integration, OTG mailbox events, runtime PM, and legacy/DT platform-device setup.
- Important symbols: `struct omap2430_glue`; mailbox path `omap2430_musb_mailbox()` -> `omap_musb_mailbox_work()` -> `omap_musb_set_mailbox()`; platform hooks `omap2430_musb_init/exit/enable/disable`; IRQ handler `omap2430_musb_interrupt()`; PM ops `omap2430_runtime_suspend/resume` plus system suspend/resume helpers; `omap2430_probe()/remove()`.
- Dependencies: DT properties (`mode`, `interface-type`, `num-eps`, `ram-bits`, `power`, `multipoint`, `ctrl-module`, IRQ names), PHY and OTG/transceiver frameworks, `omap_control_usb_set_mode()`, runtime PM, and optional Inventra DMA backend.
- Integration role: supplies `musb_platform_ops` with OMAP-specific quirks, DMA hookup, PHY/mailbox behavior, and wraps the common `musb-hdrc` child platform device.
- Risks: global `_glue` assumes one instance; many deferred-probe paths; suspend/resume uses multiple booleans (`is_runtime_suspended`, `needs_resume`, `phy_suspended`) that must stay consistent; legacy `ti,hwmods` resource-population path differs from normal OF node reuse.
- Study notes: the mailbox worker is the core OTG policy bridge here; follow how ID/VBUS events switch between `musb_set_host()`, `musb_set_peripheral()`, VBUS driving, and control-module mode writes.

## `sources/bpf-next/drivers/usb/musb/omap2430.h`
- Purpose: OMAP2430-specific OTG wrapper register offsets and bit definitions.
- Important symbols: `OTG_REVISION`, `OTG_SYSCONFIG`, `OTG_SYSSTATUS`, `OTG_INTERFSEL`, `OTG_SIMENABLE`, `OTG_FORCESTDBY`, plus mode bits like `UTMI_8BIT`, `ULPI_12PIN`, `ENABLEFORCE`, `RESETDONE`.
- Dependencies: platform code in `omap2430.c`.
- Integration role: low-level register ABI for the OMAP glue layer’s init, standby, and interface-selection logic.
- Risks: small header, but any mismatch in these SoC wrapper offsets breaks initialization and PM.
- Study notes: mainly referenced by `omap2430_low_level_init/exit()` and interface selection in `omap2430_musb_init()`.

## `sources/bpf-next/drivers/usb/musb/sunxi.c`
- Purpose: Allwinner sunxi glue layer with custom register-layout translation, extcon-driven host/device switching, PHY power/mode management, and platform instantiation of the common `musb-hdrc`.
- Important symbols: `struct sunxi_glue`; workqueue `sunxi_musb_work()` handles host-mode pending changes, VBUS/PHY power, and deferred `phy_set_mode()`; custom accessors `sunxi_musb_readb/writeb/readw/writew`, `sunxi_musb_fifo_offset()`, `sunxi_musb_ep_offset()`, `sunxi_musb_busctl_offset()` implement the nonstandard register map; platform ops include `set_mode`, `recover`, `set_vbus`, and reset hooks; per-compatible `sunxi_musb_cfg` selects endpoint count and quirks.
- Dependencies: extcon, PHY framework, generic USB PHY registration, clocks/resets/SRAM, DT `dr_mode`, compatible match data, and the common MUSB core.
- Integration role: adapts a nonstandard sunxi MUSB block to the common driver by overriding register I/O and by managing role/PHY behavior outside the core.
- Risks: global `sunxi_musb` means the accessor model is effectively singleton; runtime PM is intentionally bypassed; absent testmode and partial configdata emulation can surprise generic code; workqueue-based host/mode changes are required because PHY operations may sleep.
- Study notes: this is the clearest example of why `musb_io` exists; compare its accessor overrides with `musb_io.h` and `musb_regs.h` to see how the common code stays platform-agnostic.
