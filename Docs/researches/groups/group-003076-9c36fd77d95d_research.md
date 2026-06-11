## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-msg.h`
- Purpose: wire-format contract for MMAL messages exchanged over VCHIQ between the host driver and VideoCore firmware.
- Important symbols: `VC_MMAL_VER`/`VC_MMAL_MIN_VER`, `MMAL_MSG_MAX_SIZE`/`MMAL_MSG_MAX_PAYLOAD`, `enum mmal_msg_type`, `enum mmal_msg_port_action_type`, buffer flags such as `MMAL_BUFFER_HEADER_FLAG_EOS`, and the top-level `struct mmal_msg`.
- Layout-critical structs: `mmal_msg_header`, component/port request-reply structs, `mmal_msg_buffer_from_host`, and parameter/event payload structs. The header comments explicitly warn that protocol layout assumes 32-bit pointers and no padding.
- Dependencies: pulls in `mmal-msg-common.h`, `mmal-msg-format.h`, `mmal-msg-port.h`, and `mmal-vchiq.h`; embedded members such as `struct mmal_port`, `struct mmal_es_format`, and `union mmal_es_specific_format` tie it to the rest of the MMAL type system.
- Integration role: `mmal-vchiq.c` builds and decodes these structs directly, and `vchiq_mmal_init()` later enforces ABI size assumptions with `BUILD_BUG_ON()`.
- Risks/study notes: protocol safety depends on struct packing and fixed-width types; reply structs duplicate `status` both in message header and payload; `payload[MMAL_MSG_MAX_PAYLOAD]` provides a raw fallback but can hide type/size mismatches.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-parameters.h`
- Purpose: numeric parameter namespace and payload definitions for MMAL port/component configuration, especially camera/video controls.
- Important symbols: parameter group bases (`MMAL_PARAMETER_GROUP_*`), large enums for common/camera/video parameter IDs, and payload structs such as `mmal_parameter_camera_config`, `mmal_parameter_displayregion`, `mmal_parameter_imagefx_parameters`, and `mmal_parameter_camera_info`.
- Dependencies: relies on `<linux/math.h>` for `struct s32_fract`; these structs are intended to be copied into MMAL parameter message payloads from `mmal-vchiq.c`.
- Integration role: provides the stable IDs and value layouts used by `vchiq_mmal_port_parameter_set()` / `_get()` callers when talking to firmware.
- Risks/study notes: this file is mostly ABI definition, so enum values and struct field order matter more than local logic; several comments mention “Unused?” or implied firmware contracts, which is a sign to verify usage sites before changing anything.
- Extra note: some enums include explicit large sentinel values (`0x7FFFFFFF`) to pin representation expectations across firmware/user boundaries.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-vchiq.c`
- Purpose: host-side MMAL transport layer over VCHIQ for Raspberry Pi BCM2835 V4L2 components, ports, parameters, and buffer flow.
- Core state: `struct mmal_msg_context` tracks either sync replies or bulk buffer completions; `struct vchiq_mmal_instance` owns the VCHIQ service handle, context IDR, component table, ordered bulk workqueue, and serialization mutex.
- Main operations: synchronous control messaging via `send_synchronous_mmal_msg()`, component lifecycle (`create_component()`, `destroy_component()`, `enable_component()`), port info/format sync (`port_info_get()`, `port_info_set()`), parameter get/set, and buffer submission/completion (`buffer_from_host()`, `buffer_to_host_cb()`, bulk receive callbacks).
- Dependencies: VCHIQ kernel APIs, MMAL wire structs from `mmal-msg.h`, port/component definitions from `mmal-vchiq.h`, and Linux workqueue/IDR/completion primitives.
- Integration role: this is the implementation behind the exported `vchiq_mmal_*` API used by higher BCM2835 camera/video driver layers; `mmal_service_callback()` is the central dispatcher for incoming firmware traffic.
- Risks: heavy concurrency surface around workqueues, callbacks, and context lifetime; timeout path in `send_synchronous_mmal_msg()` explicitly notes late-reply cleanup is unresolved; `buffer_to_host_work_cb()` relies on ordering to avoid VCHIQ callback-thread deadlock.
- Code-level issues worth studying: `port_info_set()` reads `rmsg->u.port_info_get_reply.status` after a `PORT_INFO_SET` reply, which works only if layouts match; `vchiq_mmal_submit_buffer()` always returns `0`, so non-`-EINVAL` submission failures are swallowed; several comments mark serious underflow/error handling as TODO.

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-vchiq.h`
- Purpose: public internal header for the MMAL-over-VCHIQ host interface implemented in `mmal-vchiq.c`.
- Important types: `struct vchiq_mmal_port`, `struct vchiq_mmal_component`, `struct vchiq_mmal_port_buffer`, callback type `vchiq_mmal_buffer_cb`, and stream-type enum `vchiq_mmal_es_type`.
- Configuration/constants: `MAX_PORT_COUNT` bounds per-component port arrays; `MMAL_FORMAT_EXTRADATA_MAX_SIZE` caps inline format extradata copied into protocol messages.
- Dependencies: includes `mmal-common.h` and `mmal-msg-format.h`; the `format` and `es` fields are directly mirrored into protocol payloads.
- Integration role: defines the state that higher driver code manipulates and the exported entry points for instance init/finalize, component/port management, format/parameter operations, tunneling, version queries, and buffer lifecycle.
- Risks/study notes: `MAX_PORT_COUNT` is a hard structural limit while firmware-reported counts are dynamic; buffer callback ownership and `buffers_with_vpu` accounting are important for teardown correctness.

## `sources/bpf-next/drivers/platform/surface/Kconfig`
- Purpose: top-level Kconfig menu for Microsoft Surface platform-specific drivers.
- Important configuration: `SURFACE_PLATFORMS` gate plus per-driver tristates such as `SURFACE_ACPI_NOTIFY`, `SURFACE_AGGREGATOR_*`, `SURFACE_DTX`, `SURFACE_HOTPLUG`, and `SURFACE_PLATFORM_PROFILE`.
- Dependencies: options express platform/build prerequisites (`ACPI`, `DMI`, `SPI`, `INPUT`, `SURFACE_AGGREGATOR`, `SURFACE_AGGREGATOR_BUS`, etc.), which shape which source files can be built.
- Integration role: exposes user-visible kernel config surface and includes the subordinate `drivers/platform/surface/aggregator/Kconfig`.
- Risks/study notes: several features depend on the aggregator core being enabled; the help text clarifies that registry/hub options instantiate devices but do not replace the actual function drivers.

## `sources/bpf-next/drivers/platform/surface/Makefile`
- Purpose: maps Surface Kconfig symbols to object files and the `aggregator/` subdirectory.
- Important configuration: each `obj-$(CONFIG_...)` line is the build linkage for one driver or submodule; `CONFIG_SURFACE_AGGREGATOR` descends into the aggregator core.
- Integration role: this file is the concrete build manifest corresponding to `drivers/platform/surface/Kconfig`.
- Study notes: useful for tracing which module names come from which symbols, especially `surface_aggregator_cdev`, `surface_aggregator_hub`, `surface_aggregator_registry`, and `surface_platform_profile`.

## `sources/bpf-next/drivers/platform/surface/aggregator/Kconfig`
- Purpose: Kconfig for the Surface System Aggregator Module subsystem itself.
- Important configuration: `SURFACE_AGGREGATOR` builds the SSAM/SSH core, `SURFACE_AGGREGATOR_BUS` enables the dedicated bus/client-device model, and `SURFACE_AGGREGATOR_ERROR_INJECTION` adds fault-injection support.
- Dependencies: requires `SERIAL_DEV_BUS` and `ACPI && !RISCV`; selects `CRC_ITU_T`, matching the SSH packet/message CRC usage visible elsewhere.
- Integration role: this is the feature gate for `core.c`, `controller.c`, packet/request layers, and optionally `bus.c`.
- Study notes: the help text clearly scopes support to SAM-over-SSH devices, not older SAM-over-HID generations.

## `sources/bpf-next/drivers/platform/surface/aggregator/Makefile`
- Purpose: build composition for the `surface_aggregator` module.
- Important configuration: forces `core.o` to include local trace definitions via `CFLAGS_core.o = -I$(src)`, and assembles `core.o`, parser, packet/request layers, optional `bus.o`, and `controller.o` into one module.
- Integration role: reflects the layering of the subsystem: `core` driver entry, transport/parser/request infrastructure, optional bus abstraction, then controller logic.
- Study notes: the bus layer is conditionally compiled into the same module, not a separate loadable object.

## `sources/bpf-next/drivers/platform/surface/aggregator/bus.c`
- Purpose: implements the `surface_aggregator` bus, SSAM client-device lifetime, matching, uevent/modalias generation, and firmware-node-driven child registration.
- Important symbols: `ssam_device_type`, `ssam_device_alloc()`, `ssam_device_add()/remove()`, `ssam_device_id_match()`, `__ssam_device_driver_register()`, `ssam_bus_register()`, and `__ssam_register_clients()/ssam_remove_clients()`.
- Dependencies: Linux driver core, firmware node helpers, and public SSAM controller/device headers; uses `ssam_controller_get/put()` to tie device lifetime to controller lifetime.
- Integration role: gives non-ACPI/non-autodiscovered SSAM devices a proper bus and modalias (`ssam:d..c..t..i..f..`) so dedicated client drivers can bind cleanly.
- Risks: `ssam_bus_match()` assumes `sdrv->match_table` is usable; client add/remove correctness depends on controller state locking and correct parentage/device-link setup.
- Study notes: node naming convention is strict: child firmware nodes must be named `ssam:<uid>`, where UID parses as five hex bytes separated by colons.

## `sources/bpf-next/drivers/platform/surface/aggregator/bus.h`
- Purpose: tiny configuration wrapper exposing bus registration APIs only when `CONFIG_SURFACE_AGGREGATOR_BUS` is enabled.
- Important symbols: `ssam_bus_register()` and `ssam_bus_unregister()`, with stubbed no-op inlines when the bus is disabled.
- Integration role: lets `core.c` unconditionally call bus setup/teardown without scattering `#ifdef`s.
- Study notes: this is standard kernel optional-subsystem plumbing; behavior is compile-time gated, not runtime gated.

## `sources/bpf-next/drivers/platform/surface/aggregator/controller.c`
- Purpose: main SSAM controller implementation covering request ID generation, event completion, notifier/event registry, power-state notifications, wake IRQ handling, controller lifecycle, and synchronous request submission.
- Important subsystems: safe counters (`ssh_seq_*`, `ssh_rqid_*`), notifier chains with SRCU and RB-tree refcounting, event completion queues/workqueues, controller lifecycle (`ssam_controller_init/start/shutdown/destroy`), and synchronous request helpers (`ssam_request_*`, `ssam_request_do_sync*`).
- Dependencies: ACPI/serdev/gpio/IRQ/workqueue infrastructure; local request transport (`ssh_request_layer.h`), message builder usage via callers, and public SSAM controller API types.
- Integration role: this is the subsystem core logic that `core.c` wires to a `serdev_device`; bus/device drivers and higher clients rely on its exported APIs for requests, notifications, suspend/resume coordination, and firmware capability discovery.
- Risks: complex lifetime/concurrency model spanning rwsem state locks, SRCU notifier lists, workqueues, and transport shutdown; comments explicitly note unimplemented wake-event release logic and partial flush semantics.
- Power-management details: capability discovery is ACPI `_DSM`-driven when available, with DT defaults otherwise; display/D0 entry-exit notifications are wrapped as SAM requests and reused across suspend/hibernate/shutdown paths.
- Study notes: event enabling/disabling is reference-counted by `(registry,id)` key, not merely by notifier presence; observers bypass EC enable/disable. The cached `ssam_event_item` slab is a performance choice for small event payloads.

## `sources/bpf-next/drivers/platform/surface/aggregator/controller.h`
- Purpose: private structural header for the SSAM controller core.
- Important types: `ssh_seq_counter`, `ssh_rqid_counter`, notifier structures (`ssam_nf_head`, `ssam_nf`), completion/event queue structures (`ssam_event_item`, `ssam_event_queue`, `ssam_cplt`), controller state enum, capability struct, and the main `struct ssam_controller`.
- Dependencies: public SSAM controller and serial-hub headers plus local `ssh_request_layer.h`; inline helpers delegate received bytes and TX wakeups into the transport layer.
- Integration role: defines the internal controller layout shared between `controller.c`, `core.c`, and other local transport files.
- Risks/study notes: state transitions are protected by an rwsem with read-side “statelock” semantics for clients; callers need to distinguish lifetime guarantees from active-state guarantees.

## `sources/bpf-next/drivers/platform/surface/aggregator/core.c`
- Purpose: top-level `serdev` driver for the Surface Serial Hub, responsible for creating, starting, exposing, and tearing down the SSAM controller.
- Important symbols: global controller accessors (`ssam_get_controller()`, `ssam_client_link()`, `ssam_client_bind()`), `ssam_serial_hub_probe()/remove()/shutdown()`, PM callbacks, firmware-version sysfs group, and module init/exit.
- Dependencies: serdev, ACPI/OF probing, GPIO mappings, controller/bus helpers, tracepoints, and packet/event cache init functions from other local layers.
- Integration role: glue between the physical SSH transport device and the logical controller subsystem. It registers the bus, packet/event caches, the serdev driver, and on DT systems manually creates a platform hub device.
- Risks: the single static `__ssam_controller` implies one global controller instance model; PM handling currently uses display-off/display-on as a proxy for quiescing events, with comments noting missing richer display-state integration.
- Study notes: probe order is deliberate: initialize controller, open/configure serdev, start controller, issue initial EC notifications, create sysfs, set up IRQ, then publish the global controller reference. Remove reverses that order and clears the global reference first.

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_msgb.h`
- Purpose: inline message-builder helpers for encoding Surface Serial Hub wire packets.
- Important symbols: `struct msgbuf`, `msgb_init()`, `msgb_push_syn()`, `msgb_push_frame()`, `msgb_push_ack()`, `msgb_push_nak()`, and `msgb_push_cmd()`.
- Dependencies: unaligned helpers, public SSAM request definitions, serial-hub protocol constants/types, and `ssh_crc()`.
- Integration role: `controller.c` uses this path indirectly in `ssam_request_write_data()` to serialize requests with SYN, frame header, command payload, and CRCs.
- Risks/study notes: bounds checks are present for fixed-size pushes, but `msgb_push_buf()` assumes callers already guaranteed capacity; all encoding is little-endian and tightly coupled to protocol field order.
