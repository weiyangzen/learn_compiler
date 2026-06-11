## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-gadget.h`
- Purpose: internal hardware/driver contract for the Cadence USBHS gadget driver. It defines MMIO register layouts, ADMA/TRB formats, endpoint/request/device state, and the internal function prototypes used by the implementation.
- Important symbols: `struct cdns2_ep0_regs`, `cdns2_epx_regs`, `cdns2_interrupt_regs`, `cdns2_usb_regs`, `cdns2_adma_regs`; TRB constants like `TRBS_PER_SEGMENT`, `TRB_NORMAL`, `TRB_LINK`, `TRB_CYCLE`; endpoint state bits like `EP_ENABLED`, `EP_STALLED`, `EP_RING_FULL`; core runtime structs `cdns2_ring`, `cdns2_endpoint`, `cdns2_request`, `cdns2_device`.
- Dependencies: Linux gadget core types (`usb_ep`, `usb_request`, `usb_gadget`), DMA types, workqueues, list management, and little-endian MMIO fields. The header assumes callers use proper `readb/readw/readl` style access around these packed register structs.
- Integration role: shared backbone for the Cadence driver family. `cdns2-pci.c` seeds a `cdns2_device`, tracepoints inspect these structs, and the unseen gadget implementation must honor the TRB ring model, endpoint selection, and EP0 state machine declared here.
- Risks: the packed register layouts are ABI-critical; any offset mistake breaks hardware access. TRB buffering has strict 4 KB boundary rules. `eps_supported` encoding and `CDNS2_IF_EP_EXIST()` are subtle and worth tracing carefully before modifying endpoint-discovery logic. The presence of WA1 workaround fields shows controller-specific corner cases exist outside the generic ring model.
- Study notes: start from `cdns2_device`, then follow `cdns2_endpoint` ring ownership fields (`pcs`, `ccs`, `enqueue`, `dequeue`) and EP0 stages (`CDNS2_SETUP_STAGE`..`STATUS_STAGE`) into the implementation.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-pci.c`
- Purpose: PCI glue for the Cadence gadget controller. It validates the PCI function/class, enables the device, maps BAR 0, fills a `cdns2_device`, and hands off to `cdns2_gadget_init()`.
- Important symbols: `cdns2_pci_probe()`, `cdns2_pci_remove()`, suspend/resume wrappers, `cdns2_pci_ids`, `cdns2_pci_driver`. Probe hardcodes `eps_supported = 0x000f000f` and 16 KB TX/RX on-chip buffers.
- Dependencies: PCI managed-resource APIs (`pcim_enable_device`, `devm_ioremap`, `devm_request_mem_region`), runtime PM, and the Cadence internal header.
- Integration role: minimal transport layer between PCI enumeration and the controller-specific gadget core. All real USB behavior is delegated to `cdns2_gadget_init/remove/suspend/resume`.
- Risks: the glue assumes a specific PCI function layout (`devfn == 0`, device class `PCI_CLASS_SERIAL_USB_DEVICE`) and fixed endpoint/buffer capabilities instead of discovering them from hardware. Resume always passes `hibernated = 1` to `cdns2_gadget_resume()`, so that semantic matters.
- Study notes: this file is useful mostly for platform assumptions and power-management entry points, not transfer logic.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-trace.c`
- Purpose: tracepoint instantiation unit for the Cadence gadget driver.
- Important symbols: `CREATE_TRACE_POINTS` followed by inclusion of `cdns2-trace.h`.
- Dependencies: the trace header contains all event definitions; this file only triggers code generation.
- Integration role: required by Linux tracepoint infrastructure so the events declared in the header have one translation unit that defines them.
- Risks: none in local logic; correctness depends entirely on header include discipline.
- Study notes: ignore this file for behavior analysis and read `cdns2-trace.h` instead.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-trace.h`
- Purpose: ftrace/tracepoint definitions for Cadence gadget events, covering control flow, IRQs, requests, TRBs, ring dumps, and endpoint configuration.
- Important symbols: event classes `cdns2_log_enable_disable`, `cdns2_log_simple`, `cdns2_log_doorbell`, `cdns2_log_usb_irq`, `cdns2_log_request`, `cdns2_log_trb`, `cdns2_log_ring`, `cdns2_log_ep`; concrete events such as `cdns2_pullup`, `cdns2_ep0_irq`, `cdns2_request_enqueue`, `cdns2_queue_trb`, `cdns2_ring`, `cdns2_epx_hw_cfg`.
- Dependencies: Linux tracepoint macros, USB descriptor helpers, `cdns2-gadget.h`, and string-decoder helpers from `cdns2-debug.h`. Some events read live MMIO registers with `readl/readw/readb` during `TP_fast_assign`.
- Integration role: observability layer for the Cadence driver. It exposes enough state to reconstruct EP0 control sequencing, DMA doorbells, per-request TRB placement, and endpoint register programming.
- Risks: some events are expensive. `cdns2_ring` copies the full endpoint struct plus an entire TRB segment into dynamic trace buffers. Several events dereference endpoint descriptors or read hardware registers at trace time, so invalid lifetimes or racing state can distort output. Trace callers need valid `pep->endpoint.desc` for `usb_endpoint_type()`.
- Study notes: use these definitions as a map of the driver’s important transitions. The event names effectively document the internal workflow even without the rest of the implementation.

## `sources/bpf-next/drivers/usb/gadget/udc/core.c`
- Purpose: generic UDC framework used by all gadget-device controllers. It wraps endpoint ops, manages gadget/UDC registration and binding, handles connect/disconnect policy, DMA mapping helpers, sysfs exposure, and gadget-bus matching.
- Important symbols: internal `struct usb_udc`; wrapper APIs `usb_ep_enable/disable/queue/dequeue/set_halt/...`, `usb_gadget_*` helpers, DMA helpers `usb_gadget_map_request*`, registration helpers `usb_initialize_gadget`, `usb_add_gadget*`, `usb_del_gadget*`, binding path `gadget_bind_driver()/gadget_unbind_driver()`, and sysfs attributes such as `soft_connect`, `state`, `function`.
- Dependencies: Linux device model, bus/class registration, workqueues, DMA mapping, gadget core interfaces, and tracing (`trace.h`).
- Integration role: this is the central mediation layer between UDC implementations and gadget function drivers. Every controller driver in this subset plugs into these lifecycles, especially `udc_start/udc_stop`, pullup handling, reset notification, and request giveback.
- Risks: locking is split between `udc_lock` and per-UDC `connect_lock`, so drivers must follow the callback-suppression contract precisely. `soft_connect_store()` ignores return values from start/connect/disconnect/stop calls. The `USB_UDC_ATTR` macro appears wrong: it prints `gadget->name` with `"%d"` for boolean-like attributes (`is_otg`, `is_selfpowered`, etc.), which looks like a visible bug in sysfs output generation.
- Study notes: the most important path is `usb_add_gadget()` -> driver registration -> `gadget_bind_driver()` -> `usb_gadget_udc_start_locked()` -> pullup/connect control. For teardown, study the reverse order plus async-callback disabling.

## `sources/bpf-next/drivers/usb/gadget/udc/dummy_hcd.c`
- Purpose: in-kernel USB host+gadget emulator. It simulates both a UDC and an HCD so gadget drivers and host drivers can talk without real hardware.
- Important symbols: module params `is_super_speed`, `is_high_speed`, `num`; gadget-side structs `dummy_ep`, `dummy_request`, `dummy`; host-side structs `dummy_hcd`, `urbp`; gadget ops `dummy_ops`, endpoint ops `dummy_ep_ops`, host controller `dummy_hcd`; core engines `dummy_queue()`, `dummy_timer()`, `transfer()`, `dummy_hub_control()`, `dummy_udc_probe()`, `dummy_hcd_probe()`.
- Dependencies: gadget core, HCD framework, platform devices, hrtimers, scatter-gather iterators, USB descriptor helpers, and the generic UDC core.
- Integration role: testing harness and behavioral reference. It exercises UDC core registration, async callback suppression, reset/suspend/resume paths, endpoint matching, request giveback, and root-hub control logic in one self-contained module.
- Risks: the emulation is intentionally approximate. Isochronous transfers are declared unsupported even though some validation/hub paths mention them. Timing and bandwidth are synthetic. There are at least two visible code concerns: `dummy_start_ss()` has dead code after `return 0`, so the `urbs` sysfs file is never created there; stream bookkeeping also looks suspect because helpers like `get_max_streams_for_pipe()` expect a pipe value but some callers pass an endpoint number, which can collapse indexing/direction handling.
- Study notes: read this file as two linked halves. Gadget requests queue on `dummy_ep::queue`; host URBs queue on `dummy_hcd::urbp_list`; `dummy_timer()` advances both sides and enforces simplified USB packet semantics.

## `sources/bpf-next/drivers/usb/gadget/udc/fsl_qe_udc.c`
- Purpose: Freescale QE/CPM USB device-controller driver. It implements endpoint setup, BD-ring management, EP0 enumeration handling, IRQ-driven RX/TX, DMA buffer management, and registration with the gadget core.
- Important symbols: request lifecycle helpers `done()`/`nuke()`, endpoint control helpers `qe_eprx_stall_change()`, `qe_eptx_stall_change()`, `qe_ep_reset()`, BD setup `qe_ep_bd_init()`, `qe_ep_rxbd_update()`, RX/TX paths `qe_ep0_rx()`, `qe_ep_rx()`, `qe_ep_tx()`, `qe_ep_txconf()`, control-request flow `setup_received_handle()`, gadget ops `qe_gadget_ops`, IRQ handler `qe_udc_irq()`, probe/remove `qe_udc_probe()`/`qe_udc_remove()`.
- Dependencies: Freescale QE/CPM support (`qe_issue_cmd`, `cpm_command`, MURAM allocators), device tree, DMA APIs, big-endian MMIO helpers, tasklets, and generic gadget/UDC core.
- Integration role: hardware-specific UDC implementation layered under `usb_add_gadget_udc_release()`. It translates generic `usb_ep_ops` and `usb_gadget_ops` into QE buffer-descriptor rings and controller commands.
- Risks: DMA handling is old-school and delicate, with `virt_to_phys()` attempted before falling back to `dma_map_single()`. EP0 has a hand-rolled state machine with explicit stalls on unexpected sequencing. A visible bug/risk: `__qe_ep_queue()` computes `reval` from send/receive priming but returns `0` unconditionally, so failures there are silently ignored. Error unwinding also depends on multiple map/free flags staying consistent.
- Study notes: follow the lifecycle `qe_udc_probe()` -> `qe_ep_init(ep0)` -> `fsl_qe_start()` -> RX/TX IRQs. For transfers, the key state is split across `qe_ep` ring pointers (`n_rxbd`, `e_rxbd`, `n_txbd`, `c_txbd`) and EP0 state variables in `qe_udc`.

## `sources/bpf-next/drivers/usb/gadget/udc/fsl_qe_udc.h`
- Purpose: internal definitions for the Freescale QE/CPM UDC driver, including register/parameter RAM layouts, BD bitfields, endpoint/frame/request/device structs, and controller constants.
- Important symbols: hardware limits like `USB_MAX_ENDPOINTS`, `USB_BDRING_LEN_RX`, `MIN_EMPTY_BDS`; register masks such as `USB_E_*`, `USB_THS_*`, `USB_RHS_*`; parameter RAM structs `usb_device_para` and `usb_ep_para`; EP0 states `WAIT_FOR_SETUP`..`DATA_STATE_RECV`; frame metadata `struct qe_frame` with `PID_*`, `ZLP`, `FRAME_ERROR`; runtime structs `qe_req`, `qe_ep`, `qe_udc`; BD bits `T_*` and `R_*`.
- Dependencies: gadget core types plus Freescale/QE-specific types like `struct qe_bd` and `struct usb_ctlr`, which are provided by headers included by the `.c` file.
- Integration role: single source of truth for the QE driver’s internal ABI. The implementation in `fsl_qe_udc.c` uses these macros to interpret controller state, schedule DMA buffers, and manage control/data phases.
- Risks: many macros assume initialized endpoint descriptors, especially `ep_index()` and `ep_is_in()`. Ring sizes are large and policy-heavy (`USB_BDRING_LEN_RX = 256`, `MIN_EMPTY_BDS = 128`), so memory pressure and flow-control behavior are baked into the header. The design exposes a lot of mutable state in `qe_ep`/`qe_udc`, so correctness depends on strict lock discipline in the implementation.
- Study notes: read this header before the `.c` file. The driver logic is much easier to follow once the frame bits, EP0 states, and BD status fields are familiar.
