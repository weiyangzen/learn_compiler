## `sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.c`

- Purpose: full host-side FOTG210 HCD, modeled closely on Linux EHCI. It owns controller bring-up/shutdown, root-hub emulation, async/periodic/iso scheduling, IRQ handling, debugfs/sysfs exposure, DMA pool management, and USB core `hc_driver` registration.
- Important symbols/configuration:
  - Module params `log2_irq_thresh`, `park`, `hird` tune IRQ latency, async parking, and LPM resume duration.
  - Scheduler knobs `FOTG210_TUNE_*` and `FOTG210_TUNE_FLS` shape retry count, NAK throttle, mult, and frame-list length.
  - Debug helpers `dbg_*`, debugfs files `async` / `periodic` / `registers`, and sysfs attribute `uframe_periodic_max`.
  - Timer machinery is centralized in `event_delays_ns[]`, `event_handlers[]`, `fotg210_enable_event()`, and `fotg210_hrtimer_func()`.
- Dependencies/integration:
  - Consumes hardware layout and queue descriptor definitions from [`fotg210-hcd.h`](sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.h).
  - Uses common device wrapper from [`fotg210.h`](sources/bpf-next/drivers/usb/fotg210/fotg210.h), Linux USB HCD APIs, DMA pools/coherent memory, debugfs, sysfs, and OTG registers.
  - Probe path is `fotg210_hcd_probe()` -> `fotg210_setup()` -> `fotg210_init()` -> `usb_add_hcd()`.
- Risks:
  - Very stateful lock/timer/unlink logic: `qh_state`, `async_unlink*`, `intr_unlink*`, `scanning/need_rescan`, and giveback lock drops are easy places for race regressions.
  - `event_delays_ns[]` and `event_handlers[]` must stay in enum order from the header.
  - Endpoint/port handling assumes a single root-port register path in practice; hub code is not obviously generalized beyond the visible `port_status` register.
  - Short-read, TT-buffer-clear, and retry behavior intentionally encode silicon/workaround assumptions; changing them affects correctness more than performance.
- Study notes:
  - Main data-flow entry points are `fotg210_urb_enqueue()` / `fotg210_urb_dequeue()`.
  - Async path centers on `qh_urb_transaction()`, `submit_async()`, `scan_async()`, `end_unlink_async()`.
  - Periodic interrupt path centers on `qh_schedule()`, `intr_submit()`, `scan_intr()`.
  - Isochronous path uses `fotg210_iso_stream`, `itd_*()` helpers, and `scan_isoc()`.
  - Root-hub behavior lives in `fotg210_hub_status_data()` and `fotg210_hub_control()`.

## `sources/bpf-next/drivers/usb/fotg210/fotg210-hcd.h`

- Purpose: host-controller private ABI for the FOTG210 HCD. It defines register blocks, EHCI-like descriptor layouts, queue state objects, scheduling metadata, endian wrappers, and helper macros used by the `.c` implementation.
- Important symbols/configuration:
  - `struct fotg210_hcd` is the core runtime state: timers, lock, async/periodic queues, root-hub port bits, DMA pools, stats, and shared controller pointer.
  - Hardware descriptor structs: `fotg210_qtd`, `fotg210_qh_hw`, `fotg210_qh`, `fotg210_itd`, `fotg210_fstn`, `fotg210_iso_stream`, `fotg210_iso_sched`.
  - Register definitions: `fotg210_caps`, `fotg210_regs`, plus `CMD_*`, `STS_*`, `PORT_*`, `QTD_*`, `QH_*`, and iTD bitfields.
  - Event enum `fotg210_hrtimer_event` is contractually tied to arrays in the C file.
- Dependencies/integration:
  - Includes `linux/usb/ehci-dbgp.h` for debug-port support.
  - Exposes `hcd_to_fotg210()` / `fotg210_to_hcd()` bridge helpers to Linux USB core objects.
  - Shared root-hub speed helpers use OTG CSR bits rather than only EHCI `PORTSC`.
- Risks:
  - Endianness comments describe dynamic BE/LE support, but visible helpers are effectively little-endian only (`readl/writel`, `cpu_to_le32`, `le32_to_cpu`, BE feature macros hardwired to `0`).
  - `FOTG210_MAX_ROOT_PORTS` is fixed at `1`; any wider hardware variant would need structural changes, not just register decoding.
  - Multiple low-level macros encode pointer tags and alignment assumptions; descriptor corruption bugs will often manifest as schedule traversal failures rather than obvious faults.
- Study notes:
  - Read this header before the C file; most of the C logic is manipulating these exact overlays and state flags.
  - The most important mental model is the split between hardware-visible fields (`hw_*`) and software-only linkage/list state.

## `sources/bpf-next/drivers/usb/fotg210/fotg210-udc.c`

- Purpose: device-side USB gadget controller driver. It handles endpoint enable/disable, request queueing, control endpoint setup processing, DMA-based FIFO transfers, IRQ dispatch, gadget registration, PHY/VBUS hooks, and probe/remove.
- Important symbols/configuration:
  - Endpoint ops: `fotg210_ep_ops`; gadget ops: `fotg210_gadget_ops`.
  - Control-path handlers: `fotg210_setup_packet()`, `fotg210_get_status()`, `fotg210_set_address()`, `fotg210_set_feature()`, `fotg210_clear_feature()`.
  - DMA path: `fotg210_start_dma()` -> `fotg210_enable_dma()` -> `fotg210_wait_dma_done()` -> `fotg210_disable_dma()`.
  - IRQ groups split into group 0 control, group 1 FIFO, group 2 bus/DMA events in `fotg210_irq()`.
- Dependencies/integration:
  - Uses shared controller wrapper from [`fotg210.h`](sources/bpf-next/drivers/usb/fotg210/fotg210.h) and device-register definitions from [`fotg210-udc.h`](sources/bpf-next/drivers/usb/fotg210/fotg210-udc.h).
  - Integrates with Linux gadget core (`usb_add_gadget_udc`, `usb_gadget_giveback_request`), OTG/PHY notification, and platform IRQ plumbing.
- Risks:
  - File header says “supports Bulk transfer so far”, but non-EP0 capabilities advertise iso/bulk/int; visible implementation is much more bulk/control-shaped than full multi-transfer-type support.
  - `fotg210_ep_release()` zeroes `ep->epnum` before calling `fotg210_reset_tseq()`, so the reset path is invoked with endpoint 0 rather than the released endpoint.
  - `fotg210_start_dma()` maps OUT transfers with `DMA_FROM_DEVICE` but always unmaps with `DMA_TO_DEVICE`; that is a visible DMA-direction mismatch.
  - `fotg210_wait_dma_done()` busy-polls controller state and can spin in contexts where long polling is undesirable.
  - Control-request validation is narrow; many standard requests are either minimally handled or delegated to the gadget driver.
- Study notes:
  - Request lifecycle is `fotg210_ep_queue()` -> IRQ/DMA helpers -> `fotg210_done()`.
  - Endpoint 0 is partly controller-handled and partly delegated; follow `fotg210_setup_packet()` carefully to see which standard requests never reach the gadget driver.
  - FIFO/endpoint mapping is hardware-specific and non-obvious; `fotg210_fifo_ep_mapping()` is the key setup routine.

## `sources/bpf-next/drivers/usb/fotg210/fotg210-udc.h`

- Purpose: device-controller private header. It defines register offsets/bitfields, endpoint/request/controller structs, and gadget-side helper macros for the FOTG210 UDC.
- Important symbols/configuration:
  - Core state structs: `fotg210_request`, `fotg210_ep`, `fotg210_udc`.
  - Register maps cover interrupt groups, endpoint max-packet registers, FIFO mapping/configuration, DMA control, and control endpoint status.
  - Limits `FOTG210_MAX_NUM_EP` = 5 and `FOTG210_MAX_FIFO_NUM` = 4 shape the driver’s static endpoint/fifo arrays.
- Dependencies/integration:
  - Consumed directly by [`fotg210-udc.c`](sources/bpf-next/drivers/usb/fotg210/fotg210-udc.c).
  - `struct fotg210_udc` embeds Linux gadget objects and keeps a backpointer to shared `struct fotg210`.
- Risks:
  - Many macros rely on endpoint/fifo numbers being 1-based in hardware programming but 0-based in arrays; off-by-one mistakes are easy.
  - Several field encodings are composed with shifts in macros such as `EPMAP_*`, `FIFOMAP_*`, `FIFOCF_*`; they deserve scrutiny if endpoint routing misbehaves.
  - The struct advertises general endpoint capabilities, but the implementation comments imply only partial transfer-type support.
- Study notes:
  - This header is the map for understanding UDC register writes; pairing each helper in the C file with its macro here makes the control flow much easier to follow.

## `sources/bpf-next/drivers/usb/fotg210/fotg210.h`

- Purpose: tiny shared integration header for the combined FOTG210 OTG block. It defines the top-level controller wrapper used by both host and gadget sides and exposes feature-gated probe/remove/init entry points.
- Important symbols/configuration:
  - `struct fotg210` holds `dev`, resource, base MMIO pointer, clock, regmap, and selected `gemini_port`.
  - `fotg210_vbus()` is the shared external VBUS-control hook used by gadget mode.
  - `#ifdef CONFIG_USB_FOTG210_HCD` / `CONFIG_USB_FOTG210_UDC` provide real declarations or stub no-op fallbacks.
- Dependencies/integration:
  - Included by both host and device drivers as their shared substrate.
  - Compile-time stubs let a common platform driver call host/device hooks without scattered `#ifdef`s.
- Risks:
  - The stubbed probe/remove helpers return success, so higher-level integration must not assume the feature actually exists merely because the call succeeded.
  - This file is intentionally thin; most behavioral contracts are implicit between the common wrapper and the host/device implementations.
- Study notes:
  - Use this as the “ownership boundary” header: it explains which resources are shared across the HCD and UDC halves.

## `sources/bpf-next/drivers/usb/gadget/Kconfig`

- Purpose: top-level USB gadget framework configuration menu. It enables the gadget subsystem itself, debug knobs, shared helper libraries, composite/configfs functions, and then sources the UDC-specific Kconfig subtree.
- Important symbols/configuration:
  - `USB_GADGET` is the main tristate gate.
  - Debug/build knobs: `USB_GADGET_DEBUG`, `USB_GADGET_VERBOSE`, `USB_GADGET_DEBUG_FILES`, `USB_GADGET_DEBUG_FS`.
  - Shared gadget-function symbols such as `USB_LIBCOMPOSITE`, `USB_CONFIGFS`, and many `USB_F_*` helpers.
  - `source "drivers/usb/gadget/udc/Kconfig"` is where controller-specific UDC options, including any FOTG210 symbol, would be defined, but that file is not shown here.
- Dependencies/integration:
  - The visible FOTG210 UDC driver sits underneath this subsystem; this file provides the framework-level config surface it depends on.
  - Many function drivers select common helpers from this menu rather than depending directly on individual UDCs.
- Risks:
  - None in algorithmic code here, but symbol dependency chains are long; enabling gadget features can pull in substantial composite/function infrastructure.
- Study notes:
  - For this subset, the key point is that gadget enablement is framework-first; controller-specific options are delegated to the sourced UDC Kconfig.

## `sources/bpf-next/drivers/usb/gadget/Makefile`

- Purpose: gadget-framework build glue. It sets debug compile flags for the subtree, builds `libcomposite`, and recurses into UDC/function/legacy gadget subdirectories.
- Important symbols/configuration:
  - `subdir-ccflags-$(CONFIG_USB_GADGET_DEBUG) := -DDEBUG`
  - `subdir-ccflags-$(CONFIG_USB_GADGET_VERBOSE) += -DVERBOSE_DEBUG`
  - `obj-$(CONFIG_USB_LIBCOMPOSITE) += libcomposite.o`
  - `obj-$(CONFIG_USB_GADGET) += udc/ function/ legacy/`
- Dependencies/integration:
  - This is the build-time entry point for gadget-side sources; FOTG210 UDC is not wired directly here, implying it is selected from the `udc/` subdirectory makefiles.
- Risks:
  - Debug flags apply subtree-wide, so turning them on changes logging and potentially timing across all gadget drivers under this directory.
- Study notes:
  - Useful mainly for understanding compile-time visibility: this file confirms that the visible UDC driver belongs to the generic gadget controller subtree rather than a standalone build path.
