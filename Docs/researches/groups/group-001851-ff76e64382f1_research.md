## `sources/bpf-next/drivers/greybus/core.c`
- Purpose: registers the Greybus bus, boot-time disable switch, driver matching, probe/remove/shutdown hooks, and core init/exit sequencing.
- Important symbols/config: `nogreybus` module/core param; `greybus_bus_type`; `greybus_register_driver()`/`greybus_deregister_driver()`; `GB_BUNDLE_AUTOSUSPEND_MS`.
- Dependencies: Greybus device types (`greybus_*_type`), bundle ID tables, runtime PM, `gb_control_bundle_activate()/deactivate()`, `gb_hd_init()/exit()`, `gb_operation_init()/exit()`, debugfs init/cleanup, tracepoint synchronization.
- Integration role: this is the bus-level glue between transport-backed host devices, interfaces/bundles, and protocol drivers.
- Risks: driver matching only uses static `id_table` and explicitly lacks dynamic IDs; probe/remove expect bundle drivers to clean up all connections or trigger `WARN_ON`; runtime-PM semantics are strict and delegated partly to bundle drivers; `uevent` support for bundle loading is still marked `FIXME`.
- Study notes: probe activates the bundle before calling driver `probe()`, enables runtime PM on the bundle device, and leaves interface-level PM balanced with a final `pm_runtime_put()`.

## `sources/bpf-next/drivers/greybus/debugfs.c`
- Purpose: owns the Greybus debugfs root directory.
- Important symbols/config: `gb_debug_root`, `gb_debugfs_init()`, `gb_debugfs_cleanup()`, `gb_debugfs_get()`.
- Dependencies: `debugfs_create_dir()`, `debugfs_remove_recursive()`.
- Integration role: shared anchor used by other files (`es2.c`, `svc.c`) to publish transport/SVC diagnostics.
- Risks: no error handling if debugfs creation fails; callers must tolerate `gb_debugfs_get()` returning `NULL`.
- Study notes: intentionally tiny wrapper; lifetime is global to Greybus core init/exit.

## `sources/bpf-next/drivers/greybus/es2.c`
- Purpose: USB transport driver for ES2 Greybus bridge chips, covering bulk message transport, ARPC control RPCs, CPort allocation, and optional APB log collection.
- Important symbols/config: USB IDs `{0x18d1, 0x1eaf}`; URB pool sizes `NUM_CPORT_IN_URB`, `NUM_CPORT_OUT_URB`, `NUM_ARPC_IN_URB`; reserved CPorts `ES2_CPORT_CDSI0/1`; `struct es2_ap_dev`; `struct arpc`; `es2_driver` (`struct gb_hd_driver`).
- Dependencies: USB control/bulk URBs, `gb_hd_create()/add()/del()/put()`, Greybus message callbacks (`greybus_data_rcvd()`, `greybus_message_sent()`), ARPC message structs from `arpc.h`, debugfs root from `gb_debugfs_get()`, trace event `trace_gb_message_submit()`.
- Integration role: one concrete host-device backend. It exposes Greybus over USB and implements transport-specific CPort lifecycle callbacks used by the common core.
- Risks: CPort ID is packed into `header->pad[0]`, effectively constraining transport-visible IDs to one byte; `apb_get_cport_count()` clamps to `U8_MAX` to match that; ARPC request IDs increment from `int arpc_id_cycle` with no visible wrap strategy; endpoint selection is positional (“first bulk in/out”) and only warns on extras; debugfs log file names are not per-device.
- Study notes: send path reuses a preallocated OUT-URB pool but falls back to dynamic URB allocation under pressure; receive paths resubmit URBs immediately; teardown carefully kills URBs, removes debugfs entries, releases reserved CPorts, and drops the host-device reference.

## `sources/bpf-next/drivers/greybus/gb-beagleplay.c`
- Purpose: BeaglePlay Greybus transport over `serdev` using HDLC framing over UART, plus CC1352 firmware flashing support through a serial bootloader.
- Important symbols/config: HDLC constants (`HDLC_FRAME`, `HDLC_ESC`, `HDLC_XOR`), address constants (`ADDRESS_GREYBUS`, `ADDRESS_DBG`, `ADDRESS_CONTROL`), `TX_CIRC_BUF_SIZE`, `GB_MAX_CPORTS`, `struct gb_beagleplay`, bootloader command/status enums, `gb_hdlc_driver`, `cc1352_bootloader_ops`.
- Dependencies: `serdev`, GPIO descriptors, firmware upload API, CRC32/CRC-CCITT helpers, circular buffer macros, `gb_hd_create()/add()/del()/put()`, `greybus_data_rcvd()`, `greybus_message_sent()`.
- Integration role: another concrete Greybus host backend, but UART-based and tightly coupled to BeaglePlay board management and CC1352 firmware lifecycle.
- Risks: `gb_message_cancel()` is empty, so transport-level cancellation is not implemented; `gb_message_send()` reports completion via `greybus_message_sent(..., 0)` immediately after queueing into the HDLC TX buffer, not after physical transmission; bootloader completion objects are initialized in `gb_fw_init()` but not visibly reinitialized before each wait, which can make repeated command waits unreliable; `cc1352_bootloader_rx()` contains a duplicated oversized-buffer check.
- Study notes: HDLC TX avoids partial-frame writes by calculating worst-case escaped length, waiting for space outside the spinlock, then atomically enqueuing the full frame; flashing mode tears down Greybus/SVC first, toggles GPIOs into bootloader mode, and rebuilds Greybus after reset/CRC verification.

## `sources/bpf-next/drivers/greybus/greybus_trace.h`
- Purpose: declares Greybus tracepoints for messages, operations, connections, bundles, interfaces, modules, and host devices.
- Important symbols/config: event classes `gb_message`, `gb_operation`, `gb_connection`, `gb_bundle`, `gb_interface`, `gb_module`, `gb_host_device`; concrete events like `gb_message_submit`, `gb_operation_create`, `gb_hd_add`.
- Dependencies: `<linux/tracepoint.h>` and the forward-declared Greybus object types.
- Integration role: shared instrumentation surface used across core files for lifecycle and transport observability.
- Risks: no runtime logic here, but field layouts assume referenced structs remain compatible; trace output mixes host/device IDs and protocol fields, so correctness depends on callers passing fully initialized objects.
- Study notes: event coverage is broad enough to reconstruct most request lifecycles: creation, send, receive, cancel, completion, connection enable/disable, bundle/interface/module/host add/remove.

## `sources/bpf-next/drivers/greybus/hd.c`
- Purpose: common host-device abstraction layer sitting above transport drivers and below SVC/modules/connections.
- Important symbols/config: global `gb_hd_bus_id_map`; `gb_hd_create()`, `gb_hd_add()`, `gb_hd_del()`, `gb_hd_shutdown()`, `gb_hd_output()`; CPort reserve/allocate/release helpers; device type `greybus_hd_type`.
- Dependencies: `ida`, generic device core, `greybus_bus_type`, `gb_svc_create()/add()/del()/put()`, tracepoints exported from `greybus_trace.h`.
- Integration role: wraps a transport-provided `struct gb_hd_driver` and creates the Greybus-visible host device plus its SVC connection.
- Risks: creation hard-fails if mandatory transport callbacks `message_send` or `message_cancel` are missing; buffer size and CPort count are strictly validated; failure after `device_add()` but before usable SVC only unwinds via `device_del()`.
- Study notes: `gb_hd_create()` allocates `sizeof(*hd) + driver->hd_priv_size`, so transport-private state is embedded directly after `struct gb_host_device`.

## `sources/bpf-next/drivers/greybus/interface.c`
- Purpose: manages interface activation, DME probing, power control, mode switching, manifest-driven enumeration, runtime PM, and interface sysfs.
- Important symbols/config: timeouts/autosuspend constants; Toshiba DME attribute IDs; interface sysfs attrs (`vendor_id`, `product_id`, `serial_number`, `power_state`, `interface_type`, power samples); `gb_interface_activate()/deactivate()/enable()/disable()/request_mode_switch()`.
- Dependencies: SVC control/power/DME operations, control-connection helpers, manifest parser, bundle creation/add/destroy, runtime PM, workqueues/completions.
- Integration role: this is the per-interface state machine between hotplugged modules and the bundle/control devices exposed on the Greybus bus.
- Risks: DME discovery is explicitly Toshiba-centric and rejects unknown manufacturers; several behavior switches are quirk-based (`NO_GMP_IDS`, `NO_INIT_STATUS`, `LEGACY_MODE_SWITCH`, `NO_PM`, etc.); enable path tolerates partial bundle registration by destroying failed bundles and continuing; suspend/resume ordering depends on control, hibernate, and refclk transitions succeeding in sequence.
- Study notes: `active` and `enabled` are separate phases. Activation powers/links/routes the interface; enablement opens the control connection, fetches/parses the manifest, registers bundles, and enables runtime PM.

## `sources/bpf-next/drivers/greybus/manifest.c`
- Purpose: parses interface manifests into temporary descriptor records, resolves strings, creates bundles, and attaches CPort descriptors.
- Important symbols/config: `struct manifest_desc`; `identify_descriptor()`; `gb_string_get()`; `gb_manifest_parse_cports()`, `gb_manifest_parse_bundles()`, `gb_manifest_parse_interface()`, `gb_manifest_parse()`.
- Dependencies: Greybus manifest/descriptor structs, `intf->manifest_descs`, `gb_bundle_create()/destroy()`.
- Integration role: called from `gb_interface_enable()` after fetching the manifest over the control connection; it is the source of bundle/cport topology.
- Risks: parsing is strict and rejects malformed sizes/types early; exactly one interface descriptor is required; unknown descriptor types hard-fail rather than being skipped; invalid bundle/cport groups are often dropped bundle-by-bundle, so interfaces can partially enumerate.
- Study notes: descriptors are first indexed into a linked list, then consumed destructively as strings/interface/bundles are processed; leftover descriptors only produce an informational “excess descriptors” message.

## `sources/bpf-next/drivers/greybus/module.c`
- Purpose: represents a Greybus module as a parent device that owns one or more interfaces and exposes a sysfs eject control.
- Important symbols/config: sysfs attrs `eject`, `module_id`, `num_interfaces`; `gb_module_create()`, `gb_module_add()`, `gb_module_del()`, `gb_module_put()`.
- Dependencies: interface create/add/enable/disable/deactivate/del/put, `gb_svc_intf_eject()`, Greybus bus/device core, tracepoints.
- Integration role: SVC hotplug events create/remove these objects; modules group interface lifecycle under a single host-visible parent.
- Risks: interface IDs are derived as `module_id + i`, so correctness depends on SVC event semantics matching that layout; sysfs eject tears down local interfaces before issuing SVC eject, so a later SVC failure leaves the module already locally disabled.
- Study notes: failed interface activation still allows `gb_interface_add()` for non-dummy cases, so a broken interface can still appear in sysfs even if not enabled.

## `sources/bpf-next/drivers/greybus/operation.c`
- Purpose: transport-independent Greybus RPC engine: message allocation, operation lifecycle, sync/async request handling, timeouts, response matching, and cancellation.
- Important symbols/config: slab caches `gb_operation_cache`/`gb_message_cache`; completion workqueue `gb_operation_completion_wq`; result state machine using `-EBADR` and `-EINPROGRESS`; `gb_operation_create_*()`, `gb_operation_request_send()`, `gb_connection_recv()`, `greybus_message_sent()`, cancellation helpers.
- Dependencies: host-driver callbacks (`message_send`, `message_cancel`), connection state/locks, timers, workqueues, tracepoints.
- Integration role: core messaging layer used by SVC and protocol drivers regardless of underlying transport.
- Risks: correctness depends on transport drivers always calling `greybus_message_sent()`; result-setting is concurrency-sensitive and intentionally “first final result wins”; cancellation waits on `operation->active` transitions and assumes transports honor `message_cancel`; short-response acceptance depends on external policy via `gb_operation_short_response_allowed()`.
- Study notes: incoming messages are copied in atomic context into operation-owned buffers, then processed on workqueues; outgoing operations store both request and preallocated response buffers, with timeout-driven completion routed through the global completion workqueue.

## `sources/bpf-next/drivers/greybus/svc.c`
- Purpose: implements the SVC protocol endpoint, including protocol handshake, hotplug event handling, power/DME/route/connection wrapper ops, sysfs/debugfs, and deferred request processing.
- Important symbols/config: SVC state machine (`GB_SVC_STATE_RESET`, `PROTOCOL_VERSION`, `SVC_HELLO`); sysfs attrs `endo_id`, `ap_intf_id`, `intf_eject`, `watchdog`, `watchdog_action`; deferred request wrapper `struct gb_svc_deferred_request`; `gb_svc_create()/add()/del()`.
- Dependencies: operation helpers, static SVC connection creation, module/interface lifecycle helpers, debugfs root, watchdog support, pwrmon protocol messages.
- Integration role: control-plane heart of a Greybus host. It discovers the AP/Endo link, creates modules/interfaces on hotplug events, and exposes low-level control services used by `interface.c`.
- Risks: several paths are explicitly marked hacks/FIXME, especially forced eject and the post-HELLO UniPro power-mode change; device registration happens only after receiving `SVC_HELLO`, so SVC exists in a partially initialized state before that; deferred processing relies on manual operation refcounting to outlive request handlers.
- Study notes: request ordering is enforced strictly by `svc->state`; hotplug and mailbox/oops requests are quickly validated then deferred onto an ordered workqueue to serialize topology changes outside the request path.

## `sources/bpf-next/drivers/greybus/svc_watchdog.c`
- Purpose: optional watchdog around the SVC connection that periodically pings and reacts to failures.
- Important symbols/config: `struct gb_svc_watchdog`; `SVC_WATCHDOG_PERIOD`; `gb_svc_watchdog_create()/destroy()/enable()/disable()`; actions `GB_SVC_WATCHDOG_BITE_PANIC_KERNEL` and `GB_SVC_WATCHDOG_BITE_RESET_UNIPRO`.
- Dependencies: delayed work, PM notifier, `gb_svc_ping()`, `call_usermodehelper()`.
- Integration role: attached after SVC hello to monitor controller health and optionally trigger recovery.
- Risks: reset path is Android-specific (`/system/bin/start unipro_reset`); `reset_work` is a single file-scope static delayed work, so it is not naturally per-SVC; on reset action the watchdog disables itself after scheduling recovery, so it will not retry unless re-enabled.
- Study notes: suspend integration is minimal but sensible: disable before suspend, re-enable after resume via PM notifier callbacks.
