## `sources/bpf-next/drivers/staging/greybus/camera.c`
- Purpose: Greybus camera management/data driver. It binds a bundle with exactly two CPorts, negotiates stream configuration, manages a separate offloaded data connection for CSI-2 transport, exposes a host-facing `gb_camera_module`, and provides debugfs hooks for manual protocol testing.
- Important symbols: `struct gb_camera` is the core state holder; `gb_fmt_info[]` maps Greybus pixel formats to V4L2 media bus codes and bits-per-pixel; `gb_camera_operation_sync_flags()` is the custom short-response request wrapper; `gb_camera_configure_streams()` drives configure/unconfigure and PM lifetime; `gb_camera_setup_data_connection()` creates the CDSI1 data path and programs APB CSI TX.
- Configuration/protocol details: stream config responses are validated by `gb_camera_configure_streams_validate_response()` for padding and stream count; packet size is recomputed in `gb_camera_get_max_pkt_size()` and must match firmware-reported `max_pkt_size` for packed formats; CSI setup hardcodes 4 data lanes and derives clock from `resp->data_rate` plus a fixed margin.
- Dependencies/integration: depends on Greybus core ops/connections/runtime PM/SVC power-mode helpers, V4L2 media bus enums, AP bridge CSI control (`gb_hd_output()` with `GB_APB_REQUEST_CSI_TX_CONTROL`), and the external host camera registration API declared in `gb-camera.h`.
- Risks: format mapping fallback helpers `gb_camera_mbus_to_gb()` / `gb_camera_gb_to_mbus()` silently fall back to the first table entry on unknown formats; APB/CDSI assumptions are ES2-specific and hardcoded; teardown during error paths is subtle because PM refs are intentionally held across configured state; metadata unsolicited events are only logged, not surfaced upward.
- Study notes: the debugfs parsers (`configure_streams`, `capture`, `flush`) are useful for understanding wire format expectations; suspend/resume simply disable/re-enable connections and assume higher-level state remains valid.

## `sources/bpf-next/drivers/staging/greybus/firmware.h`
- Purpose: internal header for Greybus firmware-management, firmware-download, and CAP/authentication support.
- Important symbols/configuration: `FW_NAME_PREFIX` and `FW_NAME_SIZE` define firmware filename construction limits; declarations split initialization and connection lifecycle by subprotocol (`fw_mgmt_*`, `gb_fw_download_*`, `cap_*`).
- Dependencies/integration: includes `<linux/greybus.h>` and is shared by `fw-core.c`, `fw-download.c`, and `fw-management.c`.
- Risks: `FW_NAME_SIZE` is manually derived from the formatted firmware filename layout, so any naming format change must keep this constant in sync.
- Study notes: this header is the coordination point showing that the firmware bundle driver is a multiprotocol container, not a single-protocol endpoint.

## `sources/bpf-next/drivers/staging/greybus/fw-core.c`
- Purpose: Greybus firmware bundle driver that discovers management, download, SPI, and authentication CPorts inside one firmware-management bundle and initializes the corresponding protocol helpers.
- Important symbols: `struct gb_fw_core` stores up to four connections; `to_fw_mgmt_connection()` exposes the management connection to other code; `gb_fw_spi_connection_init()` bridges Greybus SPI into `spilib`.
- Configuration/integration role: probe parses all bundle CPorts, enforces uniqueness per protocol, requires management CPort, then initializes optional download/SPI/CAP pieces before mandatory management init; partial failures on optional connections disable only that feature.
- Dependencies: Greybus bundle/connection APIs, firmware/CAP helper entrypoints from `firmware.h`, and `gb_spilib_master_init()` from `spilib.h`.
- Risks: optional connection creation failures are logged but not fatal, so deployed capability may differ from hardware descriptor intent; management init failure tears everything down; runtime PM contains a quirk-based workaround for interfaces lacking S2 loader PM support.
- Study notes: good file to read first for firmware stack topology because it shows ownership boundaries and lifecycle ordering across subdrivers.

## `sources/bpf-next/drivers/staging/greybus/fw-download.c`
- Purpose: serves firmware blobs to a Greybus module over the firmware-download protocol using host-side firmware files requested from Linux firmware infrastructure.
- Important symbols: `struct fw_request` tracks one pending firmware session, timeout work, kref, and allocated `firmware_id`; `struct fw_download` owns the request list, `ida`, mutex, and connection; protocol handlers are `fw_download_find_firmware()`, `fw_download_fetch_firmware()`, and `fw_download_release_firmware()`.
- Configuration/protocol details: firmware names are built from interface/manufacturer/product IDs plus a module-provided tag; IDs are allocated from `1..255`; timeout policy uses `MIN_FETCH_SIZE` and `NEXT_REQ_TIMEOUT_J` to derive a total release deadline and a 1-second per-request watchdog.
- Dependencies/integration: uses Linux `request_firmware()` / `release_firmware()`, delayed work, `ida`, and Greybus operation request/response allocation. Initialized from `fw-core.c` via `gb_fw_download_connection_init()`.
- Risks: timed-out requests permanently consume their firmware ID to avoid stale-module confusion, which can exhaust the 8-bit namespace after enough failures; concurrency relies on list mutex + kref discipline and delayed-work cancellation being correct; a misbehaving module can cause repeated timeout churn.
- Study notes: this file has a careful lifetime model. Follow `find_firmware()` -> `get_fw_req()` / `free_firmware()` -> `fw_req_release()` to understand why request objects can survive past list removal.

## `sources/bpf-next/drivers/staging/greybus/fw-management.c`
- Purpose: userspace-facing firmware-management protocol driver. It exposes one character device per interface and translates ioctls into Greybus management operations and mode-switch requests.
- Important symbols: `struct fw_mgmt` holds connection state, request ID allocator, completion, char-device metadata, disable flag, and state for interface/backend firmware transactions; `fw_mgmt_ioctl()` is the main command dispatcher.
- Configuration/protocol details: default timeout is `FW_MGMT_TIMEOUT_MS` and can be changed with `FW_MGMT_IOC_SET_TIMEOUT_MS`; request IDs are `1..255`; supported ioctls cover interface version, backend version, load+validate, backend update, timeout set, and mode switch.
- Dependencies/integration: relies on `greybus_firmware.h` userspace ABI structs/macros, Greybus sync ops, unsolicited request handlers `GB_FW_MGMT_TYPE_LOADED_FW` and `GB_FW_MGMT_TYPE_BACKEND_FW_UPDATED`, runtime PM, char-device/class registration, and global `fw_mgmt_list` lookup by `cdev`.
- Risks: completions are reused for multiple ioctls, so serialization via `fw_mgmt->mutex` is essential; after timeout the request ID is not explicitly reclaimed in the timeout path shown here, so behavior depends on later unsolicited completion or teardown; mode-switch permanently blocks future ioctls once started.
- Study notes: this is the control-plane ABI file. Compare `greybus_firmware.h` status constants to internal protocol statuses here; they are related but not named identically.

## `sources/bpf-next/drivers/staging/greybus/gb-camera.h`
- Purpose: public internal interface between the Greybus camera transport driver and a host-side camera consumer.
- Important symbols: `struct gb_camera_stream`, `struct gb_camera_csi_params`, `struct gb_camera_ops`, and `struct gb_camera_module`; `gb_camera_call()` wraps optional callback dispatch with `-ENODEV` / `-ENOIOCTLCMD` fallbacks.
- Configuration: flags are split into caller input (`GB_CAMERA_IN_FLAG_TEST`) and output (`GB_CAMERA_OUT_FLAG_ADJUSTED`).
- Dependencies/integration: imports V4L2 media bus pixel-code types and declares registration APIs `gb_camera_register()` / `gb_camera_unregister()` implemented elsewhere.
- Risks: callback contract assumes host and transport share exact understanding of stream semantics, especially `dt[]`, `vc`, and `max_size`; unknown callback absence yields `-ENOIOCTLCMD`, which callers must handle distinctly from transport failure.
- Study notes: the comments are strong protocol documentation; this header is the semantic contract that `camera.c` adapts to/from Greybus wire messages.

## `sources/bpf-next/drivers/staging/greybus/gbphy.c`
- Purpose: implements the Greybus bridged-PHY bus. It turns each CPort in a bridged-phy bundle into a child `gbphy_device` so protocol-specific bridge drivers can bind like normal Linux bus drivers.
- Important symbols: `struct gbphy_host` tracks all child devices for a bundle; `gbphy_bus_type` defines match/probe/remove/uevent; `gb_gbphy_register_driver()` / `gb_gbphy_deregister_driver()` export the registration API for gbphy drivers.
- Configuration/integration role: each child device exposes `protocol_id` sysfs and rich uevent metadata (`BUS`, `MODULE`, `INTERFACE`, `GREYBUS_ID`, `BUNDLE_CLASS`, `PROTOCOL_ID`), enabling userspace/hotplug decisions.
- Dependencies: Greybus bundle descriptors, Linux device model, runtime PM on parent bundle and child gbphy devices, `ida` for stable child IDs.
- Risks: one child is created per CPort regardless of whether any gbphy driver exists; parent PM and child PM must stay consistent; probe/remove expect gbphy client drivers to follow runtime-PM conventions documented in comments.
- Study notes: this file is the key architectural bridge for GPIO/I2C/PWM and similar protocol drivers in this directory.

## `sources/bpf-next/drivers/staging/greybus/gbphy.h`
- Purpose: type definitions and helper API for gbphy bus devices/drivers.
- Important symbols: `struct gbphy_device`, `struct gbphy_device_id`, `struct gbphy_driver`, registration macros `module_gbphy_driver`, `gb_gbphy_register`, and runtime-PM helper inlines.
- Dependencies/integration: wraps generic Linux `device_driver` with Greybus-specific match key `protocol_id`; runtime PM helpers delegate to `pm_runtime_*`.
- Risks: `gbphy_runtime_get_sync()` converts PM errors into logged failures plus `pm_runtime_put_noidle()`, so callers should not double-compensate.
- Study notes: the header explains expected probe contract for gbphy client drivers better than the implementations do.

## `sources/bpf-next/drivers/staging/greybus/gpio.c`
- Purpose: GPIO bridge driver over gbphy, exposing Greybus GPIO lines as a Linux `gpio_chip` plus IRQ domain/chip.
- Important symbols: `struct gb_gpio_controller` owns connection, per-line cache, `gpio_chip`, `irq_chip`, and irq lock; per-line state is in `struct gb_gpio_line`; `gb_gpio_request_handler()` converts Greybus IRQ events into Linux IRQ dispatch.
- Configuration/protocol details: line count is queried dynamically; GPIOs are activated per request and deactivated per free; IRQ type/mask changes are staged in software (`*_pending`) and flushed in `gb_gpio_irq_bus_sync_unlock()`.
- Dependencies/integration: built on gbphy, Greybus GPIO protocol operations, Linux GPIO subsystem, IRQ domain helpers, and gbphy runtime PM.
- Risks: unsolicited IRQ validation checks `event->which > ggc->line_max`, which is correct only because lines are indexed `0..line_max`; activation holds runtime PM until deactivation, so leaked GPIO requests pin power; type/mask operations log failures but still clear pending flags, so software state can diverge from hardware.
- Study notes: the two-phase connection enable (`enable_tx` before setup, full `enable` before registration) is a repeated Greybus pattern for drivers that must avoid incoming events during partial initialization.

## `sources/bpf-next/drivers/staging/greybus/greybus_authentication.h`
- Purpose: userspace ABI header for Greybus component authentication (CAP) character-device ioctls.
- Important symbols/configuration: maximum payload sizes (`CAP_CERTIFICATE_MAX_SIZE`, `CAP_SIGNATURE_MAX_SIZE`), certificate/authentication class constants, result codes, packed ioctl structs, and ioctl numbers under `CAP_IOCTL_BASE`.
- Dependencies/integration: pure ABI header using `<linux/ioctl.h>` and `<linux/types.h>`; consumed by userspace and CAP driver code not shown here.
- Risks: fixed-size embedded buffers make ABI simple but expensive; userspace must inspect `result_code` and returned lengths instead of assuming buffers are fully populated.
- Study notes: this file documents external ABI, not internal protocol plumbing.

## `sources/bpf-next/drivers/staging/greybus/greybus_firmware.h`
- Purpose: userspace ABI header for Greybus firmware-management ioctls.
- Important symbols/configuration: tag length `GB_FIRMWARE_U_TAG_MAX_SIZE`, user-visible load/status enums, packed ioctl payload structs, and ioctl numbers under `FW_MGMT_IOCTL_BASE`.
- Dependencies/integration: paired with `fw-management.c`, which translates these ioctls into Greybus firmware-management operations.
- Risks: user-visible status enums are separate from internal/protocol status names; callers must not mix `GB_FW_U_*` constants with internal `GB_FW_*` values from Greybus protocol headers.
- Study notes: this header is the stable contract for userspace tools performing firmware queries, downloads, validation, and mode switching.

## `sources/bpf-next/drivers/staging/greybus/hid.c`
- Purpose: Greybus HID transport driver integrating a Greybus HID bundle with Linux HID core.
- Important symbols: `struct gb_hid` stores connection, `hid_device`, descriptor response, state flags, and I/O buffer; transport ops include `gb_hid_get_desc()`, `gb_hid_get_report_desc()`, `gb_hid_get_report()`, `gb_hid_set_report()`, and unsolicited input handling in `gb_hid_request_handler()`.
- Configuration/integration role: implements a `hid_ll_driver` with parse/start/stop/open/close/power/raw_request callbacks; during init it fetches Greybus HID descriptor and populates Linux HID metadata.
- Dependencies: Greybus HID protocol types, HID core (`hid_parse_report`, `hid_add_device`, `hid_input_report`), and runtime PM on the Greybus bundle.
- Risks: `__gb_hid_output_raw_report()` computes a transfer result but returns `0` unconditionally, which hides short/failed write semantics from callers; unsolicited event handler trusts payload as report bytes and only gates delivery on `GB_HID_STARTED`; bus type remains commented out.
- Study notes: the file demonstrates a fairly direct HID-transport shim with minimal policy. Raw-request semantics are the main place worth auditing closely.

## `sources/bpf-next/drivers/staging/greybus/i2c.c`
- Purpose: I2C adapter bridge that exposes a Greybus I2C CPort as a Linux `i2c_adapter`.
- Important symbols: `struct gb_i2c_device`, cached functionality bits, `gb_i2c_operation_create()` for packing a multi-message transfer request, and `gb_i2c_transfer_operation()` for synchronous execution/response decoding.
- Configuration/protocol details: Greybus and Linux functionality/flag bitmaps currently map identically; all read payload bytes are packed contiguously in the response and unpacked into `I2C_M_RD` messages in order.
- Dependencies/integration: gbphy transport, Linux I2C core, Greybus I2C protocol ops, runtime PM via gbphy.
- Risks: assumes protocol and Linux flags remain bit-compatible; transfer size calculations use 32-bit accumulation and `u16` op count, so extremely large message arrays are explicitly rejected but aggregate data-size overflow is still a conceptual audit point; expected transfer errors `-EAGAIN` and `-ENODEV` are intentionally not logged.
- Study notes: `gb_i2c_operation_create()` is the essential wire-format encoder; read it when tracing Greybus I2C packet layout.

## `sources/bpf-next/drivers/staging/greybus/light.c`
- Purpose: Greybus lights driver exposing light channels as LED, flash LED, and optionally V4L2 flash subdevices.
- Important symbols: `struct gb_lights` -> `struct gb_light` -> `struct gb_channel` hierarchy; configuration fetch paths `gb_lights_get_count()`, `gb_lights_light_config()`, `gb_lights_channel_config()`; brightness/color/fade/flash control functions; event handler `gb_lights_request_handler()` supports dynamic reconfiguration.
- Configuration/protocol details: channels may advertise flags for multicolor, fading, blink, flash/torch/indicator modes; sysfs attribute groups are assembled per-channel; flash-capable channels pull extra intensity/timeout constraints and can be registered with both LED flash class and V4L2 flash APIs.
- Dependencies/integration: Greybus lights protocol, Linux LED core, flash LED class, optional V4L2 flash helper, runtime PM on bundle.
- Risks: channel naming and ownership are complex, especially torch attachment where two logical channels can share one `led_classdev`; partial registration failures can leave some channels configured but not registered until cleanup; many operations guard with `channel->releasing`, indicating disconnect races were an active concern.
- Study notes: the file mixes configuration discovery, Linux class registration, and live protocol control. Reading it in that order helps: discover -> register -> runtime ops -> event-driven reconfigure.

## `sources/bpf-next/drivers/staging/greybus/log.c`
- Purpose: Greybus log sink that accepts unsolicited log messages from a module and prints them with `dev_dbg()`.
- Important symbols: `struct gb_log`, `gb_log_request_handler()`, and the simple one-CPort probe/disconnect path.
- Configuration/protocol details: only `GB_LOG_TYPE_SEND_LOG` is supported; payload size and embedded `len` must match; messages are forcibly NUL-terminated in place before logging and are rejected above `GB_LOG_MAX_LEN`.
- Dependencies/integration: Greybus core and kernel logging only.
- Risks: logs are intentionally emitted at dynamic-debug level to reduce DoS potential, but a chatty device can still consume CPU/buffer space if debug is enabled; handler mutates request payload to terminate the string.
- Study notes: this is a very small protocol adapter and a good reference for minimal unsolicited-request Greybus drivers.

## `sources/bpf-next/drivers/staging/greybus/loopback.c`
- Purpose: loopback test/benchmark driver for Greybus loopback modules. It exposes sysfs/debugfs controls, runs synchronous or asynchronous ping/transfer/sink tests, and collects latency/throughput stats.
- Important symbols: `struct gb_loopback` holds connection, worker thread, kfifo for raw latencies, stats, and tunables; `gb_loopback_fn()` is the load-generation thread; `gb_loopback_operation_sync()` and `gb_loopback_async_operation()` abstract request submission; `gb_loopback_request_handler()` implements module-side echo behavior.
- Configuration: sysfs attributes control `type`, `size`, `us_wait`, `iteration_max`, `async`, `timeout`, and `outstanding_operations_max`; debugfs exposes per-request raw latencies; `kfifo_depth` is a module parameter.
- Dependencies/integration: Greybus core including latency-tag support, device/class registration, debugfs, kthreads, waitqueues, kfifo, runtime PM.
- Risks: many moving pieces interact: async completion accounting, timeout handling, PM lifetime, and stats windows; comment/API mismatches exist in macro remnants (`gb_loopback_check_attr(gb, bundle)` vs actual signature); throughput/request-rate metrics are windowed and reset-dependent, so interpretation requires care.
- Study notes: this file is both a functional driver and a benchmarking harness. Focus on `gb_loopback_check_attr()` and `gb_loopback_fn()` to understand how user-written sysfs values trigger test execution.

## `sources/bpf-next/drivers/staging/greybus/power_supply.c`
- Purpose: maps Greybus power-supply protocol instances to Linux `power_supply` devices, with cached property polling and event-driven refresh.
- Important symbols: `struct gb_power_supplies` owns the connection and supply array; `struct gb_power_supply` tracks one supply’s description, dynamic property descriptors, poll work, cache timing, PM state, and registration; `get_psp_from_gb_prop()` maps Greybus property IDs to Linux power-supply enums.
- Configuration/protocol details: cache lifetime is controlled by module-global `cache_time`; periodic refresh backs off exponentially between `update_interval_init` and `update_interval_max`; string properties are fetched once from description and appended separately to `props_raw`.
- Dependencies/integration: Greybus power-supply protocol, Linux power-supply core, delayed work, runtime PM.
- Risks: property-map maintenance is brittle because it mirrors a large enum surface manually; unsupported properties are silently dropped with a warning; `get_property()` ignores the return value of `gb_power_supply_status_get()` and then returns cached data path status, so stale/failing updates may be masked; charging-state PM pinning in `gb_power_supply_state_change()` adds extra lifetime complexity.
- Study notes: this driver is split cleanly into discovery (`description_get`, `prop_descriptors_get`), cached reads, writable-property updates, and event/poll refresh. The property mapping table is the core artifact to audit.

## `sources/bpf-next/drivers/staging/greybus/pwm.c`
- Purpose: PWM bridge driver exposing Greybus PWM channels as a Linux `pwm_chip`.
- Important symbols: `struct gb_pwm_chip`, Greybus operation helpers for activate/deactivate/config/polarity/enable/disable, `gb_pwm_get_npwm()`, and `gb_pwm_apply()` implementing modern atomic PWM state application.
- Configuration/protocol details: the protocol returns the highest valid PWM index, so `gb_pwm_get_npwm()` adds one; `gb_pwm_apply()` clamps 64-bit Linux period/duty values to 32-bit Greybus fields and disables the PWM before polarity changes when necessary.
- Dependencies/integration: gbphy runtime PM, Greybus PWM protocol, Linux PWM framework.
- Risks: PM reference lifetime is intentionally tied to enable/disable, so mismatched sequencing could leak or prematurely drop runtime PM; errors from disable during polarity transitions are ignored in some paths; 64-bit truncation to `U32_MAX` may materially change waveform requests without surfacing that fact to callers.
- Study notes: concise example of adapting modern `pwm_ops.apply` semantics onto a simpler remote protocol.

## `sources/bpf-next/drivers/staging/greybus/raw.c`
- Purpose: raw byte-stream/message Greybus driver exposing a character device per bundle for userspace send/receive of Greybus raw protocol packets.
- Important symbols: `struct gb_raw` holds connection, pending received-message list, disconnect synchronization, cdev, and embedded device; `struct raw_data` stores one queued received message; `receive_data()` enqueues inbound packets; `raw_read()` / `raw_write()` implement one-message-per-read/write semantics.
- Configuration/protocol details: messages are capped at `MAX_PACKET_SIZE`, queued receive data is capped at `MAX_DATA_SIZE`, and minors are allocated from `0..255`; probe registers both cdev and device via `cdev_device_add()`.
- Dependencies/integration: Greybus raw protocol, Linux character-device core, `ida`, list/mutex/rwsem primitives.
- Risks: reads are non-blocking in the sense that empty queue returns `0` immediately rather than waiting; receive overflow causes packet drops with logging but no backpressure; disconnect safety relies on `disconnect_lock` for writes only, while queued read-side data remains accessible until cleanup.
- Study notes: the driver is message-oriented, not stream-oriented. Its semantics are easiest to understand if you treat each write as one Greybus SEND op and each read as dequeueing exactly one unsolicited packet.
