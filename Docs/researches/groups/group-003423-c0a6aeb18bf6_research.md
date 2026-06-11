## `sources/bpf-next/drivers/usb/gadget/udc/bcm63xx_udc.c`
- Purpose: Linux UDC driver for BCM63xx high/full-speed USB device hardware. It bridges the gadget API to Broadcom USBD + IUDMA blocks, with explicit ep0 state-machine handling and per-endpoint DMA rings.
- Important symbols: `bcm63xx_udc`, `bcm63xx_ep`, `iudma_ch`, `bcm63xx_req`; fixed endpoint metadata in `bcm63xx_ep_info[]`; DMA topology in `iudma_defaults[]`; module params `use_fullspeed` and `irq_coalesce`; ep0 states in `enum bcm63xx_ep0_state`.
- Dependencies: Linux gadget core, DMA mapping, workqueues, debugfs, Broadcom SoC headers (`bcm63xx_*`, register macros, `bcm_enet_desc`). Hardware access is split between USBD registers and per-channel DMA register windows.
- Integration role: probe maps two MMIO resources, allocates BD rings, requests one control IRQ plus six DMA IRQs, registers `usb_gadget_ops`, and exposes debugfs state dumps. `bcm63xx_udc_start/stop/pullup` coordinate clocks, PHY mode, FIFO setup, and gadget binding.
- Risks: endpoint layout is largely hardcoded to a CDC/RNDIS-oriented hardware configuration; RX coalescing is explicitly documented as less reliable; shutdown/reset paths rely on workqueue-driven ep0 sequencing; `bcm63xx_init_udc_hw()` returns `0` even after `iudma_init()` failure, so probe can miss initialization errors.
- Study notes: ep0 is the core complexity. Hardware auto-acks some standard requests, so the driver “spoofs” `SET_CONFIGURATION`/`SET_INTERFACE` back into the gadget driver. Normal data endpoints use queued `usb_request` lists plus DMA completion ISR chaining.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/Kconfig`
- Purpose: build-time switch for the Broadcom USB3 BDC gadget controller driver.
- Important configuration: `CONFIG_USB_BDC_UDC` is `tristate`, depends on `USB_GADGET && HAS_DMA`, and defaults to `ARCH_BRCMSTB`.
- Integration role: enables compilation/packaging of the `bdc` driver as built-in or module.
- Study notes: no runtime behavior here; the main signal is that the driver assumes DMA-capable Broadcom STB-class hardware.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/Makefile`
- Purpose: object composition for the BDC driver.
- Important configuration: `bdc.o` is built from `bdc_core.o bdc_cmd.o bdc_ep.o bdc_udc.o`, with `bdc_dbg.o` added only under `CONFIG_USB_GADGET_VERBOSE`.
- Integration role: shows the module is split into core/hardware control, command submission, endpoint logic, UDC glue, and optional verbose debug support.
- Study notes: debug code is compile-time optional, not just runtime gated.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc.h`
- Purpose: central hardware/software contract for the BDC USB3 gadget driver: register map, bitfields, limits, state enums, core structs, and cross-file prototypes.
- Important symbols: controller constants like `BDC_CMD_TIMEOUT`, `NUM_SR_ENTRIES`, `NUM_BDS_PER_TABLE`; hardware structs `bdc_bd`, `bdc_sr`; software structs `bd_list`, `bd_transfer`, `bdc_req`, `bdc_ep`, `srr`, `bdc`; ep0/link enums `bdc_ep0_state`, `bdc_link_state`.
- Dependencies: gadget core, DMA APIs, debugfs types, endian helpers, unaligned accessors. Inline `bdc_readl/bdc_writel` centralize MMIO access.
- Integration role: every `.c` file depends on this header for shared layout and register semantics; the `bdc` object owns gadget state, PHYs, scratchpad, status ring, callback vectors, and delayed remote-wake work.
- Risks: register/bitfield density is high, endpoint numbering is hardware-specific (`1` is ep0, then `1out/1in/...`), and many behaviors depend on software-maintained flags (`BDC_EP_ENABLED`, `STALL`, `STOP`, `ignore_next_sr`).
- Study notes: learn the endpoint numbering and BD ring model first; most later logic is manipulating `bd_list` indices and decoding SR/XSF events against these structures.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_cmd.c`
- Purpose: encapsulates BDC command-processor transactions for endpoint/device management and wake notifications.
- Important symbols: low-level `bdc_issue_cmd()` and `bdc_submit_cmd()`; exported helpers `bdc_config_ep`, `bdc_dconfig_ep`, `bdc_ep_bla`, `bdc_address_device`, `bdc_function_wake[_fh]`, `bdc_ep_set_stall`, `bdc_ep_clear_stall`, `bdc_stop_ep`.
- Dependencies: MMIO via `bdc_{readl,writel}`, command bit macros from `bdc.h`, optional debug dumps from `bdc_dbg.h`.
- Integration role: higher-level endpoint and UDC code call these wrappers instead of composing command words directly; this file is the only visible place translating hardware completion codes into Linux errors.
- Risks: commands are synchronous busy-waits in microsecond loops; `bdc_ep_clear_stall()` intentionally stalls non-ep0 endpoints before reset to restore sequence numbers; recovery relies on `bdc_notify_xfr()` after reset/clear-stall.
- Study notes: the important conceptual split is device commands (`DVC`, `DNC`, `FH`) vs endpoint commands (`EPC`, `EPO`, `BLA`).

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_cmd.h`
- Purpose: public prototypes for command helpers implemented in `bdc_cmd.c`.
- Important symbols: declarations for addressing, endpoint configure/deconfigure/stop/stall, dequeue-pointer update, and remote wake commands.
- Integration role: consumed by endpoint and UDC layers.
- Study notes: small header, but it defines the command API surface between policy code and hardware-command code.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_core.c`
- Purpose: hardware bring-up/teardown, memory allocation, PHY/clock handling, suspend/resume, and platform-driver probe/remove for the BDC controller.
- Important symbols: controller state transitions `bdc_stop/reset/run`; memory lifecycle `scratchpad_setup`, `setup_srr`, `bdc_mem_alloc/init/free`, `bdc_reinit`; platform entry points `bdc_probe/remove`; PM hooks `bdc_suspend/resume`.
- Dependencies: platform/MMIO/DMA/PHY/clk/of APIs, plus `bdc_udc_init/exit` for gadget registration.
- Integration role: probe maps registers, counts PHYs, selects DMA mask based on `BDC_P64`, initializes controller memory and hardware, then hands off to the gadget-facing UDC layer.
- Risks: reinit paths are central to disconnect/reset recovery; state is partly preserved across resume depending on `gadget.speed`; memory allocation and hardware init are tightly coupled, so partial-failure cleanup correctness matters.
- Study notes: this file owns global controller lifetime; endpoint-level behavior lives elsewhere. Understand `bdc_mem_init(reinit)` because it decides what is reset only once versus on controller recovery.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_dbg.c`
- Purpose: verbose debug dump helpers for registers, endpoint status, status-report rings, and BD lists.
- Important symbols: `bdc_dbg_regs`, `bdc_dump_epsts`, `bdc_dbg_srr`, `bdc_dbg_bd_list`.
- Dependencies: verbose device logging plus structure/register definitions from `bdc.h`.
- Integration role: called from command, core, and endpoint code when `CONFIG_USB_GADGET_VERBOSE` is enabled.
- Risks: debug-only, but useful for understanding ring state and hardware pointer drift; no locking is enforced here.
- Study notes: `bdc_dbg_bd_list()` is the most informative helper when tracing enqueue/dequeue bugs because it prints both virtual and DMA addresses plus raw BD words.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_dbg.h`
- Purpose: conditional debug API wrapper.
- Important configuration: real declarations are exposed only with `CONFIG_USB_GADGET_VERBOSE`; otherwise inline no-op stubs compile callers away.
- Integration role: keeps debug instrumentation lightweight in normal builds.
- Study notes: this pattern explains why core/endpoint files can call debug helpers unconditionally.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_ep.c`
- Purpose: endpoint implementation for BDC, including BD-list allocation/chaining, request queueing/dequeueing, ep0 request handling, transfer completion processing, and gadget `usb_ep_ops`.
- Important symbols: BD-ring helpers (`ep_bd_list_alloc/free`, `bd_available_ep`, `setup_bd_list_xfr`, `bdc_queue_xfr`); completion path `handle_xsr_succ_status`; ep0 handlers `bdc_xsf_ep0_*`, `handle_control_request`; endpoint ops `bdc_gadget_ep_*`; endpoint creation `init_ep`, `bdc_init_ep`.
- Dependencies: command layer (`bdc_cmd.h`), debug helpers, gadget core, DMA mapping, USB control request definitions.
- Integration role: this is the main policy/queueing layer. It converts `usb_request`s into chained BDs, updates software ring indices, interprets status reports, and handles standard control requests before optionally delegating to gadget drivers.
- Risks: BD arithmetic is subtle due to chained tables and ring wrap; ep0 logic mixes hardware-assisted request handling with software delegation; `ep_dequeue()` depends on reading hardware dequeue pointers and mutating in-flight BDs or issuing `BLA`, which is error-prone under disconnect/reset.
- Study notes: separate the two big concerns: non-ep0 data-plane ring management, and ep0 protocol machine. Also note the hardware numbering convention: ep0 is index `1`, not `0`.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_ep.h`
- Purpose: endpoint-layer public API for BDC internals.
- Important symbols: `bdc_init_ep`, `bdc_ep_disable`, `bdc_ep_enable`, `bdc_free_ep`.
- Integration role: consumed mainly by `bdc_udc.c` and core lifetime code.
- Study notes: very small header; the actual behavior is all in `bdc_ep.c`.

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_udc.c`
- Purpose: gadget-facing UDC glue for BDC: interrupt dispatch, connect/disconnect handling, pullup/wakeup/self-powered operations, ep0 bring-up on connect, and registration with the Linux UDC framework.
- Important symbols: upstream-port handlers `bdc_sr_uspc`, `bdc_uspc_connected/disconnected`; threaded IRQ flow `bdc_udc_interrupt`; gadget ops `bdc_udc_start/stop/pullup/set_selfpowered/wakeup`; init/exit `bdc_udc_init/exit`.
- Dependencies: endpoint layer, command layer, delayed work for function-wake notifications, Linux gadget core.
- Integration role: completes the controller stack by registering the gadget, enabling ep0 early, reacting to status reports, and bridging port/link events to gadget-driver callbacks like `disconnect`, `suspend`, `resume`, and `usb_gadget_udc_reset`.
- Risks: connect/disconnect and remote-wakeup flows are stateful and timing-sensitive; ep0 is configured only after speed is known from connect status; `bdc_udc_interrupt()` may trigger `bdc_reinit()` after consuming status reports, so post-disconnect recovery depends on correct flagging.
- Study notes: this file is where hardware “port events” become Linux gadget lifecycle events. The delayed function-wake notification logic is USB3-specific and easy to miss.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/Kconfig`
- Purpose: build-time option for the Cadence USBHS PCI gadget controller.
- Important configuration: `CONFIG_USB_CDNS2_UDC` is `tristate`, depends on `USB_PCI && ACPI && HAS_DMA`, and builds module `cdns2-udc-pci.ko`.
- Integration role: selects the PCI/ACPI Cadence high-speed gadget controller support.
- Study notes: unlike Broadcom BDC, this targets PCI-based USB2 HS hardware, not a SoC-local USB3 block.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/Makefile`
- Purpose: object layout for the Cadence USBHS gadget driver.
- Important configuration: `cdns2-udc-pci.o` is assembled from `cdns2-pci.o cdns2-gadget.o cdns2-ep0.o`, with `cdns2-trace.o` added when tracing is enabled; custom include flags support generated trace headers.
- Integration role: shows a split between PCI transport, generic gadget/data-plane logic, and ep0-specific control handling.
- Study notes: trace support is a first-class part of the driver build.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-debug.h`
- Purpose: inline string-formatting helpers for tracing/debugging Cadence USBHS interrupts and TRB rings.
- Important symbols: `cdns2_decode_usb_irq`, `cdns2_decode_dma_irq`, `cdns2_decode_epx_irq`, `cdns2_decode_ep0_irq`, `cdns2_raw_ring`, `cdns2_decode_trb`, `cdns2_trb_type_string`.
- Dependencies: Cadence register/TRB macros and endpoint/ring types from other cdns2 headers.
- Integration role: assists diagnostics without changing functional paths; decodes raw IRQ bits, TRB contents, and whole transfer rings into readable strings.
- Risks: formatted output may truncate; helper assumes `TRBS_PER_SEGMENT <= 40` for full ring dumps.
- Study notes: good reference for understanding the Cadence TRB format and interrupt vocabulary.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-ep0.c`
- Purpose: dedicated ep0/control-transfer engine for the Cadence USBHS gadget driver.
- Important symbols: setup parsing `cdns2_handle_setup_packet`; ep0 DMA enqueue `cdns2_ep0_enqueue`; control-request helpers for `SET_ADDRESS`, `SET_CONFIGURATION`, `GET_STATUS`, `SET/CLEAR_FEATURE`; stage helpers `cdns2_ep0_stall`, `cdns2_status_stage`, `cdns2_transfer_completed`; ep0 ops `cdns2_gadget_ep0_*`.
- Dependencies: gadget core, composite helpers, Cadence device/endpoint abstractions, trace hooks.
- Integration role: handles SETUP packets directly from controller registers, delegates unsupported requests to the bound gadget driver, tracks `pdev->ep0_stage`, and synthesizes software completion for status stages that lack hardware completion interrupts.
- Risks: stage handling depends on `cdns2_check_new_setup()` to detect overwritten SETUP packets; status-stage completion for `SET_CONFIGURATION` is special-cased via workqueue callback; endpoint index mapping from `wIndex` is controller-specific.
- Study notes: this file cleanly isolates ep0 from the general TRB data path. The subtle bit is that controller auto-acks some control behavior, so software sometimes only tracks state, not the packet itself.

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-gadget.c`
- Purpose: main Cadence USBHS gadget/data-plane implementation: endpoint ring allocation, TRB preparation, DMA interrupt handling, stall/dequeue logic, endpoint matching/configuration, gadget lifecycle, and runtime PM integration.
- Important symbols: ring helpers `cdns2_alloc_tr_segment`, `cdns2_prepare_ring`, `cdns2_ep_tx_bulk`, `cdns2_ep_tx_isoc`, `cdns2_ep_run_transfer`, `cdns2_transfer_completed`; workaround helpers `cdns2_wa1_*`; endpoint ops `cdns2_gadget_ep_*`; IRQ flow `cdns2_usb_irq_handler`, `cdns2_thread_irq_handler`; gadget lifetime `cdns2_gadget_init/start/remove/suspend/resume`.
- Dependencies: DMA pools, runtime PM, threaded IRQs, property APIs, TRB/register macros from `cdns2-gadget.h`, and ep0 logic from `cdns2-ep0.c`.
- Integration role: this is the non-ep0 core of the Cadence driver. It owns endpoint objects, on-chip buffer allocation, request mapping, TRB submission, interrupt-driven completions, stall/wedge behavior, and UDC registration.
- Risks: the “Work around 1” stale-address bug materially shapes ring handling; ISO transfer logic is more complex than bulk due to split/TRB sizing and skip/TRBERR recovery; dequeue mutates in-flight TRBs into LINK TRBs; many paths rely on precise cycle-bit and doorbell ordering with memory barriers.
- Study notes: understand three layers in order: endpoint discovery/matching, TRB-ring production/consumption, then threaded interrupt handling. The comments around WA1 and isochronous special cases are essential for reasoning about correctness.
