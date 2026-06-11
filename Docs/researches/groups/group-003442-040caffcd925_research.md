## `sources/bpf-next/drivers/usb/image/mdc800.c`
Purpose: legacy USB misc-character driver for the Mustek MDC800 camera, exposing a single `/dev` node and translating fixed 8-byte camera commands into interrupt/bulk USB transfers.

Important symbols/configuration:
- `struct mdc800_data` is the whole driver state, held in one global `static struct mdc800_data *mdc800`; only one camera is supported.
- State machine: `NOT_CONNECTED`, `READY`, `WORKING`, `DOWNLOAD`.
- Hard-coded endpoint signature in `mdc800_ed[]`; probe succeeds only if interface/class/endpoint layout matches exactly.
- Timeouts (`TO_*`) drive all command, IRQ, and download waits.
- `mdc800_getAnswerSize()` encodes protocol expectations per command byte.
- File ops are `open/read/write/release`; `write()` accumulates 8-byte commands and can transition to `DOWNLOAD`, while `read()` drains buffered responses or bulk image data.

Dependencies/integration:
- Uses USB core (`usb_driver`, `usb_class_driver`, URBs, waitqueues) and misc-style userspace access via `file_operations`.
- `usb_mdc800_init()` allocates URBs/buffers and registers the USB driver; `probe()` binds USB interface to the global state and registers the userspace minor.

Risks:
- Global singleton means no multi-device support and awkward lifetime handling.
- Many operations hold `io_lock` across waits/submissions, serializing everything and making latency/error paths subtle.
- Protocol behavior is heavily hard-coded, including dummy response duplication and cached image size from command `0x07`.
- Exact endpoint descriptor matching is brittle against device variants.

Study notes:
- Trace the command path: `mdc800_device_write()` -> `mdc800_usb_waitForIRQ()` -> submit `write_urb` -> IRQ/download completion fills `out[]`.
- Read/download behavior is split: normal replies come from IRQ response bytes; image/thumbnail data comes from repeated bulk reads through `download_urb`.
- Disconnect safety depends on setting `state=NOT_CONNECTED` under `io_lock` before `usb_kill_urb()`.

## `sources/bpf-next/drivers/usb/image/microtek.c`
Purpose: USB scanner driver that also registers as a SCSI host, translating SCSI commands into Microtek-specific bulk USB transactions.

Important symbols/configuration:
- `mts_usb_driver` is the USB-facing driver; `mts_scsi_host_template` is the SCSI-facing host adapter.
- Transfer pipeline uses one reusable URB plus `struct mts_transfer_context` callbacks:
  `mts_scsi_queuecommand()` -> `mts_command_done()` -> optional data stage (`mts_data_done()` / `mts_do_sg()`) -> `mts_get_status()` -> `mts_transfer_done()`.
- `mts_build_transfer_context()` chooses USB pipe based on a READ IMAGE signature (`mts_read_image_sig`) or the static opcode direction bitmap `mts_direction[]`.
- Abort/reset hooks: `mts_scsi_abort()` kills the URB, `mts_scsi_host_reset()` issues a USB device reset.
- Probe logic assumes exactly one bulk-out and two bulk-in endpoints.

Dependencies/integration:
- Depends on `microtek.h` for `mts_desc` and transfer-context layout.
- Integrates with USB core, SCSI midlayer (`scsi_host_alloc`, `scsi_add_host`, `scsi_scan_host`), scatter/gather helpers, and USB bulk URBs.

Risks:
- Endpoint discovery is tolerant about endpoint numbers but still assumes a 3-endpoint bulk-only design.
- Single `urb` and `can_queue = 1` keep concurrency minimal.
- Comments explicitly note untested multiple scanners and big-endian systems.
- Status handling is very compact: one-byte `scsi_status`, residuals inferred from `actual_length`.

Study notes:
- The key architectural boundary is “USB transport, SCSI semantics”: this file is mostly a finite-state URB chain around a SCSI request.
- `REQUEST_SENSE` is special-cased to receive directly into `sense_buffer`.
- Error mapping is mostly `DID_ABORT` / `DID_ERROR`; SCSI result low bits come from the returned device status byte.

## `sources/bpf-next/drivers/usb/image/microtek.h`
Purpose: shared private definitions for the Microtek USB/SCSI driver.

Important symbols/configuration:
- `mts_scsi_cmnd_callback` abstracts the SCSI completion callback.
- `struct mts_transfer_context` carries per-command state across URB callbacks: SCSI command pointer, data pointer/length, pipe, current SG entry, and returned status byte storage.
- `struct mts_desc` is the per-device object: USB device/interface, endpoint numbers, `Scsi_Host`, one URB, and embedded transfer context.
- Endpoint constants: `MTS_EP_OUT`, `MTS_EP_RESPONSE`, `MTS_EP_IMAGE`, `MTS_EP_TOTAL`.
- `MTS_SCSI_ERR_MASK` preserves host/status bit layout when finalizing `srb->result`.

Dependencies/integration:
- Consumed by `microtek.c`; relies on SCSI and USB kernel types being available before inclusion.

Risks:
- `scsi_status` is just a `u8 *`; allocation/lifetime must stay aligned with `mts_desc`.
- Doubly-linked `next/prev` fields exist in `mts_desc` but are unused in the visible implementation.

Study notes:
- This header is thin but important: it defines the callback/state model that makes the URB chain work.

## `sources/bpf-next/drivers/usb/isp1760/Kconfig`
Purpose: Kconfig entry for the NXP ISP1760/1761/1763 USB controller family, including host-only, gadget-only, and dual-role build modes.

Important symbols/configuration:
- Top-level `CONFIG_USB_ISP1760` is a tristate and selects `REGMAP_MMIO`.
- Internal booleans `USB_ISP1760_HCD` and `USB_ISP1761_UDC` are selected by the role choice.
- Choice entries:
  - `USB_ISP1760_HOST_ROLE`
  - `USB_ISP1760_GADGET_ROLE`
  - `USB_ISP1760_DUAL_ROLE`
- Dependency expressions ensure host mode tracks `USB` and gadget mode tracks `USB_GADGET`.

Dependencies/integration:
- Controls whether `isp1760-hcd.o` and/or `isp1760-udc.o` are linked from the local `Makefile`.
- Dual-role support is build-time composition, not OTG runtime support.

Risks:
- Help text explicitly says no isochronous or OTG support.
- The dependency expressions tie module/built-in combinations tightly; mismatched subsystem states will disable options.

Study notes:
- Read this with the `Makefile`: Kconfig decides which subdrivers become part of `isp1760.o`.

## `sources/bpf-next/drivers/usb/isp1760/Makefile`
Purpose: build composition for the ISP1760 driver family.

Important symbols/configuration:
- Base object set: `isp1760-core.o isp1760-if.o`.
- Optional objects:
  - `isp1760-hcd.o` when `CONFIG_USB_ISP1760_HCD`
  - `isp1760-udc.o` when `CONFIG_USB_ISP1761_UDC`
- Final module/object: `obj-$(CONFIG_USB_ISP1760) += isp1760.o`.

Dependencies/integration:
- Mirrors the Kconfig role-selection booleans.

Risks:
- None in logic; the key point is that host/device support is link-time selectable under one top-level driver.

Study notes:
- `isp1760-if.o` is always present; it is the bus glue that calls into core registration.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-core.c`
Purpose: chip-family core for ISP1760/1761/1763, providing hardware initialization, regmap/regfield definitions, memory-layout metadata, and top-level register/unregister orchestration for HCD and UDC.

Important symbols/configuration:
- `isp1760_init_core()` performs reset, bus-width/polarity setup, ISP1761 IRQ sharing setup, and OTG-control programming.
- Two payload memory layouts:
  - `isp176x_memory_conf` for ISP1760/1761
  - `isp1763_memory_conf` for ISP1763
- Large `reg_field` tables map symbolic field enums from `isp1760-regs.h` to chip-specific register bit ranges for HCD and UDC.
- `isp1760_register()`:
  1. checks whether HCD/UDC are actually enabled in the build/runtime
  2. allocates `struct isp1760_device`
  3. maps MMIO
  4. creates host/device regmaps and regmap fields
  5. selects memory layout
  6. initializes core hardware
  7. registers HCD and optionally UDC
- `isp1760_set_pullup()` toggles the device-controller DP pull-up through regfields.

Dependencies/integration:
- Depends on `isp1760-core.h`, `isp1760-hcd.h`, `isp1760-udc.h`, `isp1760-regs.h`, GPIO, regmap, and USB core.
- It is called from bus glue in `isp1760-if.c`.

Risks:
- Chip behavior differences are encoded in large tables; field/register mismatches would be catastrophic and hard to debug.
- UDC is considered enabled for ISP1761/1763 based on flags; actual build-time support is checked separately.
- Core init hardcodes some ISP1761 interrupt/OTG behavior rather than negotiating runtime role.

Study notes:
- This file is the central “silicon description”.
- To understand later HCD/UDC code, first map the field enums here to the register constants in `isp1760-regs.h`.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-core.h`
Purpose: shared core declarations and small helpers for the ISP1760 family.

Important symbols/configuration:
- `ISP1760_FLAG_*` defines board/chip quirks and capabilities: bus width, peripheral enable, analog overcurrent, polarity bits, ISP1761/1763 identification, edge-triggered IRQ, 8-bit bus.
- `struct isp1760_device` contains the parent `device`, device flags, optional reset GPIO, and embedded host/device controller state (`isp1760_hcd`, `isp1760_udc`).
- Inline helpers wrap `regmap_field_read/write` and `regmap_read/write`.

Dependencies/integration:
- Included by host/device/glue code.
- Pulls in both `isp1760-hcd.h` and `isp1760-udc.h`, making it the common umbrella header.

Risks:
- `isp1760_field_set()` writes `0xFFFFFFFF` to a regmap field; this relies on regmap-field masking semantics.
- The flag scheme uses “atypical case” bits, so zero means default hardware wiring.

Study notes:
- This header defines the board-configuration contract between platform/PCI glue and core init.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-hcd.c`
Purpose: host-controller driver for ISP1760/1763, implementing USB HCD operations, PTD scheduling, on-chip payload-memory management, root-hub handling, and interrupt completion.

Important symbols/configuration:
- Core private objects:
  - `struct isp1760_qtd` for packetized transfer fragments
  - `struct isp1760_qh` for per-endpoint queues
  - `struct isp1760_slotinfo` arrays for active ATL/INT PTD slots
- PTD encoding helpers (`TO_DW*`, `FROM_DW*`) model the controller’s proprietary transfer descriptor format.
- Memory access split:
  - ISP1760 uses banked MMIO memory reads/writes
  - ISP1763 uses `HC_DATA` register-based 16-bit accesses
- Scheduling pipeline:
  - `packetize_urb()` splits URBs into QTDs
  - `enqueue_qtds()` allocates chip payload memory and starts PTDs
  - IRQ path `isp1760_irq()` -> `handle_done_ptds()` -> `collect_qtds()` -> `isp1760_urb_done()`
- Root-hub support is implemented in `isp1760_hub_status_data()` / `isp1760_hub_control()`.
- Errata workaround: `errata2_timer` polls stale ATL PTDs if interrupts are missed.

Dependencies/integration:
- Uses `isp1760-core` helpers, register enums from `isp1760-regs.h`, and Linux USB HCD framework via `hc_driver`.
- Registered by `isp1760_hcd_register()` and exposed as `isp1760-hcd`.

Risks:
- Very stateful scheduler: PTD slots, chip memory blocks, QTD status transitions, and TT-buffer cleanup must stay consistent.
- Isochronous transfers are explicitly unsupported.
- There is substantial chip-specific behavior divergence for ISP1763 versus ISP1760.
- Global `errata2_timer_hcd` / timer storage implies one active timer context, which is worth checking if multiple controllers are ever expected.

Study notes:
- Start with the lifecycle `isp1760_hc_setup()` -> `isp1760_run()` -> `urb_enqueue/dequeue` -> IRQ completion.
- The most important internal invariants are QTD state transitions and `qh->slot` ownership.
- `PTD_STATE_QTD_RELOAD` is the special retry path for ATL transfers.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-hcd.h`
Purpose: host-controller private declarations for the ISP1760 HCD.

Important symbols/configuration:
- `struct isp1760_slotinfo` links hardware PTD slots back to software `qh/qtd`.
- `struct isp1760_memory_layout` and `struct isp1760_memory_chunk` describe the on-chip payload RAM allocator.
- `enum isp1760_queue_head_types` separates control, bulk, and interrupt endpoint queues.
- `struct isp1760_hcd` holds MMIO base, regmap fields, slot arrays, done maps, payload pool, queue lists, and root-hub/schedule metadata.
- `DEFAULT_I_TDPS` sets periodic schedule size to 1024.

Dependencies/integration:
- Shared by `isp1760-core.c` and `isp1760-hcd.c`.
- Stubbed inline register/unregister helpers compile out host support when `CONFIG_USB_ISP1760_HCD` is disabled.

Risks:
- `memory_pool` sizing depends on `ISP176x_BLOCK_MAX`; mismatch with layouts would break payload allocation.
- `int_done_map` / `atl_done_map` are `int`, but bitmaps depend on `slot_num` and chip variant.

Study notes:
- This header is the map of all HCD state; cross-reference it while reading the scheduler in `isp1760-hcd.c`.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-if.c`
Purpose: bus glue for ISP1760, supporting platform/OF probing and optional PCI probing for ISP1761-on-PLX designs.

Important symbols/configuration:
- PCI path:
  - `isp1761_pci_init()` validates scratch access via PLX windows and enables PLX interrupt forwarding.
  - `isp1761_pci_probe()` enables the PCI device and calls `isp1760_register()` on BAR/resource 3.
- Platform path:
  - `isp1760_plat_probe()` reads memory/IRQ resources and derives `devflags` from device tree properties.
  - DT properties interpreted here: compatible strings (`isp1760/1761/1763`), `bus-width`, `dr_mode`, `analog-oc`, `dack-polarity`, `dreq-polarity`.
- Module init registers platform driver and, when enabled, PCI driver; it also initializes shared HCD slab caches.

Dependencies/integration:
- Bridges bus resources to `isp1760_register()` / `isp1760_unregister()`.
- Tied to OF, platform, PCI, IRQ, and USB role helpers.

Risks:
- Platform probing hard-fails if there is no OF node; no non-DT platform-data path is kept.
- PCI support uses older direct `request_mem_region()` / `ioremap()` scratch testing flow and hard-coded BAR indices.

Study notes:
- This file defines how board wiring becomes `devflags`; that is the input contract for `isp1760-core.c`.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-regs.h`
Purpose: register map and symbolic field enumeration for ISP1760/1761/1763 host and device controllers.

Important symbols/configuration:
- Register offsets for:
  - ISP176x host controller (`ISP176x_HC_*`)
  - ISP1763 host controller (`ISP1763_HC_*`)
  - ISP176x device controller (`ISP176x_DC_*`)
  - ISP1763 device controller (`ISP1763_DC_*`)
- Field enums:
  - `enum isp176x_host_controller_fields`
  - `enum isp176x_device_controller_fields`
- Bit helpers/macros for interrupt enables and OTG/device-controller control values.

Dependencies/integration:
- Consumed by regfield tables in `isp1760-core.c` and direct register accesses in HCD/UDC code.

Risks:
- This is ABI-level hardware description; any incorrect offset/bit assignment breaks controller operation.
- Host-field enums intentionally cover both ISP1760 and ISP1763 even when register layouts differ.

Study notes:
- Treat this as the authoritative hardware vocabulary used by the rest of the driver family.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-udc.c`
Purpose: USB gadget/device-controller driver for ISP1761/1763, implementing endpoint management, control-transfer state machine, request queuing, and interrupt handling.

Important symbols/configuration:
- `struct isp1760_request` wraps `usb_request` with queue linkage and last packet size.
- Endpoint bank selection is central: `isp1760_udc_select_ep()` programs the banked EPINDEX/EPDIR view.
- Control-transfer state machine:
  - `ISP1760_CTRL_SETUP`
  - `ISP1760_CTRL_DATA_IN`
  - `ISP1760_CTRL_DATA_OUT`
  - `ISP1760_CTRL_STATUS`
- Core data paths:
  - OUT receive: `isp1760_udc_receive()`
  - IN transmit: `isp1760_udc_transmit()`
  - completion via `isp1760_ep_rx_ready()` / `isp1760_ep_tx_complete()`
- Standard request handling is partially local in `isp1760_ep0_setup_standard()` (`GET_STATUS`, endpoint halt, `SET_ADDRESS`, `SET_CONFIGURATION`), with the rest delegated to the gadget driver.
- `isp1760_udc_irq()` handles VBUS, bus reset, endpoint RX/TX, setup, resume, suspend, and HS detect.

Dependencies/integration:
- Uses core reg helpers, gadget framework (`usb_add_gadget_udc`, `usb_gadget_ops`, `usb_ep_ops`), timers, and shared IRQ registration.
- Registered from `isp1760_register()` through `isp1760_udc_register()`.

Risks:
- FIFO access is sensitive: code is careful to avoid reading/writing too many trailing bytes.
- Several TODOs remain around DMA, synchronization with IRQ handlers, remote wakeup/test mode, and endpoint reset details.
- Control endpoint behavior depends on correct `ep0_state` transitions; errors here will break enumeration.

Study notes:
- Follow the lifecycle: `isp1760_udc_register()` -> gadget driver `udc_start()` -> `isp1760_udc_init_hw()` -> IRQ-driven endpoint engine.
- The local control-request handling is intentionally minimal; gadget drivers still own most setup requests.

## `sources/bpf-next/drivers/usb/isp1760/isp1760-udc.h`
Purpose: private declarations for the ISP1761/1763 gadget controller.

Important symbols/configuration:
- `enum isp1760_ctrl_state` models EP0 setup/data/status phases.
- `struct isp1760_ep` tracks one logical endpoint: gadget `usb_ep`, queue, USB address, maxpacket, descriptor, and halt/wedge/rx state.
- `struct isp1760_udc` holds regmaps, gadget driver/device objects, spinlock, VBUS timer, 15 endpoint objects, EP0 state, connection flag, chip variant flag, and device status bits.

Dependencies/integration:
- Shared between `isp1760-core.c` and `isp1760-udc.c`.
- Provides no-op registration stubs when gadget support is disabled.

Risks:
- `ep[15]` and the endpoint-address encoding are tightly coupled to the hardware model used in `isp1760_udc_init_eps()`.
- Lock comment is important: the spinlock protects endpoint state and the banked EPINDEX register selection.

Study notes:
- This header is the minimal state model needed to read the UDC implementation coherently.

## `sources/bpf-next/drivers/usb/misc/Kconfig`
Purpose: menu of miscellaneous USB drivers, including the `ADUTUX` and `APPLE_MFI_FASTCHARGE` / `APPLEDISPLAY` entries present in this subset.

Important symbols/configuration:
- `CONFIG_USB_ADUTUX`: Ontrak ADU USB control devices.
- `CONFIG_USB_APPLEDISPLAY`: Apple Cinema Display support; selects `BACKLIGHT_CLASS_DEVICE`.
- `CONFIG_APPLE_MFI_FASTCHARGE`: Apple MFi fast-charge control; selects `POWER_SUPPLY`.
- Many other misc drivers are listed, plus a nested `source` for `sisusbvga/Kconfig`.

Dependencies/integration:
- Maps user-visible config options to object inclusion in `drivers/usb/misc/Makefile`.

Risks:
- Mostly declarative; the important integration detail is subsystem selects (`BACKLIGHT_CLASS_DEVICE`, `POWER_SUPPLY`).

Study notes:
- Use this file together with the local `Makefile` to determine which misc USB drivers are buildable.

## `sources/bpf-next/drivers/usb/misc/Makefile`
Purpose: build list for USB miscellaneous drivers.

Important symbols/configuration:
- Relevant entries in this subset:
  - `obj-$(CONFIG_USB_ADUTUX) += adutux.o`
  - `obj-$(CONFIG_APPLE_MFI_FASTCHARGE) += apple-mfi-fastcharge.o`
  - `obj-$(CONFIG_USB_APPLEDISPLAY) += appledisplay.o`
- Many other misc USB drivers are also wired here.

Dependencies/integration:
- Consumes Kconfig symbols from `drivers/usb/misc/Kconfig`.

Risks:
- None beyond normal Kbuild wiring.

Study notes:
- This file is the build manifest for the misc driver directory.

## `sources/bpf-next/drivers/usb/misc/adutux.c`
Purpose: character-device USB driver for Ontrak ADU devices, using interrupt endpoints for bidirectional command/data exchange.

Important symbols/configuration:
- `struct adu_device` holds USB interface/device pointers, open/disconnect state, dual read buffers, interrupt URBs, endpoint descriptors, waitqueues, and locks.
- Device matching is fixed to several ADU product IDs under vendor `0x0a07`.
- Character interface is exported through `usb_class_driver adu_class` and `file_operations` (`open/read/write/release`).
- Locking model is explicitly documented:
  - `buflock` spinlock for IRQ/shared-buffer state
  - global `adutux_mutex` for `open_count`
  - per-device `mtx` for sleeping operations

Dependencies/integration:
- Uses USB interface drivers plus class minors from USB core.
- Read/write are interrupt-URB driven rather than bulk/control.

Risks:
- Buffering is hand-rolled: primary/secondary swap logic, waitqueue timing, and URB-finished flags are easy places for races.
- Disconnect/open lifetime is manual and depends on `open_count` plus deferred delete.
- Reads and writes are synchronous from userspace perspective, but backed by interrupt URBs and timeouts.

Study notes:
- Read path centers on swapping filled primary data into the secondary buffer visible to userspace.
- Write path serializes one interrupt-out URB at a time and waits for completion before queuing more.

## `sources/bpf-next/drivers/usb/misc/apple-mfi-fastcharge.c`
Purpose: device-level USB driver exposing Apple MFi fast-charge control as a `power_supply` device.

Important symbols/configuration:
- Matches Apple vendor ID at USB-driver level, then narrows to product IDs `0x12nn` in `mfi_fc_match()`.
- `struct mfi_device` stores `usb_device`, `power_supply`, dynamically copied `power_supply_desc`, and current `charge_type`.
- Charge types supported:
  - `POWER_SUPPLY_CHARGE_TYPE_TRICKLE` -> `0 mA`
  - `POWER_SUPPLY_CHARGE_TYPE_FAST` -> `2500 mA`
- `apple_mfi_fc_set_charge_type()` issues a vendor USB control request (`0x40`) with the current encoded in both `wValue` and `wIndex`.

Dependencies/integration:
- Uses the USB device-driver API (`usb_device_driver`, not interface driver) and Linux power-supply subsystem.
- Runtime PM is used around property writes.

Risks:
- Protocol assumptions are minimal but opaque: one vendor request with duplicated current fields.
- Initial state is always trickle in software; no hardware query exists.
- The driver is only appropriate for Apple devices matching the MFi product-ID convention.

Study notes:
- Integration is intentionally small: USB transport plus power-supply property mapping.
- `generic_subclass = 1` indicates matching at device-driver level, not per interface.

## `sources/bpf-next/drivers/usb/misc/appledisplay.c`
Purpose: USB backlight driver for Apple Cinema Displays, using HID-class control reports for brightness and an interrupt endpoint for front-panel brightness buttons.

Important symbols/configuration:
- Matches specific Apple product IDs with HID interface class/protocol constraints.
- `struct appledisplay` stores the USB device, one interrupt URB, control/report buffers, a registered `backlight_device`, delayed work, and a mutex for sysfs/control-message serialization.
- Brightness I/O:
  - `appledisplay_bl_get_brightness()` uses `HID_REQ_GET_REPORT` with report `ACD_USB_BRIGHTNESS`
  - `appledisplay_bl_update_status()` uses `HID_REQ_SET_REPORT`
- Button handling:
  - `appledisplay_complete()` decodes `ACD_BTN_BRIGHT_UP` / `ACD_BTN_BRIGHT_DOWN`
  - schedules `appledisplay_work()` to poll brightness while the button remains pressed

Dependencies/integration:
- Uses USB interface driver model, HID class control requests, interrupt URBs, delayed work, and backlight subsystem.

Risks:
- Error cleanup is slightly delicate: probe’s failure path mixes URB, work, coherent buffer, and backlight teardown.
- The URB completion handler resubmits continuously; shutdown relies on `usb_kill_urb()`.
- Brightness state is partly polled from hardware rather than maintained locally.

Study notes:
- This is a hybrid driver: interrupt endpoint for physical buttons, control endpoint for backlight state.
- The delayed-work loop is there to mirror repeated hardware-side brightness changes while a button is held.
