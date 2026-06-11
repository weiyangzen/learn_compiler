## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-core.c`
- Purpose: core HID-over-I2C transport/PM driver. It owns descriptor fetch, HID ll_driver hooks, raw report transfer, IRQ input path, suspend/resume, and optional DRM panel-follower power sequencing.
- Important symbols: `struct i2c_hid_desc` mirrors the 30-byte HID-over-I2C descriptor; `struct i2c_hid` is the runtime state; quirk bits like `I2C_HID_QUIRK_RESET_ON_RESUME`, `...BAD_INPUT_SIZE`, `...DELAY_WAKEUP_AFTER_RESUME` steer vendor-specific behavior.
- Data path: `i2c_hid_xfer()` wraps `i2c_transfer()`, `i2c_hid_get_report()` / `i2c_hid_set_or_send_report()` build command/register payloads, `i2c_hid_get_input()` reads IRQ-driven input and forwards it via `hid_input_report()`.
- Integration role: exports `i2c_hid_core_probe/remove/shutdown` and `i2c_hid_core_pm`; OF/vendor frontends provide `struct i2chid_ops` power hooks and HID descriptor address, then reuse this core.
- Dependencies: Linux HID core, I2C, PM, IRQ, DMI override helpers from `i2c-hid.h`, and DRM panel follower APIs.
- Risks: concurrency is subtle around `cmd_lock`, `reset_lock`, IRQ enable/disable, and reset completion via `wait_event_timeout`; panel-follower path uses explicit memory barriers and asynchronous work, so ordering bugs would be hard to diagnose.
- Study notes: trace probe flow as `i2c_hid_core_probe()` -> `__i2c_hid_core_probe()` -> `hid_add_device()` -> ll_driver callbacks; the quirk table and reset/power interactions explain most device-specific branches.

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-dmi-quirks.c`
- Purpose: supplies platform-specific descriptor overrides and extra HID quirks when firmware/DMI data is broken.
- Important symbols: `struct i2c_hid_desc_override`; large static `sipodev_desc` contains both a synthetic I2C HID descriptor and a full report descriptor blob for `SYNA3602:00`.
- Integration role: `i2c_hid_core.c` calls `i2c_hid_get_dmi_i2c_hid_desc_override()`, `i2c_hid_get_dmi_hid_report_desc_override()`, and `i2c_hid_get_dmi_quirks()` during probe/parse.
- Dependencies: DMI matching, HID IDs/quirks, shared `struct i2c_hid_desc` declaration from `i2c-hid.h`.
- Risks: matching is global DMI-first, then filtered by `i2c_name`; if naming changes, the override silently stops applying. The hardcoded descriptor blobs are opaque and costly to validate or update.
- Study notes: separate the two tables mentally: one replaces broken descriptors on specific laptops, the other adds system-specific HID quirks for otherwise normal devices.

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of-elan.c`
- Purpose: OF/DT frontend for Elan/Focaltech/Ilitek/Parade HID-over-I2C touch devices with custom GPIO/regulator sequencing.
- Important symbols: `struct elan_i2c_hid_chip_data` encodes per-compatible timing, HID descriptor address, main supply name, and `power_after_backlight`; `struct i2c_hid_of_elan` holds regulators/GPIO state plus `i2chid_ops`.
- Integration role: probe acquires `reset` GPIO and supplies, loads match data, derives optional `HID_QUIRK_POWER_ON_AFTER_BACKLIGHT`, then delegates to `i2c_hid_core_probe()`.
- Dependencies: regulator, GPIO descriptor, OF match data, core `i2c_hid_core_pm` and exported core probe/remove/shutdown.
- Risks: error unwinding is tied to `no-reset-on-power-off`; the panel-follower/power-after-backlight mode assumes panel rails are already managed elsewhere for some compatibles.
- Study notes: compare the chip-data table entries to see how the same core is reused across vendors by only swapping power timings and supply topology.

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of-goodix.c`
- Purpose: OF/DT frontend for Goodix HID-over-I2C touchscreens with simpler timing data than the Elan variant.
- Important symbols: `struct goodix_i2c_hid_timing_data`; `no_reset_during_suspend` DT property changes whether reset is asserted during power-down.
- Integration role: probe wires `power_up`/`power_down` hooks, grabs `vdd`, `mainboard-vddio`, and reset GPIO, then calls `i2c_hid_core_probe(client, ..., 0x0001, 0)`.
- Dependencies: regulator/GPIO/OF infrastructure and the generic core PM ops.
- Risks: if `no-reset-during-suspend` is wrong for the board, resume behavior changes materially; supply name `mainboard-vddio` is board-specific and must match DT exactly.
- Study notes: the main distinction from `i2c-hid-of-elan.c` is that vendor quirks mostly live in the core quirk table, while this file focuses on power rail timing.

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid-of.c`
- Purpose: generic Open Firmware / device-property HID-over-I2C frontend.
- Important symbols: `struct i2c_hid_of` stores client, optional reset GPIO, bulk supplies `vdd`/`vddl`, and post-power/reset delays; `hid-descr-addr` is mandatory.
- Integration role: parses generic properties, optional inversion booleans into HID quirks, then forwards to `i2c_hid_core_probe()`.
- Dependencies: device properties, GPIO, bulk regulators, OF/i2c device tables.
- Risks: comment explicitly says `post-reset-deassert-delay-ms` is kernel-internal and not a DT binding; using it in DT would be ABI creep. Generic supply names may not fit all hardware without board glue.
- Study notes: this is the minimum adapter layer for platforms that do not need a vendor-specific frontend.

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid.h`
- Purpose: shared interface between the I2C HID core and its DMI / platform frontends.
- Important symbols: DMI override helper prototypes with `#ifdef CONFIG_DMI` stubs; `struct i2chid_ops` defines optional `power_up`, `power_down`, `shutdown_tail`, and `restore_sequence`.
- Integration role: frontends implement `i2chid_ops`; core calls them around probe, suspend, shutdown, and restore.
- Dependencies: `linux/i2c.h`; `struct i2c_hid_desc` is only forward-declared here and defined in the core/DMI source.
- Risks: header-level forward declaration means binary/layout coupling is implicit; callers must stay consistent with the descriptor definition.
- Study notes: this file is the contract boundary for the whole `drivers/hid/i2c-hid/` subtree.

## `sources/bpf-next/drivers/hid/intel-ish-hid/Kconfig`
- Purpose: Kconfig for Intel ISH HID support and optional host firmware downloader.
- Important symbols/config: `INTEL_ISH_HID` depends on `X86` and `PCI`; `INTEL_ISH_FIRMWARE_DOWNLOADER` depends on `INTEL_ISH_HID`.
- Integration role: controls whether the ISHTP transport, PCI glue, HID client, and firmware loader objects are built.
- Risks: the top menu allows `COMPILE_TEST`, but the main driver still depends on `X86`, so cross-arch coverage is partial.
- Study notes: the downloader is not standalone; it is an add-on client atop the base ISH transport stack.

## `sources/bpf-next/drivers/hid/intel-ish-hid/Makefile`
- Purpose: object composition for the Intel ISH HID stack.
- Important symbols/config: builds three main modules under `CONFIG_INTEL_ISH_HID` (`intel-ishtp`, `intel-ish-ipc`, `intel-ishtp-hid`) and one extra under `CONFIG_INTEL_ISH_FIRMWARE_DOWNLOADER` (`intel-ishtp-loader`).
- Integration role: shows subsystem layering: generic ISHTP core in `ishtp/`, hardware IPC in `ipc/`, HID bridge in top-level sources, optional loader client separately.
- Dependencies: `ccflags-y += -I $(src)/ishtp` exposes internal transport headers broadly.
- Risks: internal include-path injection suggests tight coupling and weaker module encapsulation.
- Study notes: this file is the quickest map of which translation units implement transport vs PCI/IPC vs HID/client logic.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/hw-ish-regs.h`
- Purpose: low-level register offsets, bit definitions, and header helpers for Intel ISH IPC/doorbell hardware.
- Important symbols: `IPC_REG_*` offsets, interrupt bits split by platform generation, `IPC_BUILD_HEADER()`, `IPC_BUILD_MNG_MSG()`, and field extractors like `IPC_HEADER_GET_LENGTH()`.
- Integration role: used by IPC code to read/write MMIO registers, build doorbell headers, interpret firmware state, and control DMA/reset/interrupts.
- Dependencies: generic kernel macros like `GENMASK`; consumed by `hw-ish.h` and `ipc.c`.
- Risks: many branches distinguish CHV vs BXT-era semantics by macro choice; misuse would corrupt interrupt handling or doorbell framing.
- Study notes: treat this as the hardware ABI document for the rest of the ISH IPC layer.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/hw-ish.h`
- Purpose: hardware-facing declarations for the ISH IPC provider.
- Important symbols: large PCI device ID list, revision constants, packed reset/time-sync payload structs, `struct ish_hw { void __iomem *mem_addr; }`, and exported hardware entry points like `ish_dev_init()` and `ish_hw_start()`.
- Integration role: bridges PCI glue and IPC implementation by defining the hardware-private extension behind `struct ishtp_device`.
- Dependencies: PCI, interrupts, `hw-ish-regs.h`, and transport core type `ishtp-dev.h`.
- Risks: the device-ID table is a maintenance hotspot; missing IDs block support even if the protocol is unchanged.
- Study notes: the packed time-sync structs are used by management messages in `ipc.c`, not by the HID client directly.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/ipc.c`
- Purpose: MMIO IPC implementation for ISH: register access, interrupt handling, transmit queueing, management messages, reset flow, DMA gating, and device init.
- Important symbols: `write_ipc_from_queue()` drains `wr_processing_list`; `recv_ipc()` handles management opcodes; `_ish_hw_reset()` and `_ish_ipc_reset()` perform recovery; `ish_hw_ops` supplies the transport backend vtable.
- Integration role: this is the core hardware backend consumed by the generic ISHTP layer and the PCI driver.
- Dependencies: `ishtp_device` internals, HBM/client logic, workqueues, PCI PM/reset, and the register macros from `hw-ish-regs.h`.
- Risks: `fw_reset_work` and `ishtp_dev` are file-global singletons, so the implementation appears to assume one active ISH instance. Reset/resume timing uses polling plus global state and is easy to race.
- Study notes: follow the transmit path `ishtp_send_msg()` in bus code -> `dev->ops->write()` -> `write_ipc_to_queue()` -> `write_ipc_from_queue()`. The management path is separate from normal ISHTP client traffic.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/pci-ish.c`
- Purpose: PCI glue for the ISH transport: device match, BAR mapping, IRQ setup, PM integration, firmware-generation metadata, and user-visible firmware version sysfs.
- Important symbols: `ish_pci_tbl`, `ishtp_driver_data[]` with firmware generation strings, `ish_probe()`, `ish_suspend()/ish_resume()`, and firmware attribute group `firmware/{base_version,project_version}`.
- Integration role: creates the `ishtp_device` via `ish_dev_init()`, hooks `ish_irq_handler`, then starts the transport with `ish_init()`.
- Dependencies: PCI core, ACPI/PM helpers, tracing, IPC backend, ISHTP transport, and sysfs attribute groups.
- Risks: `ish_resume_device` and `resume_work` are globals, again suggesting singleton assumptions. Suspend/resume has split D0i3 vs D3 behavior and uses async work, so state transitions are nontrivial.
- Study notes: this file explains platform bring-up and PM policy; transport protocol details live below in `ipc.c` and `ishtp/`.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-fw-loader.c`
- Purpose: ISHTP client driver that loads main ISH firmware from the host via a shim loader protocol.
- Important symbols: loader command enums, packed loader message structs, `struct response_info`, `struct ishtp_cl_data`, and the three-stage flow `ish_query_loader_prop()` -> transfer (`ish_fw_xfer_*`) -> `ish_fw_start()`.
- Integration role: registers as an ISHTP client by GUID, establishes a transport connection, requests the platform-specific firmware image, and optionally resets/retries on recoverable failures.
- Dependencies: ISHTP client API, firmware loader API, DMA/coherent allocation, cache flushing, device property `firmware-name`.
- Risks: synchronous request/response flow depends on `response` shared state and workqueue ordering. Retry logic may reset the whole ISH subsystem; direct-DMA path assumes cacheline-aligned firmware loader limits and correct firmware support.
- Study notes: the code explicitly supports two transport modes: standard ISHTP chunking and a special direct-DMA download path for large images.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid-client.c`
- Purpose: ISHTP client-side protocol driver that enumerates HID devices exposed by ISH firmware and exchanges reports/descriptors with them.
- Important symbols: `process_recv()` handles all host interface commands, including enumeration, descriptor fetch, get/set report responses, and published input; `hid_ishtp_set_feature()` and `hid_ishtp_get_report()` send requests upward from HID core glue.
- Integration role: sits between ISHTP bus transport and `ishtp-hid.c`; it creates per-device metadata and forwards reports into HID devices created by the glue layer.
- Dependencies: ISHTP client/bus API, HID core, `ishtp-hid.h` message formats, workqueues, waitqueues.
- Risks: packet parsing is dense and manually offsets through aggregated payloads. `HOSTIF_PUBLISH_INPUT_REPORT_LIST` advances `report` with typed pointer arithmetic (`report += sizeof(*report) + payload_len`), which looks error-prone because scaling is by `struct report`, not bytes.
- Study notes: initialization is synchronous and stateful: enumerate devices, fetch HID descriptor, fetch report descriptor, then call `ishtp_hid_probe()` per device.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid.c`
- Purpose: HID ll_driver glue that presents ISH-exposed devices to Linux HID core.
- Important symbols: `ishtp_hid_ll_driver`, `ishtp_raw_request()`, `ishtp_hid_request()`, `ishtp_wait_for_response()`, `ishtp_hid_probe()`, and `ishtp_hid_remove()`.
- Integration role: consumes descriptors gathered by `ishtp-hid-client.c`, allocates `struct hid_device`, and translates HID core requests into ISHTP client protocol calls.
- Dependencies: HID core plus helper functions from `ishtp-hid-client.c`.
- Risks: `ishtp_wait_for_response()` references `client_data` in trace calls without defining it in the visible code, which would be a compile-time bug unless hidden by macro behavior elsewhere. Request/response completion also relies on wakeups from the client transport side.
- Study notes: this file is intentionally thin; almost all device discovery and transport semantics live in the companion client file.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp-hid.h`
- Purpose: shared protocol/header definitions for the ISHTP HID client/glue pair.
- Important symbols: command constants like `HOSTIF_GET_REPORT_DESCRIPTOR`, message layouts (`hostif_msg_hdr`, `hostif_msg`, `report_list`), `MAX_HID_DEVICES`, and the two key runtime structs `struct ishtp_cl_data` and `struct ishtp_hid_data`.
- Integration role: defines the in-memory contract between `ishtp-hid-client.c` and `ishtp-hid.c`.
- Dependencies: device model/HID/ISHTP client types from public kernel headers.
- Risks: fixed arrays sized by `MAX_HID_DEVICES` cap enumeration and require careful bounds discipline in the client code.
- Study notes: read this first before studying either HID source file; it names the protocol and the shared state machine fields.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/bus.c`
- Purpose: ISHTP core bus and message-routing layer. It manages client device registration, driver matching, reset fanout, event delivery, and framed message send/receive above the IPC backend.
- Important symbols: `ishtp_recv()`, `ishtp_send_msg()`, `ishtp_bus_new_client()`, `ishtp_bus_remove_all_clients()`, `ishtp_reset_handler()`, `ishtp_reset_compl_handler()`, and the custom `bus_type ishtp_cl_bus_type`.
- Integration role: this is the middle layer between hardware IPC (`ipc.c`) and higher-level ISHTP client drivers like HID and firmware loader.
- Dependencies: device model, workqueues, GUID matching, HBM/client helpers, and the backend `dev->ops`.
- Risks: `ishtp_device_ready` is a global bus-wide readiness gate, so registration order matters. `reference_count` is a plain integer rather than a kernel refcount type. Warm-reset vs full-remove behavior is subtle and intertwined with pending work.
- Study notes: understand three object types separately: `ishtp_device` (transport instance), `ishtp_cl_device` (bus-visible child device), and `ishtp_cl` (connected client channel).

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/bus.h`
- Purpose: public internal header for the ISHTP bus layer.
- Important symbols: `struct ishtp_cl_device` and prototypes for client creation, message send, reset hooks, and receive dispatch.
- Integration role: consumed by transport, client, and driver code to interact with bus-visible client devices.
- Dependencies: kernel device model, Intel ISH client interface types.
- Risks: `struct ishtp_cl_device` exposes mutable internals such as `reference_count` and `event_cb`, so misuse outside the bus implementation could break lifecycle guarantees.
- Study notes: the header makes clear which symbols are intended as shared transport APIs versus purely local helpers hidden in `bus.c`.

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/client-buffers.c`
- Purpose: allocation, teardown, recycling, and retrieval of per-client RX/TX ring buffers and request blocks.
- Important symbols: `ishtp_cl_alloc_rx_ring()`, `ishtp_cl_alloc_tx_ring()`, `ishtp_cl_free_*()`, `ishtp_io_rb_init()`, `ishtp_io_rb_alloc_buf()`, `ishtp_cl_io_rb_recycle()`, and `ishtp_cl_rx_get_rb()`.
- Integration role: lower transport utility used by ISHTP clients and bus code to manage bounded buffer pools around incoming/outgoing messages.
- Dependencies: `struct ishtp_cl` internals, linked lists, spinlocks, and `ishtp_cl_read_start()` flow-control restart.
- Risks: allocation failure paths partially construct rings and rely on cleanup helpers; the recycle path can trigger flow-control side effects when the free list transitions from empty.
- Study notes: this file is infrastructure, but it matters for backpressure: RX buffer availability directly controls whether more flow-control credits are sent.
