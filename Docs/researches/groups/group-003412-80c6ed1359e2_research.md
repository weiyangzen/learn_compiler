## `sources/bpf-next/drivers/usb/dwc3/gadget.c`
- Purpose: main DWC3 peripheral-mode implementation. It owns endpoint enable/disable, request queueing, TRB ring setup/reclaim, EP0/control-flow coordination, gadget start/stop, soft connect/disconnect, link-state handling, remote wakeup, and IRQ/event processing.
- Important symbols/configuration: `dwc3_send_gadget_ep_cmd()`, `__dwc3_gadget_ep_enable()`, `dwc3_prepare_*trb*()`, `__dwc3_gadget_kick_transfer()`, `dwc3_stop_active_transfer()`, `dwc3_gadget_run_stop()`, `dwc3_gadget_init()/exit()`. Many behaviors are revision-gated with `DWC3_VER_IS_*`, speed-gated, or conditioned on FIFO resize / stream / MST / LPM quirks.
- Dependencies: Linux USB gadget core, DMA mapping/coherent allocators, runtime PM, threaded IRQs, `core.h` register/structure definitions, `io.h` MMIO helpers, `gadget.h` inline helpers, and tracepoints from `trace.h`.
- Integration role: this is the DWC3 gadget backend registered through `usb_gadget_ops` and `usb_ep_ops`; glue/core code enters here via `dwc3_gadget_init()`, runtime suspend/resume helpers, and IRQ delivery.
- Risks: high race surface around `ENDTRANSFER`, EP0 state transitions, delayed stop/start flags, request giveback while dropping the controller spinlock, and TRB enqueue/dequeue accounting. The file also embeds many silicon-version workarounds; changing one path can regress only specific IP revisions or speeds.
- Study notes: follow the lifecycle in this order: gadget init -> endpoint init -> queue path -> TRB prep -> event reclaim -> disconnect/reset. The most nontrivial subsystems are isochronous scheduling, stream handling, FIFO resizing, and event-buffer masking/unmasking.

## `sources/bpf-next/drivers/usb/dwc3/gadget.h`
- Purpose: gadget-mode local header for DWC3 endpoint/request helpers and DEPCFG/DEPXFERCFG bitfield macros.
- Important symbols/configuration: `to_dwc3_ep()`, `gadget_to_dwc()`, `to_dwc3_request()`, `next_request()`, `dwc3_gadget_move_started_request()`, `dwc3_gadget_move_cancelled_request()`, `dwc3_gadget_ep_get_transfer_index()`, `dwc3_gadget_dctl_write_safe()`.
- Dependencies: `linux/usb/gadget.h`, list helpers, and `io.h` for safe DCTL writes / register reads.
- Integration role: small but central glue used throughout `gadget.c` and EP0 code; it codifies request-list state transitions and exposes gadget-side entry points.
- Risks: the inline list movers assume caller-held locking and correct request ownership; misuse would corrupt queue state. The “safe” DCTL writer intentionally strips link-state request bits, so callers must not expect it to preserve pending ULSTCHNGREQ.
- Study notes: the macros here explain a large part of `gadget.c` register programming; keep them nearby when reading DEPCFG/DEPCMD call sites.

## `sources/bpf-next/drivers/usb/dwc3/glue.h`
- Purpose: public interface between platform glue drivers and the common DWC3 core/role-specific code.
- Important symbols/configuration: `struct dwc3_properties`, `DWC3_DEFAULT_PROPERTIES`, `struct dwc3_probe_data`, and exported entry points such as `dwc3_core_probe()`, `dwc3_host_init()`, `dwc3_gadget_init()`, PM helpers, `dwc3_enable_susphy()`, and `dwc3_set_prtcap()`.
- Dependencies: `core.h` for controller types and register constants.
- Integration role: defines the supported contract for glue drivers that want standard probe/remove/PM handling or manual `skip_core_init_mode` sequencing.
- Risks: comments explicitly restrict several APIs to `skip_core_init_mode`; calling them outside that model would likely double-initialize or desynchronize core state. `dwc3_properties` is intentionally narrow, so platform quirks not represented here must live elsewhere.
- Study notes: read this as the control-plane map for DWC3: core init/exit, host init/exit, gadget init/exit, power management, and mode switching responsibilities.

## `sources/bpf-next/drivers/usb/dwc3/host.c`
- Purpose: host-side DWC3 glue that instantiates an `xhci-hcd` platform device over the DWC3 xHCI resources.
- Important symbols/configuration: `dwc3_power_off_all_roothub_ports()`, `dwc3_host_get_irq()`, `dwc3_host_init()`, `dwc3_host_exit()`, and `dwc3_xhci_plat_quirk`. It adds software-node properties like `usb3-lpm-capable`, `usb2-lpm-disable`, `quirk-broken-port-ped`, and `num-hc-interrupters`.
- Dependencies: xHCI core/platform headers, OF/IRQ/platform-device APIs, DWC3 core state in `struct dwc3`.
- Integration role: selected by DWC3 core/glue when controller enters host mode; it translates DWC3 resources and quirks into a child xHCI device instance.
- Risks: temporary ioremap of xHCI regs for early port power-off is low-level and assumes correct resource windows. IRQ selection has fallback paths that depend on platform naming conventions. Software-node quirks materially affect child-host behavior.
- Study notes: this file is thin by design; most real host logic lives in xHCI. The interesting part is how DWC3 platform quirks are forwarded into xHCI properties.

## `sources/bpf-next/drivers/usb/dwc3/io.h`
- Purpose: MMIO read/write wrappers for DWC3 with trace instrumentation and offset translation from documented xHCI-relative addresses into the mapped globals window.
- Important symbols/configuration: `dwc3_readl()` and `dwc3_writel()`.
- Dependencies: `linux/io.h`, `trace.h`, `debug.h`, `core.h`.
- Integration role: all DWC3 register access should route through here so tracing sees consistent addresses and the globals-offset adjustment stays centralized.
- Risks: correctness depends on `dwc->regs` being mapped from `DWC3_GLOBALS_REGS_START`; any alternate mapping scheme would break the offset subtraction.
- Study notes: this is the reason many callers use raw documented offsets without manual base adjustment.

## `sources/bpf-next/drivers/usb/dwc3/trace.c`
- Purpose: tracepoint instantiation unit.
- Important symbols/configuration: `#define CREATE_TRACE_POINTS` before including `trace.h`.
- Dependencies: `trace.h`.
- Integration role: causes the event classes declared in `trace.h` to emit actual tracepoint definitions exactly once.
- Risks: none beyond the usual “must be single translation unit with `CREATE_TRACE_POINTS`”.
- Study notes: all interesting trace semantics are in `trace.h`, not here.

## `sources/bpf-next/drivers/usb/dwc3/trace.h`
- Purpose: defines ftrace tracepoints for DWC3 mode changes, MMIO, events, control requests, USB requests, gadget commands, TRBs, and endpoint state.
- Important symbols/configuration: event classes `dwc3_log_set_prtcap`, `dwc3_log_io`, `dwc3_log_event`, `dwc3_log_ctrl`, `dwc3_log_request`, `dwc3_log_generic_cmd`, `dwc3_log_gadget_ep_cmd`, `dwc3_log_trb`, `dwc3_log_ep`; concrete events like `dwc3_readl`, `dwc3_prepare_trb`, `dwc3_gadget_ep_enable`, etc.
- Dependencies: tracepoint infrastructure, `core.h`, `debug.h`, stringifier helpers such as `dwc3_decode_event()` and `dwc3_trb_type_string()`.
- Integration role: gives high-value observability for the paths in `gadget.c` and core mode switches, especially for timing/race debugging.
- Risks: trace formatting dereferences dynamic state such as endpoint descriptors and request pointers; it assumes the traced objects remain valid at trace call time.
- Study notes: the trace fields mirror the driver’s mental model. Reading the trace classes is a good shortcut to understanding which state transitions the author considered operationally important.

## `sources/bpf-next/drivers/usb/dwc3/ulpi.c`
- Purpose: DWC3 ULPI PHY access layer using the controller’s `GUSB2PHYACC` register interface.
- Important symbols/configuration: `dwc3_ulpi_busyloop()`, `dwc3_ulpi_read()`, `dwc3_ulpi_write()`, `dwc3_ulpi_init()/exit()`, `DWC3_ULPI_ADDR()`, and vendor detection for Microchip USB3340 enabling `dwc->enable_usb2_transceiver_delay`.
- Dependencies: ULPI core APIs, delay helpers, `core.h` and `io.h`.
- Integration role: registers `struct ulpi_ops` so higher layers can access an attached ULPI PHY through DWC3 hardware.
- Risks: polling-based completion with suspend-state handling is timing-sensitive; bad PHY/register responses return `-ETIMEDOUT`. Only a very small set of vendor-specific behavior is recognized.
- Study notes: the extended-address encoding macro and the `SUSPHY` sleep-before-access behavior are the key hardware details here.

## `sources/bpf-next/drivers/usb/early/Makefile`
- Purpose: build selection for early USB debug/console support.
- Important symbols/configuration: `CONFIG_EARLY_PRINTK_DBGP` builds `ehci-dbgp.o`; `CONFIG_EARLY_PRINTK_USB_XDBC` builds `xhci-dbc.o`.
- Dependencies: Kconfig selects the objects; nothing runtime-specific here.
- Integration role: separates legacy EHCI debug-port early console from xHCI debug capability early console.
- Risks: none in logic; configuration decides which early debug path exists in the image.
- Study notes: useful as the entry point when tracing how early USB console code becomes part of the kernel.

## `sources/bpf-next/drivers/usb/early/ehci-dbgp.c`
- Purpose: standalone early-boot/early-printk EHCI debug-port driver, with optional KGDB transport support.
- Important symbols/configuration: early PCI probing (`find_dbgp()`), BIOS handoff, EHCI startup/reset, debug-port claim/setup (`_dbgp_external_startup()`), packet-level helpers (`dbgp_bulk_write/read()`, `dbgp_control_msg()`), early console `early_dbgp_console`, exported reset/startup helpers, and KGDB hooks guarded by `CONFIG_KGDB`.
- Dependencies: raw PCI config access, fixmap mapping, EHCI register layouts, USB request descriptors/PIDs, optional USB/KGDB/Xen hooks.
- Integration role: provides a pre-host-stack path to print kernel logs or speak GDB remote protocol over an EHCI debug device, even if normal USB drivers are absent.
- Risks: extremely hardware-specific and timing-sensitive; it manipulates controller ownership, resets ports, and can mark the debug channel unsafe after timeout/unplug. Many paths assume direct control over EHCI state before the normal host stack takes over.
- Study notes: this is not a generic EHCI driver; it is a tiny transport stack built around the debug port. The console path chunks output into 8-byte packets and rewrites `\n` to CRLF.

## `sources/bpf-next/drivers/usb/early/xhci-dbc.c`
- Purpose: early xHCI Debug Capability driver for boot-time console/debug I/O.
- Important symbols/configuration: PCI/MMIO discovery (`early_xdbc_parse_parameter()`), BIOS handoff, ring/context/string memory setup (`xdbc_mem_init()`), DbC startup (`xdbc_start()`), bulk transfer path (`xdbc_bulk_transfer()`/`xdbc_bulk_write()`), event handling/recovery (`xdbc_handle_events()`, `xdbc_handle_external_reset()`), early console registration, and late scrub/shutdown via `subsys_initcall(xdbc_init)`.
- Dependencies: xHCI extended capability scanning, memblock allocator, early ioremap/fixmap, TRB/ring semantics from xHCI, console and kthread infrastructure.
- Integration role: xHCI-era replacement for EHCI DBGP early console; it owns its own rings, endpoint contexts, descriptors, and simple event loop until normal host ownership is restored.
- Risks: hand-built TRB/ring logic, controller reset recovery, and reentrancy around early console writes are all fragile. The code assumes single-page allocations for several hardware tables and uses polling/doorbells without the full xHCI stack.
- Study notes: the implementation mirrors a miniature xHCI device-side protocol endpoint hosted inside the controller’s debug capability. The ring/event flow is the core concept to understand first.

## `sources/bpf-next/drivers/usb/early/xhci-dbc.h`
- Purpose: register, TRB, ring, context, descriptor-string, and state definitions for the early xHCI DbC implementation.
- Important symbols/configuration: `struct xdbc_regs`, `struct xdbc_trb`, `struct xdbc_context`, `struct xdbc_state`, `XDBC_FLAGS_*`, endpoint-ID compatibility defines for AMD vs Intel (`XDBC_EPID_*`), packet/ring sizing, and doorbell helpers.
- Dependencies: xHCI 64-bit register helpers and USB descriptor types.
- Integration role: shared ABI/structure contract for `xhci-dbc.c`; it encodes both hardware layout and the driver’s in-memory model.
- Risks: endpoint-ID dual definitions document a hardware interpretation mismatch; code must accept both. Fixed sizes like `XDBC_MAX_PACKET`, `XDBC_TRBS_PER_SEGMENT`, and single-page allocations are part of the design contract.
- Study notes: this header is the fastest way to map the `xhci-dbc.c` control/data structures onto the underlying xHCI debug capability specification.

## `sources/bpf-next/drivers/usb/fotg210/Kconfig`
- Purpose: configuration surface for the Faraday FOTG210 dual-role driver and its host/peripheral subdrivers.
- Important symbols/configuration: `CONFIG_USB_FOTG210`, `CONFIG_USB_FOTG210_HCD`, `CONFIG_USB_FOTG210_UDC`; depends on USB or gadget presence, DMA/IOMEM, and Gemini or `COMPILE_TEST`; selects `MFD_SYSCON`.
- Dependencies: Kconfig symbols for USB core, gadget core, architecture, DMA, and syscon.
- Integration role: lets builds include only the dual-role wrapper, or wrapper plus host and/or gadget implementations.
- Risks: host and gadget options have different dependency formulas (`USB=y || USB=USB_FOTG210`, similar for gadget), so unusual tristate combinations matter.
- Study notes: the help text makes clear the UDC side is limited, at least in this visible text, to bulk transfer support.

## `sources/bpf-next/drivers/usb/fotg210/Makefile`
- Purpose: object composition for the FOTG210 driver family.
- Important symbols/configuration: base `fotg210.o` always includes `fotg210-core.o`; host and UDC pieces are conditionally appended via `CONFIG_USB_FOTG210_HCD` and `CONFIG_USB_FOTG210_UDC`.
- Dependencies: the Kconfig symbols above.
- Integration role: shows the dual-role wrapper is always present, with role-specific logic linked in as configured.
- Risks: none in logic; useful mainly to identify file ownership boundaries.
- Study notes: this layout implies probe-time dispatch in `fotg210-core.c`, not separate platform drivers for host vs gadget.

## `sources/bpf-next/drivers/usb/fotg210/fotg210-core.c`
- Purpose: central probe/remove dispatcher for the Faraday FOTG210 dual-role controller, plus Gemini-specific PHY/VBUS setup.
- Important symbols/configuration: role register bits `FOTG210_RR_ID`/`FOTG210_RR_CROLE`, Gemini global-misc register bits, `fotg210_gemini_init()`, exported `fotg210_vbus()`, `fotg210_probe()`, and platform driver/module init/exit.
- Dependencies: platform resource mapping, optional clock enable, syscon/regmap for Gemini, `usb_get_dr_mode()`, and external role implementations `fotg210_hcd_probe/remove/init/cleanup` and `fotg210_udc_probe/remove`.
- Integration role: owns hardware discovery/common setup, chooses host vs peripheral path from DT `dr_mode`, and applies board/SoC policy for Gemini VBUS/mini-A/B wiring.
- Risks: Gemini port detection is hardcoded from MMIO base addresses, so it is platform-specific rather than abstract. Probe only logs when hardware role register disagrees with configured mode; it still proceeds, so mismatched firmware/hardware policy may fail later.
- Study notes: this file is orchestration, not transfer logic. The key thing to track is the separation between generic dual-role probe policy and Gemini-specific sideband control via syscon.
