## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto.c`
- Purpose: core ChromeOS EC protocol helper layer. It prepares request buffers, selects protocol v2 vs v3 transport paths, probes EC capabilities, converts EC status codes to Linux errno, and exposes exported helpers used by the rest of the ChromeOS EC stack.
- Important symbols: `cros_ec_map_error()` maps `EC_RES_*` to errno; `cros_ec_prepare_tx()` dispatches to `prepare_tx()` or `prepare_tx_legacy()`; `cros_ec_cmd_xfer()` is the locked front door for command submission; `cros_ec_cmd_xfer_status()` adds EC-result-to-errno conversion; `cros_ec_query_all()` probes protocol info, MKBP support, host-sleep v1, and wake masks; `cros_ec_get_next_event()` decodes MKBP/legacy event retrieval; `cros_ec_check_features()` lazily caches feature bits.
- Dependencies/configuration: relies on `struct cros_ec_device` callbacks `cmd_xfer`, `pkt_xfer`, and optional `cmd_readmem`; uses protocol structs/constants from `cros_ec_commands.h` and `cros_ec_proto.h`; emits tracepoints via `cros_ec_trace.h`.
- Integration role: this is the common ABI boundary between higher-level EC consumers and bus-specific transports (`spi`, `rpmsg`, others). Sensor, Type-C, sysfs, and feature probing all route through these helpers.
- Risks: many call sites treat a transport return of `0` as “communication succeeded but command payload absent”, which this file often upgrades to `-EPROTO`; protocol-version fallback mutates `ec_dev` state and buffer sizes dynamically; `cros_ec_rwsig_continue()` forcibly sets `proto_version = 3`; host-event wake-mask fallback encodes policy in-driver.
- Study notes: the most important flow is `cros_ec_cmd_xfer()` -> size validation -> `cros_ec_send_command()` -> optional `EC_RES_IN_PROGRESS` polling via `EC_CMD_GET_COMMS_STATUS`. Event handling is split between MKBP (`EC_CMD_GET_NEXT_EVENT`) and legacy keyboard-state reads.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test.c`
- Purpose: KUnit coverage for the protocol helper layer, especially wire formatting, protocol probing, error mapping, event retrieval, feature caching, sensor count fallback, and generic command wrappers.
- Important symbols: `struct cros_ec_proto_test_priv` carries an embedded fake `cros_ec_device`; `cros_ec_proto_test_init()` wires mock transfer callbacks; most tests use `cros_kunit_ec_xfer_mock_add*()` to script EC responses and then inspect recorded request metadata.
- Dependencies/configuration: depends on `cros_ec_proto_test_util.*`, `cros_ec.h`, and the public protocol headers; uses `DEFINE_RAW_FLEX` and fixed private buffers to avoid ad hoc allocation in many tests.
- Integration role: documents expected semantics of the exported helper API better than comments alone. The tests encode the contract around “ret == 0”, error mapping, protocol fallback, retry counts, and event/wake-mask behavior.
- Risks/gaps visible here: coverage is broad for `cros_ec_proto.c`, but it is mock-driven and focused on command semantics, not bus framing; no direct tests here for tracing, concurrency races, or transport implementations like SPI/RPMSG.
- Study notes: the `query_all_*` cases are especially valuable because they show the exact probe sequence and the difference between transport errors, EC result errors, and zero-length/invalid protocol replies.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test_util.c`
- Purpose: KUnit mock backend for EC transport and readmem operations.
- Important symbols: `cros_kunit_ec_xfer_mock()` dequeues scripted responses, copies outgoing payloads into `mock->i_data`, injects return/result/data into the caller, then moves the mock to an “out” list for later assertions; `cros_kunit_mock_reset()` reinitializes all global mock state.
- Dependencies/configuration: uses two global `list_head`s as FIFO queues; allocates response buffers with `kunit_kzalloc`; exposes separate counters for `cmd_xfer` and `pkt_xfer` wrappers.
- Integration role: enables deterministic testing of the protocol layer without real EC hardware or bus drivers, including inspection of serialized command structs and payloads.
- Risks: state is entirely global, so tests depend on `cros_kunit_mock_reset()` discipline; `cros_kunit_readmem_mock()` blindly copies `bytes` from `cros_kunit_readmem_mock_data`, so malformed test setup could hide bounds issues.
- Study notes: useful for understanding how tests distinguish transport return value (`ret`), EC command result (`result`), and returned payload (`o_data`).

## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto_test_util.h`
- Purpose: declarations for the KUnit EC mock helpers and the recorded mock object layout.
- Important symbols: `struct ec_xfer_mock` stores both captured input (`msg`, `i_data`) and scripted output (`ret`, `result`, `o_data`, `o_data_len`); exported globals control default behavior and counters.
- Dependencies/configuration: includes `cros_ec_proto.h`; the flexible `struct cros_ec_command msg` is intentionally last in `ec_xfer_mock`.
- Integration role: shared contract between the tests and the mock implementation.
- Risks: naming is slightly misleading because `msg` holds a copied request header while `i_data` carries payload separately; consumers must understand that `msg` alone does not include copied `data`.
- Study notes: read alongside `cros_ec_proto_test_util.c`; this header is small but defines the observation model used by all protocol tests.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_rpmsg.c`
- Purpose: RPMSG transport driver for ChromeOS EC, supporting packet protocol only.
- Important symbols: `struct cros_ec_rpmsg` stores the RPMSG endpoint, transfer completion, deferred host-event work, and early-event bookkeeping; `cros_ec_pkt_xfer_rpmsg()` sends prepared packets, waits up to `EC_MSG_TIMEOUT_MS`, validates result/checksum, and copies payload; `cros_ec_rpmsg_callback()` demultiplexes host-command replies vs host events using `HOST_COMMAND_MARK` / `HOST_EVENT_MARK`.
- Dependencies/configuration: plugs into the common EC core via `cros_ec_device_alloc()` and `cros_ec_register()`; depends on RPMSG endpoint APIs and the generic protocol helpers (`cros_ec_prepare_tx()`, `cros_ec_check_result()`).
- Integration role: bus binding for ECs reachable over RPMSG, with deferred event delivery into the core IRQ-thread path via `cros_ec_irq_thread()`.
- Risks: legacy `cmd_xfer` is hard-disabled with `-EINVAL`; timeout is converted to `-EIO`; callback truncates overlong inbound frames to `din_size`; host events arriving before probe completion are reduced to a single pending boolean, not a counted queue.
- Study notes: probe sequence is minimal: allocate EC device, create endpoint, register EC, then replay one pending host event if needed.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_sensorhub.c`
- Purpose: platform driver that discovers motion sensors behind the EC and registers child platform devices for them.
- Important symbols: `cros_ec_sensorhub_register()` loops over sensor indices using `MOTIONSENSE_CMD_INFO`, retries `-EBUSY` up to `CROS_EC_CMD_INFO_RETRIES`, maps EC motion-sense types to child names, and sets `ec->has_kb_wake_angle` when at least two accelerometers exist; `cros_ec_sensorhub_probe()` chooses modern feature-based enumeration vs legacy fixed two-accelerometer mode.
- Dependencies/configuration: depends on motion-sense commands/features, `cros_ec_check_features()`, `cros_ec_get_sensor_count()`, and optional FIFO/ring support from `cros_ec_sensorhub_ring.*`.
- Integration role: bridge from the EC core into per-sensor platform devices like `cros-ec-accel`, `cros-ec-gyro`, or legacy accelerometer children.
- Risks: unknown sensor types are skipped with warning; modern path continues after per-sensor info failures instead of failing the whole probe; legacy mode hardcodes two sensors if the EC exposes LPC presence bits but not motion-sense feature flags.
- Study notes: the probe path makes feature detection central. FIFO support is optional and, when enabled, the sensorhub registers the ring notifier before returning.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_sensorhub_ring.c`
- Purpose: EC sensor FIFO consumer and timestamp-reconstruction engine for motion-sense data.
- Important symbols: `cros_ec_sensorhub_ring_fifo_enable()` toggles FIFO interrupt generation; `cros_ec_sensor_ring_median()` is an in-place quickselect median helper; `cros_ec_sensor_ring_ts_filter_update()` and `cros_ec_sensor_ring_ts_filter()` implement the “tight timestamps” EC-to-AP timebase filter; `cros_ec_sensor_ring_process_event()` decodes timestamp/ODR/flush/sample entries; `cros_ec_sensor_ring_spread_add()` and `_legacy()` interpolate batched samples; `cros_ec_sensorhub_ring_handler()` performs FIFO_INFO/FIFO_READ loops and dispatches samples to registered callbacks.
- Dependencies/configuration: depends on motion-sense FIFO commands, tracepoints from `cros_ec_sensorhub_trace.h`, notifier registration on `ec_dev->event_notifier`, and callback registration by child sensor drivers.
- Integration role: converts raw EC FIFO events into per-sensor IIO-style sample callbacks with corrected timestamps, batching interpolation, lost-sample reporting, and overflow handling.
- Risks: timestamp logic is complex and stateful; median helper mutates its input buffer by design; future timestamps are shaved back to `now` with only ratelimited warnings; tight-timestamp spreading assumes batches for one sensor are not split by same-sensor partitions around other data.
- Study notes: the key design split is `tight_timestamps` vs legacy mode. In tight mode the code reconstructs AP-time timestamps from EC IRQ/sample clocks; otherwise it uses simpler IRQ-relative arithmetic and post-batch spreading.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_sensorhub_trace.h`
- Purpose: tracepoint definitions for sensorhub timestamp/filter diagnostics.
- Important symbols: `cros_ec_sensorhub_timestamp`, `cros_ec_sensorhub_data`, and `cros_ec_sensorhub_filter` record EC sample/fifo timestamps, AP timestamps, deltas to current time, filter slope/intercept, and history size.
- Dependencies/configuration: standard tracepoint header pattern with `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE cros_ec_sensorhub_trace`; consumes `struct cros_ec_sensors_ts_filter_state`.
- Integration role: observability layer for the timestamp filter and FIFO processing path in `cros_ec_sensorhub_ring.c`.
- Risks: no functional behavior, but trace output volume could be high on busy sensor systems if enabled.
- Study notes: these events are tailored to the timestamp filter math; `delta` is especially useful to inspect samples landing in the future or too far in the past.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_spi.c`
- Purpose: SPI transport driver for ChromeOS EC, supporting both legacy command framing and packet protocol, with timing-sensitive high-priority execution.
- Important symbols: `cros_ec_spi_receive_packet()`/`cros_ec_spi_receive_response()` scan for `EC_SPI_FRAME_START` after preamble bytes; `do_cros_ec_pkt_xfer_spi()` and `do_cros_ec_cmd_xfer_spi()` perform bus-locked transfers, verify markers/checksums, and parse response formats; `cros_ec_xfer_high_pri()` runs transfers in a FIFO-scheduled kthread worker to reduce scheduling latency; DT properties `google,cros-ec-spi-pre-delay` and `google,cros-ec-spi-msg-delay` tune CS timing.
- Dependencies/configuration: relies on `spi_sync_locked`, manual bus locking, EC SPI framing constants, and the generic protocol helper `cros_ec_prepare_tx()`. `spi->rt = true` and `sched_set_fifo()` show strong real-time bias.
- Integration role: primary physical transport for SPI-connected ECs, registering a `cros_ec_device` with bus-specific `cmd_xfer`/`pkt_xfer`.
- Risks: transport correctness depends on tight timing and marker scanning; several receive paths duplicate logic for legacy vs packet formats; invalid RX marker bytes cause `-EAGAIN` retries at upper layers; buffer limits and chunking assume max 256-byte SPI FIFO segments.
- Study notes: `terminate_request()` is important because CS deassert timing is treated as part of the protocol. The split between legacy `response[0]/[1]/checksum` parsing and packet `ec_host_response` parsing mirrors the dual-protocol support in `cros_ec_proto.c`.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_sysfs.c`
- Purpose: exports selected EC management and inspection functions through sysfs attributes.
- Important symbols: `reboot_show/store`, `version_show`, `flashinfo_show`, `kb_wake_angle_show/store`, `usbpdmuxinfo_show`, and `ap_mode_entry_show`; `cros_ec_ctrl_visible()` hides attributes based on runtime EC capability and platform identity.
- Dependencies/configuration: uses `struct cros_ec_dev` from parent platform data; command traffic goes through `cros_ec_cmd_xfer_status()` or `cros_ec_cmd()`; visibility of USB-PD-related attributes is gated on `ec_platform->ec_name == CROS_EC_DEV_NAME`.
- Integration role: user-facing control surface layered on top of the EC protocol helpers, attached as a sysfs group to `ec_dev->class_dev.kobj`.
- Risks: `reboot_store()` tokenizes loosely and accepts multiple words, with the last non-flag command winning; many show functions degrade partial failures into mixed success/error text instead of a single errno; `usbpdmuxinfo_show()` returns `-EIO` if all per-port queries fail.
- Study notes: `kb_wake_angle` exists only when sensor discovery set `has_kb_wake_angle`. The file demonstrates how higher-level consumers build small request structs directly on top of `cros_ec_cmd()` helpers.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_trace.c`
- Purpose: defines the symbolic tables used by EC tracepoints.
- Important symbols: `EC_CMDS` is a large macro-generated map from numeric `EC_CMD_*` constants to strings; `EC_RESULT` does the same for `EC_RES_*`; `CREATE_TRACE_POINTS` plus inclusion of `cros_ec_trace.h` instantiates the trace events.
- Dependencies/configuration: depends on the command/result enums from `cros_ec_commands.h`; the comment shows the script used to regenerate the command list.
- Integration role: companion implementation unit for `cros_ec_trace.h`, enabling request start/done tracepoints emitted by the protocol core.
- Risks: the macro list must stay synchronized with header constants manually/scriptedly; missing entries would only affect symbolic trace readability.
- Study notes: no logic here beyond tracepoint instantiation. This file is useful mainly as the symbol dictionary for trace output.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_trace.h`
- Purpose: tracepoint declarations for EC request lifecycle.
- Important symbols: `TRACE_EVENT(cros_ec_request_start)` records version, passthrough offset, command, and I/O sizes; `TRACE_EVENT(cros_ec_request_done)` adds EC result and transport return value.
- Dependencies/configuration: uses symbolic printers `EC_CMDS` and `EC_RESULT` supplied by `cros_ec_trace.c`; computes “offset” and base command by dividing/modding with `EC_CMD_PASSTHRU_OFFSET(CROS_EC_DEV_PD_INDEX)`.
- Integration role: observability for all callers using `cros_ec_xfer_command()` in the protocol core.
- Risks: the `TP_printk` format for `retval` uses `%u` even though the stored field type is `int`, so negative errno values will print awkwardly as unsigned.
- Study notes: the split between raw passthrough offset and base command is useful when debugging PD passthrough traffic.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_typec.c`
- Purpose: Type-C/USB-PD control driver layered on top of the EC, integrating Linux Type-C, mux, retimer, partner, cable, and altmode frameworks.
- Important symbols: `cros_typec_get_cmd_version()` probes `EC_CMD_USB_PD_CONTROL` version; `cros_typec_init_ports()` parses child fwnodes and registers Type-C ports; `cros_typec_port_update()` reads PD control state then updates mux/orientation/roles/partner lifecycle; `cros_typec_handle_status()` consumes `EC_CMD_TYPEC_STATUS` events including SOP/SOP' discovery, hard reset, VDM reply, and attention; `cros_typec_enable_dp()`, `_enable_tbt()`, and `_enable_usb4()` translate EC mux/PD state into Type-C framework state.
- Dependencies/configuration: heavy dependencies on the Type-C core, mux/retimer/role-switch handles, USB PD identity/capability helpers, ChromeOS EC feature bits, and auxiliary headers `cros_typec_vdm.h` / `cros_typec_altmode.h`.
- Integration role: converts EC-managed PD state into Linux’s structured Type-C model, including partner/cable registration, altmode registration, and role-swap operations routed back through EC commands.
- Risks: large state machine spread across EC status queries, mux-info reads, and discovery handling; some operations depend on minimum `pd_ctrl_ver`; altmode/cable VDO synthesis is partly heuristic because it reconstructs data from EC responses rather than receiving framework-native objects directly; partner/cable cleanup must stay balanced across disconnect/hard-reset paths.
- Study notes: understand three layers separately: port enumeration from firmware nodes, steady-state port updates from `EC_CMD_USB_PD_CONTROL`, and asynchronous discovery/event handling from `EC_CMD_TYPEC_STATUS`. `needs_mux_ack` adds an EC-specific acknowledgement path after mux configuration.

## `sources/bpf-next/drivers/platform/chrome/cros_ec_typec.h`
- Purpose: shared internal data structures for the Type-C driver.
- Important symbols: altmode enum `CROS_EC_ALTMODE_*`; `struct cros_typec_data` as controller-wide state with `ports[]`, notifier, work item, command-version/features; `struct cros_typec_port` as per-port state containing framework handles, mux state, PD identities, discovery buffers, altmode lists, and PDO capability objects.
- Dependencies/configuration: depends on Linux Type-C, USB PD, role-switch, mux, retimer, notifier, and EC protocol headers.
- Integration role: state contract used throughout `cros_ec_typec.c` and likely by related helper modules for altmodes/VDMs.
- Risks: arrays and flags assume `EC_USB_PD_MAX_PORTS` bounds and consistent `port_num` indexing; multiple nullable subobjects require disciplined teardown ordering.
- Study notes: this header makes the driver architecture clear: one controller object, many port objects, plus separate lists for partner altmodes and cable-plug altmodes.
