## `sources/bpf-next/drivers/input/mouse/cyapa_gen3.c`
Purpose: Gen3 Cypress APA I2C/SMBus transport and protocol implementation for state detection, firmware update, power control, sysfs calibration/baseline, and input event decoding.

- Important symbols/config:
  `cyapa_reg_data`, `cyapa_touch`, and `gen3_write_block_cmd` describe the on-wire operational and bootloader packet layouts.
  `cyapa_i2c_cmds` and `cyapa_smbus_cmds` map generic `CYAPA_CMD_*` indices to transport-specific register/command encodings.
  Firmware layout constants (`CYAPA_FW_*`) hard-code a 30848-byte image with 2 header blocks and 480 data blocks.
- Dependencies:
  Heavy reliance on `cyapa.h` for shared enums/macros (`CYAPA_STATE_*`, `BL_*`, `OP_*`, `PWR_MODE_*`, `product_id`, `cyapa_poll_state`).
  Uses Linux I2C/SMBus helpers, input MT APIs, timing helpers, and unaligned endian helpers.
- Integration role:
  Exposes `cyapa_gen3_ops`, the Gen3 vtable used by the common Cyapa core.
  Bridges both SMBus and raw I2C register access through `cyapa_read_byte`, `cyapa_write_byte`, `cyapa_read_block`, then feeds parsed touches into the input subsystem.
- Behavior highlights:
  `cyapa_gen3_state_parse()` classifies operational vs bootloader states from register snapshots.
  Firmware update path is `check_fw` -> `bl_enter`/`bl_activate` -> `cyapa_gen3_do_fw_update()` -> `bl_exit`, with block checksums computed in software.
  `cyapa_gen3_set_power_mode()` includes wait-time logic tied to previous scan interval and optionally polls events during runtime PM transitions.
- Risks:
  Firmware image validation comments say checksums are little-endian, but extraction code uses `(hi << 8) | lo`; that is a notable endianness ambiguity worth checking against actual image format.
  `cyapa_gen3_write_buffer()` chunks writes into fixed 16-byte subcommands with offset bytes; any firmware/transport mismatch here breaks flashing.
  IRQ/event handlers reject unexpected status bytes aggressively, so transient malformed reads can surface as `-EINVAL`.
  Several ops are stubs returning `0` or `-EOPNOTSUPP` (`initialize`, `bl_initiate`, `empty_output_data`, proximity).
- Study notes:
  The main abstraction boundary is command-index indirection rather than direct register access.
  Gen3 differs from later generations by using simpler fixed register maps and explicit bootloader command packets instead of PIP/HID-style command framing.

## `sources/bpf-next/drivers/input/mouse/cyapa_gen5.c`
Purpose: Gen5 Cypress APA implementation over the PIP protocol, covering command serialization, bootloader/app-mode detection, firmware update, power management, diagnostics, calibration, and touch/button/proximity reporting.

- Important symbols/config:
  PIP framing is modeled by `pip_bl_cmd_head`, `pip_app_cmd_head`, packet start/end structs, and many `PIP_*` constants for report IDs and command codes.
  TSG firmware image format is represented by `cyapa_tsg_bin_image_*` structs and CRC-ITU-T verification logic.
  `cyapa_pip_cmd_state_initialize()` sets up `cyapa->cmd_states.pip`, including completion, mutexes, PM stage tracking, and response matching state.
- Dependencies:
  Depends on shared `cyapa.h` state/command definitions and on the shared `struct cyapa_pip_cmd_states` layout.
  Uses completions, atomics, mutexes, runtime PM, CRC helpers, I2C master send/recv, and input MT APIs.
- Integration role:
  `cyapa_gen5_ops` is the Gen5 device-ops table.
  This file also provides reusable PIP helpers used by Gen6: command send/response matching, bootloader enter/exit, firmware validation/update, scanning suspend/resume, calibration, and generic IRQ/event processing.
- Behavior highlights:
  `cyapa_i2c_pip_cmd_irq_sync()` serializes commands and supports both interrupt-driven and polling response collection.
  `cyapa_empty_pip_output_data()` drains queued reports before commands to avoid a stuck interrupt line; this is a core robustness mechanism throughout the file.
  `cyapa_gen5_state_parse()` distinguishes app vs bootloader vs report/descriptor responses by parsing HID/PIP headers and then draining remaining payload.
  `cyapa_gen5_set_power_mode()` manages deep sleep, active/button-only/low-power transitions, interval parameters, and a suspend-specific PIP-report disable workaround.
  Diagnostic sysfs baseline output is extensive: IDAC, raw cap, diffcount, and baseline statistics after suspending scanning and executing a panel scan.
- Risks:
  Very stateful concurrency: command/IRQ coordination relies on `cmd_issued`, `is_irq_mode`, response sort callbacks, and buffer draining; races or unexpected firmware behavior are the main failure mode.
  Many protocol validators accept exact lengths/status bytes; firmware revisions that slightly differ may appear broken.
  Older-firmware workarounds are embedded inline, especially around missing command-response interrupts and legacy push-button report IDs.
  Some behavior depends on `platform_ver` and `gen` fields populated later, so calling order matters.
- Study notes:
  This file is effectively both protocol layer and Gen5 implementation.
  Understanding the response sorter callbacks (`cyapa_sort_*`) is key: they define how command replies are distinguished from ordinary touch reports on a shared output queue.

## `sources/bpf-next/drivers/input/mouse/cyapa_gen6.c`
Purpose: Gen6 Cypress APA support layered on top of the Gen5 PIP helper infrastructure, adding Gen6-specific state identification, power/interval control, proximity handling, and baseline retrieval.

- Important symbols/config:
  Gen6-specific command codes include command/device IRQ enable/disable and power/interval management (`GEN6_ENABLE_CMD_IRQ`, `GEN6_SET_POWER_MODE_INTERVAL`, etc.).
  `struct gen6_interval_setting` is referenced via `cyapa->gen6_interval_setting` and stores active/LP interval slots used for fast low-power switching.
  `pip_fixed_info` captures the minimal family/silicon identifiers used to distinguish Gen5 vs Gen6.
- Dependencies:
  Strongly depends on Gen5/PIP helpers defined in `cyapa_gen5.c`: `cyapa_i2c_pip_cmd_irq_sync`, `cyapa_empty_pip_output_data`, `cyapa_pip_deep_sleep`, `cyapa_pip_set_proximity`, `cyapa_pip_suspend_scanning`, `cyapa_pip_resume_scanning`, `cyapa_pip_check_fw`, `cyapa_pip_do_fw_update`, `cyapa_pip_irq_handler`, and `cyapa_pip_irq_cmd_handler`.
  Also relies on shared `cyapa.h` macros/types.
- Integration role:
  `cyapa_gen6_ops` plugs Gen6-specific policy into the same common Cyapa framework while reusing the Gen5 transport/protocol machinery.
  `cyapa_pip_state_parse()` is the cross-generation detector that can classify a PIP device as Gen5 or Gen6 in app or bootloader mode.
- Behavior highlights:
  `cyapa_get_pip_fixed_info()` reads either bootloader info or system info, then `cyapa_pip_state_parse()` uses family/silicon IDs to choose Gen5 vs Gen6 states.
  `cyapa_gen6_set_power_mode()` tracks deep sleep separately, disables command IRQ assertion around state changes, and programs one of two low-power interval slots.
  `cyapa_gen6_show_baseline()` exposes a compact Gen6-specific baseline dump by retrieving two data structures after suspending scanning.
  `cyapa_gen6_operational_check()` ensures full-active mode, enables proximity, reads sysinfo, and validates `product_id`.
- Risks:
  Gen6 code assumes the shared PIP helpers behave correctly for both generations; a regression there affects Gen6 disproportionately.
  `cyapa_pip_state_parse()` performs wake/drain/read side effects during detection, so callers must tolerate nontrivial state mutation.
  Power-mode logic uses cached `PIP_DEV_*` state and interval-setting caches; stale cache contents could misroute LP mode selection.
- Study notes:
  This file is thinner than Gen5 because most transport/event logic is centralized there.
  The main Gen6 differences are identification, interval-based LP modes, and a smaller baseline/diagnostic surface.

## `sources/bpf-next/drivers/input/mouse/cypress_ps2.c`
Purpose: PS/2 Cypress trackpad driver implementing device detection, proprietary extension command transport, absolute-mode setup, packet parsing, multitouch slot assignment, and reconnect/reset handling.

- Important symbols/config:
  `cypress_send_ext_cmd()` encodes the proprietary 4-nibble command scheme via repeated PS/2 `SETRES` prefix writes plus `GETINFO`.
  `cypress_parse_packet()` decodes 1- or 2-contact absolute packets and button/tap bits into `struct cytp_report_data`.
  `cypress_validate_byte()` uses the first byte to validate format and dynamically adjust packet size.
- Dependencies:
  Uses `struct cytp_data` and command/bit macros from `cypress_ps2.h`.
  Depends on the generic `psmouse` and `libps2` layers plus Linux input MT helpers.
- Integration role:
  Entry points are `cypress_detect()` and `cypress_init()`, which wire this protocol into the PS/2 mouse stack by setting `protocol_handler`, `set_rate`, reconnect/disconnect hooks, and input capabilities.
  Reports multitouch through `input_mt_assign_slots()` with only `CYTP_MAX_MT_SLOTS == 2`.
- Behavior highlights:
  Detection is simple: proprietary ID command must return signature bytes `0x33 0xCC`.
  Firmware version/metrics queries derive geometry, max coordinates, and pressure ranges; defaults are used if metrics are unsupported.
  `cypress_set_absolute_mode()` switches to absolute-with-pressure reporting and sets packet size to 5 until first-byte validation adjusts it.
  `cypress_process_packet()` converts parsed contacts into MT slots, reports button states, and syncs the frame.
- Risks:
  Packet decoding is tightly coupled to firmware bit layout and only handles up to two tracked contacts even though header encoding may represent more.
  `cypress_get_finger_count()` treats some encodings as 4/5-finger or invalid palm-like states, but downstream reporting still only exposes two slots.
  Recovery paths for PS/2 extension commands are heuristic and retry-based; bad device state may still leave command sync broken.
- Study notes:
  This is a much older/simpler stack than the I2C Cyapa/Elan code: no firmware flashing sysfs, little runtime PM, and packet parsing is entirely first-byte-driven.
  Tap suppression of synthetic left-click zones is an explicit behavioral choice in `cypress_parse_packet()`.

## `sources/bpf-next/drivers/input/mouse/cypress_ps2.h`
Purpose: Shared protocol constants, command encodings, packet bit definitions, and private structs for the Cypress PS/2 driver.

- Important symbols/config:
  `ENCODE_CMD()` / `DECODE_CMD_*()` define the 4-field proprietary command encoding.
  `CYTP_BIT_*` flags track device reporting mode, pressure/absolute state, and high-rate mode.
  Geometry defaults and limits (`CYTP_DEFAULT_WIDTH`, `CYTP_ABS_MAX_X`, `CYTP_MAX_PRESSURE`) seed capability setup when metrics are unavailable.
- Dependencies:
  Includes `psmouse.h` and defines data structures consumed directly by `cypress_ps2.c`.
- Integration role:
  Acts as the protocol contract between the PS/2 transport implementation and the generic `psmouse` stack.
  Exposes only two public functions: `cypress_detect()` and `cypress_init()`.
- Risks:
  Several macro names/values appear firmware-specific and immutable; incorrect constants would break command transport entirely.
  `CYTP_MAX_MT_SLOTS` is fixed at 2 despite some packet/header logic recognizing larger contact counts.
- Study notes:
  The header cleanly separates wire-level command encoding from runtime state (`struct cytp_data`) and decoded packet state (`struct cytp_report_data`).
  Many commands are defined but not implemented in the visible `.c` file, so the supported subset is smaller than the protocol surface.

## `sources/bpf-next/drivers/input/mouse/elan_i2c.h`
Purpose: Shared interface definition for the Elan I2C/SMBus touchpad driver family, including report constants, firmware-update constants, transport abstraction, and common mode enums.

- Important symbols/config:
  Report layout constants define offsets for report ID, touch info, finger data, hover info, and optional high-precision MK data.
  Firmware-update constants define page sizes, IAP start address, signature size, and firmware filename pattern `elan_i2c_%d.0.bin`.
  `struct elan_transport_ops` is the key abstraction: every transport must implement initialization, power/sleep, calibration, information queries, firmware update primitives, and report retrieval.
- Dependencies:
  Uses standard kernel types and forward declarations for `i2c_client` and `completion`.
  Implemented by `elan_i2c_i2c.c` and `elan_i2c_smbus.c`; consumed by `elan_i2c_core.c`.
- Integration role:
  This header is the contract that lets the core logic stay transport-agnostic while supporting both raw I2C and SMBus backends.
- Risks:
  Firmware filename/product-ID conventions and page size constants are ABI-like expectations for userspace firmware delivery.
  Report offsets are shared assumptions across transports and ISR parsing; any mismatch would corrupt event decoding.
- Study notes:
  The transport ops surface is broad because the core owns nearly all policy, including sysfs, PM, and ISR behavior.
  The distinction between `IAP_MODE` and `MAIN_MODE` is central to the firmware update path.

## `sources/bpf-next/drivers/input/mouse/elan_i2c_core.c`
Purpose: Main Elan touchpad driver core handling probe, capability discovery, sysfs, firmware update orchestration, calibration/baseline acquisition, IRQ report parsing, PM suspend/resume, and input device registration.

- Important symbols/config:
  `struct elan_tp_data` is the driver state container: transport ops, regulator, firmware metadata, report capabilities, baseline cache, input devices, and quirks.
  `elan_i2c_lookup_quirks()` and `elan_get_fwinfo()` encode model/IC-specific behavior for wakeup and firmware geometry/page sizing.
  Sysfs groups expose product/fw/sample/IAP versions, checksum, mode, calibration, firmware update, and baseline capture.
- Dependencies:
  Calls through `data->ops` for all transport-specific operations.
  Uses regulator, firmware, PM wake IRQ, input MT, IRQ, completion, property, and sysfs kernel subsystems.
- Integration role:
  Chooses transport backend at probe time based on adapter capabilities, then performs common init/query/setup and registers one or two input devices (`Elan Touchpad`, optional `Elan TrackPoint`).
  Owns the firmware update sequence, including signature validation and reinitialization after update.
- Behavior highlights:
  Initialization flow is probe -> transport init -> query product/fw info -> query geometry/resolution/traces -> setup input devices -> register IRQ and inputs.
  `elan_query_device_parameters()` prefers firmware properties from ACPI/DT but falls back to device queries.
  Firmware update validates a trailing firmware signature, disables IRQs, programs pages from boot-page boundary onward, waits for reset, then verifies checksum.
  ISR demultiplexes touchpad vs trackpoint reports by report ID and supports both normal and high-precision absolute reports.
  Suspend either puts the device to sleep as a wakeup source or fully powers/regulator-disables it.
- Risks:
  Firmware update logic depends on correct `fw_validpage_count`, `fw_page_size`, and signature address derived from IC/IAP versions.
  The code uses cached metadata such as `report_len`, `pressure_adjustment`, and `report_features`; bad transport answers propagate widely.
  Resume path conditionally skips reset for quick-wakeup quirks, so devices with inaccurate quirk matching may resume unreliably.
- Study notes:
  This file is policy-heavy; most interesting transport differences are abstracted out.
  Baseline acquisition and calibration temporarily set calibration mode and disable IRQs, mirroring the firmware-update pattern of serialized device access.

## `sources/bpf-next/drivers/input/mouse/elan_i2c_i2c.c`
Purpose: Raw-I2C transport backend for Elan touchpads, implementing command/read/write primitives, device discovery, information queries, IAP firmware-update operations, and report retrieval.

- Important symbols/config:
  `ETP_I2C_*` constants define the raw 16-bit command/register map.
  `elan_i2c_read_block()` and `elan_i2c_write_cmd()` are the core low-level helpers around `i2c_transfer`.
  Firmware update support includes flash key setup, IAP mode switching, IAP page-size negotiation, page writes with per-page checksum trailers, and explicit reset completion handling.
- Dependencies:
  Implements the `elan_transport_ops` contract from `elan_i2c.h`.
  Uses completion signaling from the core during firmware-reset handling.
- Integration role:
  Supplies `elan_i2c_ops`, the richer backend used when full I2C functionality is available.
  Supports baseline reads, report descriptors, high-precision report lengths, and complete firmware flashing lifecycle.
- Behavior highlights:
  Initialization resets the device, reads a reset ACK, then fetches device and report descriptors.
  Version/product/checksum/max/resolution/trace queries map directly onto 16-bit command reads.
  `elan_i2c_prepare_fw_update()` verifies/enters IAP mode, optionally configures IAP type for larger pages, and confirms the flash password.
  `elan_i2c_finish_fw_update()` re-enables IRQs, triggers reset, waits for completion, then re-disables IRQs after the reset ACK path.
- Risks:
  Firmware update path is timing-sensitive and assumes specific reset/ACK behavior.
  Some command parsing varies by `pattern`; older pattern-0 devices follow different version/IC-type semantics.
  `elan_i2c_get_pattern()` treats `0xFFFF` as “old pattern 0”, which is a protocol-specific fallback that may mask other failures.
- Study notes:
  Compared with SMBus, this backend has fuller protocol coverage and supports larger, direct report reads.
  The firmware writer embeds checksum bytes after each page payload rather than using a separate command.

## `sources/bpf-next/drivers/input/mouse/elan_i2c_smbus.c`
Purpose: SMBus transport backend for Elan touchpads, implementing a reduced command set, block-based report retrieval, and SMBus-compatible firmware update primitives.

- Important symbols/config:
  `ETP_SMBUS_*` constants define the SMBus command map.
  Initialization expects a fixed 5-byte hello packet of `0x55` bytes before enabling the touchpad.
  Firmware update uses block writes split into two half-page transfers due to SMBus transfer-size limits.
- Dependencies:
  Implements the same `elan_transport_ops` interface as the I2C backend.
  Uses only SMBus byte/block helpers, not raw `i2c_transfer`.
- Integration role:
  Supplies `elan_smbus_ops` for adapters without full I2C support but with the necessary SMBus capabilities.
  Core logic remains unchanged because this file matches the same ops surface.
- Behavior highlights:
  Several operations are simplified relative to raw I2C: `power_control()` is a no-op, `get_pattern()` always returns 0, and firmware-finish handling has no special reset-completion logic.
  Report retrieval reads from `ETP_SMBUS_PACKET_QUERY`, with a special short length for `ETP_TP_REPORT_ID2`.
  SMBus firmware flashing requires explicit flash-key setup, password write/readback, reset, and two-step half-page programming.
- Risks:
  Capability is visibly narrower than the I2C backend; some semantics are approximated rather than queried (`power_control`, `pattern`, pressure adjustment).
  Endianness differs from the I2C backend for several reads (`be16_to_cpup` vs `le16_to_cpup`), so mixing assumptions across transports would be dangerous.
  Fixed pattern 0 and limited packet space mean newer high-precision/report-feature combinations may not map cleanly.
- Study notes:
  This backend is intentionally conservative and shaped by SMBus protocol limits.
  The core’s transport abstraction is validated here: the same higher-level driver can tolerate major differences in capability and implementation detail.
