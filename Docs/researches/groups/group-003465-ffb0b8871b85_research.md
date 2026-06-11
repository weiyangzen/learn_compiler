## `sources/bpf-next/drivers/usb/typec/tipd/core.c`
- **Purpose:** Main I2C driver for TI TPS6598x-family USB-PD controllers, with variant hooks for generic TPS6598x, TI TPS25750, and Apple CD321x. It owns probe/remove, firmware patching, interrupt/poll handling, Type-C/USB role updates, and power-supply exposure.
- **Important symbols:** `struct tipd_data` is the per-variant vtable; `struct tps6598x` is the common runtime state; `struct cd321x` extends it with DP/TBT/USB4 mux state and debounced update work. Core command/data helpers are `tps6598x_block_read/write()`, `tps6598x_exec_cmd_tmo()`, `tps6598x_connect()/disconnect()`, and variant IRQ handlers.
- **Dependencies:** Linux I2C/regmap, GPIO reset, firmware loader, power-supply, USB role switch, Type-C core, altmode/mux APIs, and tracepoints from `trace.h`. Register/bit decoding comes from `tps6598x.h`.
- **Integration role:** Bridges low-level controller registers and 4CC commands into Type-C subsystem objects: ports, partners, PD identity, power roles, data roles, mux state, and optional firmware patch download during init/resume.
- **Risks:** Several paths are subtle. `tps6598x_interrupt()` reads `INT_EVENT1` twice back-to-back before using the second result. `tps6598x_disconnect()` tests `!IS_ERR(tps->partner)` rather than `tps->partner`, so NULL-safety depends on `typec_unregister_partner()`. `cd321x_update_work()` computes `new_role` from `tps->data_status` instead of copied `st.data_status`, which looks like a stale-state hazard during debounced updates.
- **Study notes:** Compare the three variant tables at the bottom first; they explain most conditionals. Then follow `probe -> check_mode/init -> register_port -> initial connect -> irq_handler` as the main lifecycle. For firmware support, the TPS25750 path (`PBMs/PBMc`) and generic patch path (`PTCs/PTCd/PTCc`) are separate mechanisms.

## `sources/bpf-next/drivers/usb/typec/tipd/tps6598x.h`
- **Purpose:** Shared register-field/bit definitions for the TPS6598x/TPS25750/CD321x driver family.
- **Important symbols:** `TPS_STATUS_*`, `TPS_POWER_STATUS_*`, `TPS_DATA_STATUS_*`, boot/PD/sleep/version constants, interrupt bit definitions, and patch-download protocol constants (`TPS_PTCS_*`, `TPS_PTCD_*`, `TPS_PTCC_*`). `TPS_FIELD_GET()` is the common extraction helper.
- **Dependencies:** Relies on kernel `BIT`, `GENMASK`, and `__bf_shf` helpers from `<linux/bits.h>` / `<linux/bitfield.h>`.
- **Integration role:** This header is the ABI contract between raw controller registers and higher-level driver logic in `core.c` and trace formatting in `trace.h`.
- **Risks:** A few macros are easy to misuse. `TPS_DATA_STATUS_TBT_CABLE_SPEED` and `TPS_DATA_STATUS_TBT_CABLE_GEN` reference `x` but are not function-like macros, which suggests dead or broken helpers if used later. CD321x-specific status bits intentionally overlap generic meanings, so callers must know the active chip family.
- **Study notes:** Treat this file as the decoding map for every register read in `core.c`. The mode/interrupt/patch constants are the best anchors when reading command handlers and trace output.

## `sources/bpf-next/drivers/usb/typec/tipd/trace.c`
- **Purpose:** Tracepoint instantiation unit for the TPS6598x driver.
- **Important symbols:** Only `#define CREATE_TRACE_POINTS` and inclusion of `trace.h`.
- **Dependencies:** Kernel tracepoint infrastructure; all actual event definitions live in `trace.h`.
- **Integration role:** Produces the tracepoint objects referenced by `trace_*()` calls in `core.c`.
- **Risks:** None visible beyond normal trace build coupling.
- **Study notes:** Read this only after `trace.h`; by itself it is just the required compilation anchor.

## `sources/bpf-next/drivers/usb/typec/tipd/trace.h`
- **Purpose:** Defines tracepoints and symbolic pretty-printers for TPS6598x/CD321x/TPS25750 IRQ, status, power-status, and data-status events.
- **Important symbols:** `show_irq_flags`, `show_cd321x_irq_flags`, `show_status_*`, `show_power_status_*`, `show_data_status_*`, and `TRACE_EVENT(...)` blocks such as `tps6598x_irq`, `cd321x_data_status`, and `tps25750_power_status`.
- **Dependencies:** `tps6598x.h` for bit definitions, kernel tracepoint macros, and Type-C/PD constants used in symbolic printing.
- **Integration role:** Gives low-level observability for register changes and interrupt reasons without changing functional logic.
- **Risks:** The formatting macros hard-code interpretation masks per chip family; if register layouts drift, traces can become misleading without compile-time failure. This is diagnostic-only, but debug quality depends on header accuracy.
- **Study notes:** This file is useful when reverse-mapping driver behavior to register-level state. The status masks (`TPS6598X_STATUS_FLAGS_MASK`, `TPS25750_STATUS_FLAGS_MASK`) show which bits are treated as enums versus boolean flags.

## `sources/bpf-next/drivers/usb/typec/ucsi/Kconfig`
- **Purpose:** Kconfig surface for the UCSI core and its transport/platform drivers.
- **Important symbols/configuration:** `TYPEC_UCSI` core option, plus transport backends `UCSI_ACPI`, `UCSI_CCG`, `UCSI_STM32G0`, `UCSI_PMIC_GLINK`, `CROS_EC_UCSI`, and platform-specific drivers `UCSI_LENOVO_YOGA_C630`, `UCSI_HUAWEI_GAOKUN`.
- **Dependencies:** Core UCSI forbids big-endian builds and is compatible with or without `USB_ROLE_SWITCH`. Individual backends depend on ACPI, I2C, ChromeOS EC, PMIC GLINK, DRM, or platform EC drivers.
- **Integration role:** Controls which pieces from `drivers/usb/typec/ucsi/` are compiled and what subsystem dependencies are pulled in.
- **Risks:** `depends on USB_ROLE_SWITCH || !USB_ROLE_SWITCH` makes the dependency effectively unconditional and mainly serves Kconfig visibility/selection symmetry rather than gating behavior.
- **Study notes:** Use this with the Makefile to understand which optional source files are part of `typec_ucsi.o` versus separate backend modules.

## `sources/bpf-next/drivers/usb/typec/ucsi/Makefile`
- **Purpose:** Build composition for the UCSI core and backend modules.
- **Important symbols/configuration:** `typec_ucsi-y := ucsi.o`, optional aggregation of `debugfs.o`, `trace.o`, `psy.o`, `displayport.o`, and `thunderbolt.o` depending on config flags, plus separate backend objects like `ucsi_acpi.o` and `ucsi_ccg.o`.
- **Dependencies:** `CONFIG_DEBUG_FS`, `CONFIG_TRACING`, `CONFIG_POWER_SUPPLY`, `CONFIG_TYPEC_DP_ALTMODE`, `CONFIG_TYPEC_TBT_ALTMODE`, and backend config symbols from Kconfig.
- **Integration role:** Shows that `ucsi.o` is the core and the altmode/power/debug pieces are compiled directly into `typec_ucsi.o`, while transport layers are standalone modules.
- **Risks:** `CFLAGS_trace.o := -I$(src)` is a local build quirk needed for trace header inclusion; trace build failures often come from missing include-path setup like this.
- **Study notes:** This file is the quickest way to see which code paths vanish entirely under config stubs in `ucsi.h`.

## `sources/bpf-next/drivers/usb/typec/ucsi/cros_ec_ucsi.c`
- **Purpose:** ChromeOS EC-backed UCSI transport driver using EC host commands plus USB-PD notifier events.
- **Important symbols:** `struct cros_ucsi_data`, `cros_ucsi_read()`, `cros_ucsi_async_control()`, `cros_ucsi_sync_control()`, recovery worker `cros_ucsi_write_timeout()`, event notifier `cros_ucsi_event()`, and `cros_ucsi_ops`.
- **Dependencies:** ChromeOS EC command/proto headers, `cros_usbpd_notify`, core `ucsi.h`, Type-C mode-selection helpers, workqueues, and platform-driver plumbing for ACPI/OF.
- **Integration role:** Implements UCSI register access over EC commands and converts ChromeOS EC PD notifications into `ucsi_notify_common()` / `ucsi_resume()` calls. It also adds mode-selection hooks for partner altmodes.
- **Risks:** Timeout recovery is stateful and intentionally aggressive: `-EBUSY` from the EC is treated like a timeout and schedules delayed recovery/ACK attempts. `struct cros_ucsi_data` includes `complete` and `flags` fields that are unused here, which suggests leftover or planned synchronization state.
- **Study notes:** The key transport split is simple: reads go through `EC_CMD_UCSI_PPM_GET`, writes through `EC_CMD_UCSI_PPM_SET`, and async events come from EC notifiers rather than direct IRQs. The PM `.complete()` callback is important because resume is intentionally deferred until the parent EC transport is alive.

## `sources/bpf-next/drivers/usb/typec/ucsi/debugfs.c`
- **Purpose:** Debugfs control/status interface for raw UCSI command experimentation and simple live power telemetry.
- **Important symbols:** `ucsi_cmd()` command dispatcher, `ucsi_resp_show()`, and read-only per-connector metrics `peak_current`, `avg_current`, `vbus_voltage`. Root lifecycle is `ucsi_debugfs_init()/exit()` and per-device `ucsi_debugfs_register()/unregister()`.
- **Dependencies:** `debugfs`, `seq_file`, `usb_debug_root`, and the core `ucsi_send_command()` API.
- **Integration role:** Gives developers a userspace-triggerable path to send selected UCSI commands and inspect the last raw 128-bit response payload cached in `ucsi->debugfs`.
- **Risks:** The interface is intentionally narrow; unsupported commands return `-EOPNOTSUPP`. There is no synchronization beyond whatever `ucsi_send_command()` provides, so concurrent debugfs usage shares one response/status slot per `struct ucsi`.
- **Study notes:** The command whitelist documents which UCSI operations the authors considered safe/useful for manual debugging. Response formatting is raw hex, not decoded fields.

## `sources/bpf-next/drivers/usb/typec/ucsi/displayport.c`
- **Purpose:** UCSI-side DisplayPort altmode glue between Type-C altmode callbacks and UCSI `SET_NEW_CAM` / mode-discovery behavior.
- **Important symbols:** `struct ucsi_dp`, `ucsi_displayport_enter()/exit()/vdm()`, status/config helpers, and `ucsi_register_displayport()`.
- **Dependencies:** Type-C DP altmode API, PD VDO helpers, core UCSI connector locking and command helpers.
- **Integration role:** Registers DP altmodes on the port, handles DP-enter/exit/configure/status VDM sequencing, and uses deferred work to send synthetic VDM responses back through the Type-C altmode layer after UCSI-side state changes.
- **Risks:** Mode entry is partially speculative: `enter()` may return success before the actual `SET_NEW_CAM`+configure flow finishes. Without `UCSI_CAP_ALT_MODE_OVERRIDE`, many operations downgrade to reporting-only and user-driven reconfiguration returns `-EOPNOTSUPP`.
- **Study notes:** The driver fakes/derives some DP status because UCSI does not expose the full partner Status Update VDO. `desc->vdo` is deliberately broadened in `ucsi_register_displayport()` to advertise all pin assignments because firmware reports are not trusted.

## `sources/bpf-next/drivers/usb/typec/ucsi/psy.c`
- **Purpose:** Power-supply facade for UCSI connectors, exposing source/sink power state through the kernel power-supply class.
- **Important symbols:** `ucsi_psy_get_*()` property helpers, `ucsi_register_port_psy()`, `ucsi_unregister_port_psy()`, and `ucsi_port_psy_changed()`.
- **Dependencies:** UCSI connector cached status/PDOs, power-supply core, USB PD PDO/RDO decoding helpers.
- **Integration role:** Converts Type-C/UCSI state into charge type, USB type, online/status, voltage/current limits, scope, and live negotiated values for userspace and power frameworks.
- **Risks:** Logic only derives voltages/currents from fixed PDOs; PPS is included in `usb_types` but there is no visible PPS-specific reporting path. BC charger detail is intentionally coarse for non-PD modes because UCSI does not expose enough information here.
- **Study notes:** Values are all derived from cached `con->status`, `con->src_pdos`, and `con->rdo`; this file does no direct I/O. The property behavior changes noticeably for UCSI 2.0+ because sink-path state becomes visible.

## `sources/bpf-next/drivers/usb/typec/ucsi/thunderbolt.c`
- **Purpose:** UCSI-side Thunderbolt altmode support parallel to the DP helper, but much thinner.
- **Important symbols:** `struct ucsi_tbt`, `ucsi_thunderbolt_set_altmode()`, enter/exit/vdm callbacks, deferred `ucsi_thunderbolt_work()`, and `ucsi_register_thunderbolt()`.
- **Dependencies:** Type-C Thunderbolt altmode API, PD VDO helpers, UCSI command path and connector mutex helpers.
- **Integration role:** Registers TBT port altmodes and translates enter/exit/VDM acknowledgement into `SET_NEW_CAM` plus synthetic ACK VDMs.
- **Risks:** Unlike DP, the VDM handler mostly echoes ACKs and does not inspect payloads beyond the header. `override == false` disables the custom control path entirely by returning the plain registered altmode with no private state.
- **Study notes:** This is intentionally simpler than `displayport.c`; most complexity is in UCSI core altmode registration and active-state tracking, not here.

## `sources/bpf-next/drivers/usb/typec/ucsi/trace.c`
- **Purpose:** Tracepoint instantiation plus string tables for UCSI commands and recipients.
- **Important symbols:** `ucsi_cmd_strs[]`, `ucsi_cmd_str()`, `ucsi_recipient_strs[]`, and `ucsi_recipient_str()`.
- **Dependencies:** `ucsi.h`, `trace.h`, and kernel tracepoint generation.
- **Integration role:** Supplies readable command/recipient names used by the trace events declared in `trace.h`.
- **Risks:** Command string coverage is partial; unknown or newly added commands collapse to `"Unknown command"`.
- **Study notes:** This is the lookup companion to the event schema in `trace.h`; useful when inspecting `trace_ucsi_run_command` output.

## `sources/bpf-next/drivers/usb/typec/ucsi/trace.h`
- **Purpose:** Defines UCSI trace events for command execution, connector status changes, and altmode registration.
- **Important symbols:** Event classes `ucsi_log_command`, `ucsi_log_connector_status`, `ucsi_log_register_altmode`, and concrete events `ucsi_run_command`, `ucsi_reset_ppm`, `ucsi_connector_change`, `ucsi_register_port`, `ucsi_register_altmode`.
- **Dependencies:** Kernel tracepoint macros, `typec_altmode` definitions, and helper functions from `trace.c`.
- **Integration role:** Adds observability around UCSI command flow and connector/altmode registration without affecting behavior.
- **Risks:** Printed connector status is selective and based on cached connector fields; it is good for flow tracing, not a complete state dump.
- **Study notes:** `port` is logged as `port - 1` in the trace payload, so trace output is zero-based even though connector numbers in the protocol are one-based.

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi.c`
- **Purpose:** UCSI core implementation: command/ACK sequencing, connector lifecycle, partner/cable/altmode registration, role swaps, PDO/identity retrieval, notification enablement, and async work orchestration.
- **Important symbols:** `ucsi_notify_common()`, `ucsi_sync_control_common()`, `ucsi_send_command()`, `ucsi_connector_change()`, `ucsi_register_port()`, `ucsi_init()`, `ucsi_resume()`, `ucsi_con_mutex_lock()`, and the `ucsi_ops` typec role-swap callbacks. `struct ucsi_work` plus `ucsi_partner_task()` implement deferred partner follow-up polling.
- **Dependencies:** Core Type-C/USB role APIs, altmode helpers from `displayport.c`/`thunderbolt.c`, power-supply helpers from `psy.c`, PD identity/capabilities APIs, tracepoints, and transport hooks provided through `struct ucsi_operations`.
- **Integration role:** This is the subsystem bridge between abstract UCSI transport implementations and the Linux Type-C object model. Backend drivers only need to implement register/message I/O and optional quirks; this file does almost all protocol and object-state work.
- **Risks:** The core is heavily asynchronous. State transitions depend on ordered workqueue callbacks, completion signaling, and cached connector bitmaps. `ucsi_con_mutex_lock()` busy-waits with `msleep(20)` until disconnect or lock acquisition, which is simple but latency-prone. Cleanup logic in `ucsi_unregister()` is careful but complex because queued partner tasks self-free.
- **Study notes:** Best reading order is `ucsi_create/register` -> `ucsi_init` -> `ucsi_register_port` -> `ucsi_handle_connector_change`. The altmode path is split between discovery/registration here and protocol-specific behavior in `displayport.c` and `thunderbolt.c`. Quirk handling worth noting: `UCSI_NO_PARTNER_PDOS`, `UCSI_DELAY_DEVICE_PDOS`, and `UCSI_USB4_IMPLIES_USB`.

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi.h`
- **Purpose:** Public/private header for the UCSI core and backends: protocol constants, versioned bitfield helpers, main structs, optional subsystem stubs, and transport operation interface.
- **Important symbols:** `struct ucsi_operations`, `struct ucsi`, `struct ucsi_connector`, `struct ucsi_capability`, `struct ucsi_altmode`, `struct ucsi_cable_property`, `UCSI_CONCAP()` / `UCSI_CONSTAT()` accessors, command encodings, notification bits, and config-dependent inline stubs for power-supply/debugfs/altmode support.
- **Dependencies:** Type-C, PD, USB role, power-supply, bitmap/bitops, unaligned access, and kernel type macros.
- **Integration role:** Defines the internal ABI between UCSI core (`ucsi.c`) and every backend transport or optional helper file in this directory.
- **Risks:** The version-aware bitfield system only enforces minimum version, not field removal/redefinition; the header documents this caveat explicitly. Many helpers encode protocol fields directly into 64-bit command values, so wrong masks/shifts would silently corrupt transport behavior.
- **Study notes:** This header is the protocol map for the whole UCSI subtree. The `DECLARE_BITMAP(cap/status, ...)` approach means connector capability/status are stored as raw bit arrays and interpreted lazily through `UCSI_CONCAP/CONSTAT` rather than copied into C structs.

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_acpi.c`
- **Purpose:** ACPI transport backend for UCSI using a shared memory OpRegion plus `_DSM` read/write methods.
- **Important symbols:** `struct ucsi_acpi`, `_DSM` wrapper `ucsi_acpi_dsm()`, read/poll/control operations, `ucsi_gram_sync_control()` quirk handler, ACPI notify callback, and probe/remove/resume paths.
- **Dependencies:** ACPI platform device framework, DMI quirk matching, core `ucsi.h`.
- **Integration role:** Provides the transport hooks needed by `ucsi_create()` for ACPI-enumerated UCSI implementations. It maps ACPI notifications into `ucsi_notify_common()`.
- **Risks:** The LG Gram quirk is protocol-specific and stateful: after partner source PDO reads, a subsequent bogus connector-change bitmap is scrubbed. This is tightly coupled to known firmware behavior and easy to regress if command flow changes.
- **Study notes:** The backend does almost no protocol logic itself; the only real complexity is the DMI-based `ucsi_gram_ops` override and the `_DSM`-mediated access pattern.

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_ccg.c`
- **Purpose:** UCSI transport and firmware-management driver for Cypress CCGx Type-C controllers over I2C.
- **Important symbols:** `struct ucsi_ccg`, low-level `ccg_read()/write()`, IRQ path `ccg_irq_handler()`, cached opregion updater `ccg_op_region_update()`, custom `ucsi_ccg_sync_control()`, NVIDIA/duplicate-DP altmode fixups, and the full firmware flashing stack (`ccg_fw_update_needed()`, `do_flash()`, `ccg_cmd_*()`).
- **Dependencies:** I2C, runtime PM, firmware loader, ACPI/OF matching, UCSI core, DP helpers, and CCG register/response protocol defined locally in this file.
- **Integration role:** Acts as both a UCSI backend and a device-management driver. It translates CCG HPI register accesses into UCSI register semantics, caches CCI/MESSAGE_IN under a spinlock, works around vendor firmware quirks, and can update CCG firmware via `.cyacd` images exposed through sysfs.
- **Risks:** This is the most complex backend in the set. Firmware flashing is hard-coded around CCG4 row sizes, signed-image layout, vendor-specific firmware names, and synchronous sleeps. IRQ error paths return raw negative `ret` values from a function typed as `irqreturn_t`, which is suspicious. Altmode remapping for duplicate DP modes and NVIDIA VirtualLink is nontrivial and easy to misread.
- **Study notes:** Separate the file into three subsystems when reading: UCSI transport (`ucsi_ccg_* ops`), device command/response protocol (`ccg_cmd_*`, IRQ/response parsing), and firmware update flow (`do_flash`, `ccg_fw_update`). The duplicate-DP remap logic exists so UCSI core sees a cleaner altmode list than the controller actually reports.
