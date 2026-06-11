## `sources/bpf-next/drivers/usb/class/usbtmc.c`
- Purpose: character-driver implementation of the USB Test & Measurement Class, exposing USBTMC/USB488 instruments through `usbtmc%d` device nodes with `read`, `write`, `poll`, `fasync`, and many `ioctl`s.
- Important symbols: `USBTMC_API_VERSION`, `usbtmc_device_data`, `usbtmc_file_data`, `fops`, `usbtmc_driver`, and the request helpers for CLEAR / ABORT / STATUS BYTE / TRIGGER / generic async bulk I/O. `bTag`, `bTag_last_write`, and `bTag_last_read` track protocol sequencing and abortability.
- Dependencies/config: relies on USB core APIs (`usb_control_msg`, `usb_bulk_msg[_killable]`, URBs, anchors, interface registration), UAPI in `<linux/usb/tmc.h>`, and USB class matching via `USB_INTERFACE_INFO(USB_CLASS_APP_SPEC, 3, x)`.
- Integration role: probe discovers bulk and optional interrupt-in endpoints, reads class capabilities, registers a USB class device, then mediates per-open state for timeouts, SRQ handling, async read/write queues, and disconnect/suspend/reset recovery.
- Risks: concurrency is dense (`io_mutex`, `dev_lock`, `err_lock`, wait queues, anchors, atomic flags); protocol correctness depends on strict `bTag` handling and short-packet semantics; user-pointer copying and async completion paths are easy places for regressions; disconnect/zombie handling must stay consistent with open file references and interrupt URB lifetime.
- Study notes: read this as three layers: lifetime/open-close, protocol control requests, and bulk data plane. The most important paths are `usbtmc_read`, `usbtmc_write`, `usbtmc_generic_read`, `usbtmc_generic_write`, `usbtmc_ioctl`, and `usbtmc_interrupt`.

## `sources/bpf-next/drivers/usb/common/Kconfig`
- Purpose: Kconfig entry point for reusable USB-common helpers and small common-side drivers.
- Important symbols: `USB_COMMON`, `USB_LED_TRIG`, `USB_ULPI_BUS`, and `USB_CONN_GPIO`.
- Dependencies/config: `USB_LED_TRIG` depends on `LEDS_CLASS`, `USB_COMMON`, `LEDS_TRIGGERS`; `USB_ULPI_BUS` selects `USB_COMMON`; `USB_CONN_GPIO` depends on `GPIOLIB` and selects `USB_ROLE_SWITCH` and `POWER_SUPPLY`.
- Integration role: these symbols control which objects from `drivers/usb/common/Makefile` are built and which common facilities become available to USB host/gadget/controller code.
- Risks/study: the file is small but ABI-relevant at build time because symbol selection changes module presence (`ulpi`, `usb-conn-gpio.ko`) and indirectly the exported helper surface.

## `sources/bpf-next/drivers/usb/common/Makefile`
- Purpose: build wiring for the shared USB-common directory.
- Important symbols/config: `usb-common.o` is composite from `common.o`, plus `debug.o` under `CONFIG_TRACING` and `led.o` under `CONFIG_USB_LED_TRIG`; separate objects are built for `usb-conn-gpio.o`, `usb-otg-fsm.o`, and `ulpi.o`.
- Dependencies: keyed directly off Kconfig symbols from `drivers/usb/common/Kconfig` and `drivers/usb/core/Kconfig`.
- Integration role: defines which helper code ends up in the core `usb-common` object versus standalone modules/drivers.
- Study notes: useful when tracing symbol ownership; e.g. `usb_decode_ctrl()` only exists when tracing support pulls in `debug.o`.

## `sources/bpf-next/drivers/usb/common/common.c`
- Purpose: shared helper library for host and gadget sides: stringification helpers, DT/firmware property parsing, OTG capability parsing, companion lookup, and common init/exit hooks.
- Important symbols: exported helpers such as `usb_ep_type_string`, `usb_otg_state_string`, `usb_speed_string`, `usb_get_maximum_speed`, `usb_get_maximum_ssp_rate`, `usb_state_string`, `usb_get_dr_mode`, `usb_get_role_switch_default_mode`, `usb_decode_interval`, plus OF-only helpers like `of_usb_get_dr_mode_by_phy` and `of_usb_update_otg_caps`. Globals `usb_debug_root` and `usb_dynids_lock` are also exported.
- Dependencies/config: uses firmware/device-property APIs, OF helpers under `CONFIG_OF`, debugfs, OTG enums/structs, and optional LED trigger init/exit via `common.h`.
- Integration role: central utility layer consumed by USB core, controller drivers, and gadget/OTG code; `subsys_initcall` creates `/sys/kernel/debug/usb` root and initializes USB LED triggers.
- Risks: `usb_get_maximum_speed()` treats SSP strings specially and returns `USB_SPEED_SUPER_PLUS` for matches after `device_property_match_property_string`; OF traversal in `of_usb_get_dr_mode_by_phy()` is subtle and easy to break with node/refcount mistakes.
- Study notes: this file mostly defines exported policy helpers, not active data paths; the interval decoding and DT/firmware parsing helpers are the most behaviorally significant pieces.

## `sources/bpf-next/drivers/usb/common/common.h`
- Purpose: tiny internal header for optional USB LED trigger hooks.
- Important symbols: `ledtrig_usb_init()` and `ledtrig_usb_exit()`, real declarations under `CONFIG_USB_LED_TRIG`, no-op inlines otherwise.
- Dependencies/config: compile-time bridge between `common.c` and `led.c`.
- Integration role: keeps `common.c` free of `#ifdef` noise while allowing optional LED support.
- Study notes: simple, but it determines whether `usb_common_init/exit` call real code or compile away.

## `sources/bpf-next/drivers/usb/common/debug.c`
- Purpose: converts USB control requests into human-readable strings, mainly for trace/debug output.
- Important symbols: `usb_decode_ctrl()` plus a set of internal decoders for standard requests, descriptor types, features, and recipients.
- Dependencies/config: depends on USB chapter 9 constants from `<linux/usb/ch9.h>`; built only when `CONFIG_TRACING` pulls it in from the Makefile.
- Integration role: exported helper intended for tracepoints or debug print formatting; vendor/class requests fall back to generic formatting.
- Risks: string decoding is informational only, but stale enum/constant coverage can silently reduce usefulness; caller must provide CPU-endian `wValue/wIndex/wLength`.
- Study notes: good reference for how the kernel categorizes standard control requests; it does not perform validation, only formatting.

## `sources/bpf-next/drivers/usb/common/led.c`
- Purpose: LED triggers for USB host/gadget activity.
- Important symbols: `DEFINE_LED_TRIGGER(ledtrig_usb_gadget)`, `DEFINE_LED_TRIGGER(ledtrig_usb_host)`, `usb_led_activity()`, `ledtrig_usb_init()`, and `ledtrig_usb_exit()`.
- Dependencies/config: depends on the LED trigger subsystem and is compiled only with `CONFIG_USB_LED_TRIG`.
- Integration role: provides exported `usb_led_activity()` so other USB code can fire one-shot blink events without knowing trigger internals.
- Risks/study: behavior is intentionally minimal; the main thing to note is that null triggers are tolerated by `led_trigger_blink_oneshot()`.

## `sources/bpf-next/drivers/usb/common/ulpi.c`
- Purpose: bus implementation for ULPI PHY devices, including device registration, matching, modalias generation, OF hookup, register debugfs, and driver registration helpers.
- Important symbols: exported `ulpi_read`, `ulpi_write`, `__ulpi_register_driver`, `ulpi_unregister_driver`, `ulpi_register_interface`, `ulpi_unregister_interface`; internal `ulpi_bus`, `ulpi_match`, `ulpi_read_id`, and `ulpi_regs` debugfs show function.
- Dependencies/config: relies on ULPI interfaces/IDs/register definitions, device model bus APIs, OF/ACPI, debugfs, and clock default setup.
- Integration role: controller drivers instantiate a `struct ulpi` with register ops; ULPI PHY drivers then bind on the custom `ulpi` bus via vendor/product match or OF match.
- Risks: device lifetime is spread across `device_register`, OF node refs, debugfs, and release callbacks; `ulpi_read_id()` tolerates missing IDs by falling back to OF module requests, so match behavior depends on firmware description quality.
- Study notes: the control plane is straightforward: create bus device, probe identity, register device, optionally expose register dump. This is infrastructure, not PHY policy.

## `sources/bpf-next/drivers/usb/common/usb-conn-gpio.c`
- Purpose: platform driver that infers USB role from GPIO ID/VBUS signals and drives a `usb_role_switch`, optional VBUS regulator, and a charger `power_supply`.
- Important symbols: `usb_conn_info`, `usb_conn_detect_cable()`, `usb_conn_isr()`, `usb_conn_psy_register()`, PM ops, and OF match `"gpio-usb-b-connector"`.
- Dependencies/config: uses GPIO descriptors, threaded IRQs, delayed work, `usb_role_switch`, optional regulator named `"vbus"`, power-supply registration, pinctrl PM helpers, and IDA for unique charger names.
- Integration role: debounces physical cable state into `USB_ROLE_NONE/HOST/DEVICE`, updates regulator state for host mode, and exposes ONLINE charger status when acting as device.
- Risks: role derivation intentionally prioritizes host when ID is asserted low even if VBUS is also present; repeated-role detection can suppress redundant work but may hide noisy inputs; suspend/resume correctness depends on IRQ wake configuration and delayed-work rescheduling.
- Study notes: the core logic is the four-state ID/VBUS truth table in the comment and `usb_conn_detect_cable()`. Everything else is plumbing around it.

## `sources/bpf-next/drivers/usb/common/usb-otg-fsm.c`
- Purpose: software implementation of the USB 2.0 OTG finite state machine.
- Important symbols: `otg_set_protocol`, `otg_leave_state`, `otg_set_state`, `otg_statemachine`, and HNP polling helpers. State transitions are driven by `struct otg_fsm` flags and timers such as `A_WAIT_VRISE`, `B_SE0_SRP`, `A_AIDL_BDIS`.
- Dependencies/config: depends on OTG/gadget/host abstractions from `<linux/usb/otg*.h>`, controller-provided callbacks like `otg_start_host`, `otg_drv_vbus`, and timer helpers/macros defined elsewhere.
- Integration role: acts as the policy engine for dual-role devices, coordinating host/gadget startup, VBUS drive/charge, local connect/SOF, ADP/SRP/HNP timers, and state exposure in `fsm->otg->state`.
- Risks: correctness is almost entirely in transition conditions and side effects; timer cleanup on state exit is critical; host/gadget callbacks can fail, so protocol changes are not pure state flips.
- Study notes: best read alongside the OTG state enum. `otg_statemachine()` is the transition table; `otg_set_state()` is the action table.

## `sources/bpf-next/drivers/usb/core/Kconfig`
- Purpose: Kconfig for USB core policy and optional USB-wide features.
- Important symbols: `USB_ANNOUNCE_NEW_DEVICES`, `USB_DEFAULT_PERSIST`, `USB_FEW_INIT_RETRIES`, `USB_DYNAMIC_MINORS`, `USB_OTG`, `USB_OTG_PRODUCTLIST`, `USB_OTG_DISABLE_EXTERNAL_HUB`, `USB_OTG_FSM`, `USB_LEDS_TRIGGER_USBPORT`, `USB_AUTOSUSPEND_DELAY`, and `USB_DEFAULT_AUTHORIZATION_MODE`.
- Dependencies/config: several options hinge on `USB`, `PM`, `LEDS_TRIGGERS`, `EXPERT`, or `USB_OTG`; `USB_OTG_FSM` selects `USB_PHY`.
- Integration role: sets core default behaviors for enumeration retries, autosuspend, authorization, OTG support, and build inclusion of OTG FSM / USB-port LED trigger support.
- Risks/study: many of these are policy knobs rather than code selection only; `USB_DEFAULT_AUTHORIZATION_MODE` and `USB_DEFAULT_PERSIST` materially affect device usability and security posture.

## `sources/bpf-next/drivers/usb/core/Makefile`
- Purpose: build manifest for `usbcore.o` and related USB core modules.
- Important symbols/config: `usbcore-y` aggregates the major USB core translation units; optional additions come from `CONFIG_OF`, `CONFIG_USB_XHCI_SIDEBAND`, `CONFIG_USB_PCI`, `CONFIG_ACPI`, and `CONFIG_USB_ONBOARD_DEV`. `ledtrig-usbport.o` is built separately under `CONFIG_USB_LEDS_TRIGGER_USBPORT`.
- Dependencies: reflects the composition of USB core and optional platform integrations.
- Integration role: useful map for locating where a symbol belongs in the monolithic `usbcore` object versus standalone helper modules.
- Study notes: `CFLAGS_trace.o := -I$(src)` shows trace object generation needs local include visibility.

## `sources/bpf-next/drivers/usb/core/buffer.c`
- Purpose: framework-level DMA/coherent buffer allocator for HCDs, including small DMA pool management and page-based mappings.
- Important symbols: `pool_max[]`, `usb_init_pool_max()`, `hcd_buffer_create/destroy`, `hcd_buffer_alloc/free`, and `hcd_buffer_alloc_pages/free_pages`.
- Dependencies/config: uses DMA pools, coherent DMA allocation, generic allocation pools for `localmem_pool`, and falls back to `kmalloc`/`__get_free_pages` when the HCD does not use DMA.
- Integration role: abstracts how HCDs and usbfs mmap paths obtain transfer-safe memory without each controller reinventing allocation policy.
- Risks: pool thresholds must remain compatible with `ARCH_DMA_MINALIGN`; callers must free with the same size path they allocated; `localmem_pool` and non-DMA fallbacks change returned DMA semantics.
- Study notes: the small-pool optimization is size-bucketed, while larger or page-aligned allocations go directly to coherent DMA or controller-local pools.

## `sources/bpf-next/drivers/usb/core/config.c`
- Purpose: parses raw USB configuration and BOS descriptors into kernel-side `usb_host_config`, interface cache, endpoint, and capability structures.
- Important symbols: `usb_get_configuration`, `usb_parse_configuration`, `usb_parse_interface`, `usb_parse_endpoint`, `usb_get_bos_descriptor`, `usb_destroy_configuration`, and `usb_release_interface_cache`.
- Dependencies/config: heavily uses USB descriptor structs/constants, device quirk flags, host-side caches, and endian helpers; logic varies by device speed and `bcdUSB`.
- Integration role: this is the central descriptor sanitization layer between raw device data and the rest of usbcore. It fixes bad intervals/maxpacket values, detects duplicate endpoints, parses SS/SSP/eUSB2 companion descriptors, and truncates malformed configs.
- Risks: this code intentionally tolerates many broken devices by rewriting descriptors; any change can affect device compatibility. Bounds handling is subtle throughout because descriptors are attacker-controlled input from hardware.
- Study notes: follow the pipeline: fetch raw config -> pre-scan descriptor stream to count interfaces/altsettings -> allocate caches -> parse interfaces/endpoints -> optionally fetch BOS. The numerous `dev_notice()` paths document the compatibility policy.

## `sources/bpf-next/drivers/usb/core/devices.c`
- Purpose: generates the textual USB topology/device dump used by the usbfs/debugfs `devices` view.
- Important symbols: formatting strings, `class_decode`, descriptor dump helpers, recursive `usb_device_dump()`, and `usb_device_read()`. Exported fops are `usbfs_devices_fops`.
- Dependencies/config: depends on parsed device/config/interface/endpoint structures, USB bus registry (`usb_bus_idr`), and `usb_decode_interval()`.
- Integration role: read-only inspection surface for userspace/debugging, traversing root hubs and children while holding per-device locks during formatting.
- Risks: output is best-effort and truncated to a temporary two-page buffer per device; recursion depth is capped by `MAX_TOPO_LEVEL`; visible contents include manufacturer/product and optionally serial number.
- Study notes: useful as a compact map of how usbcore represents parsed topology. It is formatting-heavy, not control-path logic.

## `sources/bpf-next/drivers/usb/core/devio.c`
- Purpose: usbfs userspace I/O engine for `/dev/bus/usb/*` character devices, supporting descriptor reads, synchronous control/bulk transfers, async URBs, mmap’d DMA buffers, interface claiming, reset/config ioctls, streams, and suspend controls.
- Important symbols: `usb_dev_state`, `usb_memory`, `async`, `usbdev_file_operations`, `usbfs_driver`, `usbfs_memory_mb`, `usbfs_snoop`, `usbdev_open/release`, `usbdev_mmap`, `usbdev_do_ioctl`, `proc_do_submiturb`, async completion/reaping, and notifier-driven disconnect cleanup.
- Dependencies/config: built on usbcore internals, usbfs UAPI (`usbdevice_fs.h`), HCD buffer helpers, cdev registration, security/cred/pid tracking, scatter-gather, compat ioctls, and PM hooks via `MAYBE_CAP_SUSPEND`.
- Integration role: this is the main boundary where unprivileged or privileged userspace talks directly to USB devices. It claims interfaces using a dedicated `usbfs_driver`, marshals URBs, tracks outstanding async work, and enforces some access and memory limits.
- Risks: highest-risk areas are user-controlled buffer lengths and descriptors, async lifetime/concurrency (`ps->lock`, pending/completed lists, disconnect races), mmap’d DMA ownership, privilege dropping, and cross-driver interference through interface claiming/reset/configuration ioctls.
- Study notes: separate the file into four concerns: state/lifetime, memory accounting and mmap, synchronous transfer helpers, and async URB machinery. The key ABI surface is the large `USBDEVFS_*` ioctl switch in `usbdev_do_ioctl()`.
