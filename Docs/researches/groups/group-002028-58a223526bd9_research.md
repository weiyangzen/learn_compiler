## `sources/bpf-next/drivers/input/mouse/synaptics.c`
- Purpose: main PS/2 Synaptics touchpad driver; handles device detection, capability queries, PS/2 absolute/relative packet decoding, pass-through TrackPoint support, DMI/PNP quirks, and optional SMBus/InterTouch handoff.
- Important symbols/config: `synaptics_detect()`, `synaptics_query_hardware()`, `synaptics_set_mode()`, `synaptics_process_byte()`, `synaptics_process_packet()`, `synaptics_setup_intertouch()`; feature blocks are compiled under `CONFIG_MOUSE_PS2_SYNAPTICS` and `CONFIG_MOUSE_PS2_SYNAPTICS_SMBUS`; PNP/DMI tables gate clickpad/topbuttonpad/ForcePad/OLPC/Toshiba/Cr-48 behavior.
- Dependencies/integration/risk: depends on `psmouse`, `libps2`, serio, input-mt, DMI, RMI/SMBus helpers, and bitfield macros from `synaptics.h`; integrates by configuring `psmouse` callbacks and optionally creating a pass-through serio child or SMBus companion; risk areas are firmware-specific packet quirks, mixed button semantics on clickpads/ForcePads, capability-query failure paths that degrade with warnings instead of hard failure, and dense conditional behavior around extended caps and AGM/image-sensor modes.

## `sources/bpf-next/drivers/input/mouse/synaptics.h`
- Purpose: shared protocol/header definitions for the PS/2 Synaptics driver family.
- Important symbols/config: query IDs (`SYN_QUE_*`), mode bits (`SYN_BIT_*`), capability extractors (`SYN_CAP_*`, `SYN_EXT_CAP_*`), identity/model macros (`SYN_ID_*`, `SYN_MODEL_*`), packet type enum, and core structs `synaptics_hw_state`, `synaptics_device_info`, `synaptics_data`.
- Dependencies/integration/risk: consumed primarily by `synaptics.c`; correctness depends on bitfield layout matching vendor protocol exactly, so any macro error cascades into mis-decoding hardware identity, coordinate limits, button routing, and mode negotiation.

## `sources/bpf-next/drivers/input/mouse/synaptics_i2c.c`
- Purpose: legacy SMBus/I2C Synaptics touchpad driver that exposes the device as a relative mouse, with IRQ-driven or polling-based input collection.
- Important symbols/config: module params `no_decel`, `reduce_report`, `no_filter`, `polling_req`, `scan_rate`; register accessors `synaptics_i2c_reg_get/set()`, config/reset path `synaptics_i2c_reset_config()`, work loop `synaptics_i2c_work_handler()`, PM callbacks, and `synaptics_i2c_probe()`.
- Dependencies/integration/risk: depends on SMBus page-select register protocol, delayed work, PM, IRQ, and input core; integrates as an `i2c_driver` with one relative-motion `input_dev`; risk areas are global module params affecting all devices, minimal locking by design, silent fallback from IRQ to polling, and sparse feature support compared with RMI/InterTouch paths.

## `sources/bpf-next/drivers/input/mouse/synaptics_usb.c`
- Purpose: USB Synaptics driver for touchpads, sticks, touchscreens, cPad/display variants, using alternate USB interface settings and interrupt URBs.
- Important symbols/config: product IDs and `SYNUSB_*` flags classify device type; `synusb_report_touchpad()`, `synusb_report_stick()`, `synusb_irq()`, `synusb_open/close()`, and `synusb_probe()` implement I/O and input registration.
- Dependencies/integration/risk: depends on USB core, autosuspend, input core, and endpoint discovery; integrates as a `usb_driver` and maps device classes onto absolute or relative input capabilities; risk areas are lightly-tested stick/touchscreen paths, fixed 8-byte packet assumptions, alternate-setting selection, and dual-role combo-device logic keyed on interface number.

## `sources/bpf-next/drivers/input/mouse/touchkit_ps2.c`
- Purpose: tiny PS/2 touchscreen detector/handler for eGalax TouchKit devices.
- Important symbols/config: detection command constants, coordinate extract macros, `touchkit_ps2_detect()`, and `touchkit_ps2_process_byte()` for fixed 5-byte packets.
- Dependencies/integration/risk: depends on `psmouse` and `libps2`; integrates by repurposing a `psmouse` instance into an absolute `BTN_TOUCH` device with vendor/name set on success; risk is low complexity but protocol handling is rigid, with no resync/error recovery beyond packet length and handshake validation.

## `sources/bpf-next/drivers/input/mouse/touchkit_ps2.h`
- Purpose: minimal public declaration for the TouchKit PS/2 detector.
- Important symbols/config: `touchkit_ps2_detect()` prototype only.
- Dependencies/integration/risk: used by surrounding `psmouse` detection tables elsewhere; no local logic risk beyond keeping prototype/signature aligned with implementation.

## `sources/bpf-next/drivers/input/mouse/trackpoint.c`
- Purpose: PS/2 TrackPoint driver with variant detection, parameter programming, sysfs tuning attributes, reconnect handling, and optional doubletap enablement on selected Lenovo firmware IDs.
- Important symbols/config: low-level commands `trackpoint_read/write/toggle_bit()`, sysfs attribute generators `TRACKPOINT_*_ATTR`, sync path `trackpoint_sync()`, protocol probe `trackpoint_start_protocol()`, and `trackpoint_detect()`; variant gating uses `TP_VARIANT_*` plus PNP firmware heuristics.
- Dependencies/integration/risk: depends on `psmouse`, `libps2`, serio sysfs/device APIs, and definitions from `trackpoint.h`; integrates by attaching private state to `psmouse`, adding attribute group, and programming non-default hardware parameters on init/reconnect; risk areas are raw register writes/toggles, asymmetric support across non-IBM variants, manual PNP denylist logic for doubletap, and recoverability if firmware/state drift differs from assumptions.

## `sources/bpf-next/drivers/input/mouse/trackpoint.h`
- Purpose: protocol constants, register addresses, defaults, and private state definition for TrackPoint support.
- Important symbols/config: command opcodes (`TP_COMMAND`, `TP_READ_ID`, `TP_WRITE_MEM`, `TP_TOGGLE`), RAM/register locations (`TP_SENS`, `TP_SPEED`, etc.), toggle masks, default values (`TP_DEF_*`), `MAKE_PS2_CMD`, and `struct trackpoint_data`.
- Dependencies/integration/risk: tightly coupled to `trackpoint.c`; the aliasing of some register addresses for different semantics and heavy use of magic values means spec drift or wrong variant interpretation could directly misprogram hardware behavior.

## `sources/bpf-next/drivers/input/mouse/vmmouse.c`
- Purpose: VMware/QEMU virtual PS/2 mouse driver that tunnels absolute and relative events through VMware hypercalls and exposes a second absolute input device.
- Important symbols/config: hypercall command constants, `vmmouse_enable()/disable()`, `vmmouse_report_events()`, `vmmouse_process_byte()`, `vmmouse_detect()`, and `vmmouse_init()`; supported hypervisors are explicitly limited to VMware and KVM.
- Dependencies/integration/risk: depends on `asm/vmware.h`, hypervisor detection, `psmouse`, and input core; integrates by hijacking the PS/2 channel, creating an extra absolute `input_dev`, and routing button events between relative and absolute devices; risk areas are hypercall protocol assumptions, queue-length validation, dual-device button-state coordination, and behavior when hypervisor support is partial or inconsistent.

## `sources/bpf-next/drivers/input/mouse/vmmouse.h`
- Purpose: small header for VMMouse naming and public entry points.
- Important symbols/config: `VMMOUSE_PSNAME`, `vmmouse_detect()`, `vmmouse_init()`.
- Dependencies/integration/risk: consumed by `psmouse` integration code; minimal local risk.

## `sources/bpf-next/drivers/input/mouse/vsxxxaa.c`
- Purpose: serio/RS232 driver for DEC VSXXX-AA/GA mice and VSXXX-AB tablets, including hotplug/self-test parsing and mixed relative/absolute packet handling.
- Important symbols/config: packet classifiers (`VSXXXAA_PACKET_*`), buffer management (`vsxxxaa_queue_byte()`, `vsxxxaa_drop_bytes()`), handlers for REL/ABS/POR packets, and serio lifecycle `vsxxxaa_connect()/disconnect()/interrupt()`.
- Dependencies/integration/risk: depends on serio, input core, and an internal packet buffer/parser; integrates as a standalone `serio_driver` that learns device type from POR packets and then forces standard streaming mode by writing ASCII commands; risk areas are stream resynchronization, noisy error logging on malformed data, fixed small buffer sizing, and mixed support for mouse/tablet semantics in one parser.

## `sources/bpf-next/drivers/input/mousedev.c`
- Purpose: generic userspace mouse emulation layer that converts input events into PS/2/IMPS/ExplorerPS/2 byte streams for `/dev/input/mouse*`, `/dev/input/mice`, and optional `psaux`.
- Important symbols/config: module params `xres`, `yres`, `tap_time`; event translators `mousedev_touchpad_event()`, `mousedev_abs_event()`, `mousedev_rel_event()`, queueing in `mousedev_notify_readers()`, PS/2 packet synthesis in `mousedev_packet()`, and char-device lifecycle around `mousedev_create()/destroy()`.
- Dependencies/integration/risk: depends on input handler infrastructure, cdev/miscdevice APIs, RCU, waitqueues, and fasync; integrates by attaching to broad classes of input devices and multiplexing them into per-device and combined mouse nodes; risk areas are legacy protocol emulation semantics, touchpad tap emulation heuristics, shared `mousedev_mix` state, and subtle concurrency between input event delivery and client packet buffering.

## `sources/bpf-next/drivers/input/rmi4/Kconfig`
- Purpose: build-time feature matrix for the Synaptics RMI4 stack, including transport drivers and per-function handlers.
- Important symbols/config: `RMI4_CORE`, transports `RMI4_I2C/SPI/SMB`, function switches `RMI4_F03/F11/F12/F1A/F21/F30/F34/F3A/F54/F55`, and helper symbols like `RMI4_2D_SENSOR` and `RMI4_F03_SERIO`.
- Dependencies/integration/risk: shapes object inclusion in the Makefile and conditional code paths in PS/2 Synaptics InterTouch handoff; notable dependency edges are `RMI4_F54` requiring `VIDEO_DEV` compatibility and `RMI4_SMB` being needed for the “better bus” path mentioned in `synaptics.c`.

## `sources/bpf-next/drivers/input/rmi4/Makefile`
- Purpose: compilation map for the RMI4 subsystem.
- Important symbols/config: `rmi_core-y` base objects, conditional function objects keyed to `CONFIG_RMI4_*`, and transport modules `rmi_i2c.o`, `rmi_spi.o`, `rmi_smbus.o`.
- Dependencies/integration/risk: directly mirrors `Kconfig`; the main study value is understanding which function handlers are always in `rmi_core` versus built conditionally, especially for tracing what `rmi_bus.c` expects to register at runtime.

## `sources/bpf-next/drivers/input/rmi4/rmi_2d_sensor.c`
- Purpose: shared helper layer for RMI F11/F12-style 2D sensors, covering axis alignment, MT slot reporting, relative-motion reporting, input capability setup, and DT property parsing.
- Important symbols/config: `rmi_2d_sensor_abs_process()`, `rmi_2d_sensor_abs_report()`, `rmi_2d_sensor_rel_report()`, `rmi_2d_sensor_configure_input()`, and `rmi_2d_sensor_of_probe()`; alignment fields include flips, swaps, clipping, offsets, and mm-based resolution.
- Dependencies/integration/risk: depends on `rmi_driver` state, input-mt, OF helpers, and `struct rmi_2d_sensor`; integrates as reusable logic called by specific RMI function drivers rather than a standalone driver; risk areas are coordinate transformation correctness, ambiguous clipping code (`clip_*_high` presence vs bound choice), and dependence on caller-populated `tracking_pos`, `tracking_slots`, and geometry fields.

## `sources/bpf-next/drivers/input/rmi4/rmi_2d_sensor.h`
- Purpose: public interface and data model for the shared RMI 2D sensor helpers.
- Important symbols/config: object-type enum, `struct rmi_2d_sensor_abs_object`, `struct rmi_2d_sensor`, and prototypes for OF probe, abs/rel processing, and input configuration.
- Dependencies/integration/risk: consumed by F11/F12-style function drivers; risk is mostly structural coupling, because callers must correctly initialize many fields before helper use.

## `sources/bpf-next/drivers/input/rmi4/rmi_bus.c`
- Purpose: core RMI4 bus implementation that registers physical transport devices, instantiates per-function devices, matches them to handlers, creates nested IRQ mappings, and bootstraps function-handler registration.
- Important symbols/config: transport/device registration via `rmi_register_transport_device()`, function registration via `rmi_register_function()`, handler registration via `__rmi_register_function_handler()`, `rmi_bus_type`, `rmi_create_function_irq()`, and `rmi_of_property_read_u32()`.
- Dependencies/integration/risk: depends on generic driver core, irqdomain, OF, and exported handler objects from `rmi_driver.h`; integrates as the bus substrate beneath transport drivers and function handlers; risk areas are dynamic IRQ mapping/lifetime, automatic handler table composition based on `CONFIG_RMI4_*`, and requiring function numbers to match handlers exactly.

## `sources/bpf-next/drivers/input/rmi4/rmi_bus.h`
- Purpose: internal/public RMI bus API and core abstractions shared across the subsystem.
- Important symbols/config: `struct rmi_function`, `struct rmi_function_handler`, transport read/write/reset helpers (`rmi_read*`, `rmi_write*`, `rmi_reset()`), debug flags, and utility accessors for platform data and driver conversion.
- Dependencies/integration/risk: included broadly across RMI function/driver sources; variable-length `irq_mask[]` and callback-heavy handler model are important study points for understanding ownership and interrupt routing.

## `sources/bpf-next/drivers/input/rmi4/rmi_driver.c`
- Purpose: physical RMI device driver core; performs initial reset, scans the PDT, counts/allocates IRQ resources, creates function devices, manages interrupt fanout, suspend/resume, register-descriptor parsing, and top-level input device setup.
- Important symbols/config: PDT scanning (`rmi_scan_pdt()`, `rmi_read_pdt_entry()`), interrupt setup (`rmi_probe_interrupts()`, `rmi_irq_init()`, `rmi_process_interrupt_requests()`), function creation (`rmi_create_function()`, `rmi_init_functions()`), reset/config orchestration, and register-descriptor helpers.
- Dependencies/integration/risk: depends on `rmi_bus`, irqdomain, kfifo-based ATTN staging, input core, and F01/F34 helper hooks; integrates as the single physical driver bound to every registered transport device; risk areas are complex startup ordering, bootloader-mode handling, FIFO-backed interrupt data lifetime, bitmap-sized IRQ memory layout, and many paths that continue after recoverable initialization failures.

## `sources/bpf-next/drivers/input/rmi4/rmi_driver.h`
- Purpose: declarations and constants for the physical RMI driver core and shared helper interfaces.
- Important symbols/config: PDT constants, register-descriptor structs, function prototypes for reset/IRQ/PDT/init flows, optional F03/F34 helper stubs, and extern declarations for all function handlers.
- Dependencies/integration/risk: shared across the entire RMI stack; study focus should be how optional stubs preserve call sites when features are disabled and how PDT/register-descriptor constants shape low-level parsing in `rmi_driver.c`.

## `sources/bpf-next/drivers/input/rmi4/rmi_f01.c`
- Purpose: handler for mandatory RMI Function 01, responsible for device identity/properties, base power-management controls, sysfs exposure, reset detection, and suspend/resume sleep-mode programming.
- Important symbols/config: property parsing in `rmi_f01_read_properties()`, probe/config path `rmi_f01_probe()/rmi_f01_config()`, power-management bits (`RMI_F01_CTRL0_*`), status helpers (`RMI_F01_STATUS_*`), sysfs attributes for manufacturer/date/product/firmware/package IDs, and `rmi_f01_attention()`.
- Dependencies/integration/risk: depends on `rmi_driver`, OF-backed platform power settings, and being present on every device; integrates as the anchor function that marks the device configured and triggers full reset reconfiguration when `UNCONFIGURED` status is seen; risk areas are variable query-layout parsing, write ordering during probe, sleep-mode restoration semantics, and the centrality of F01 to the rest of the subsystem if configuration or reset handling goes wrong.
