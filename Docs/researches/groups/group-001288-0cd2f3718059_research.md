## `sources/bpf-next/drivers/firewire/sbp2.c`
- Purpose: Linux FireWire SBP-2 transport driver that exposes IEEE-1394 storage targets as SCSI devices, handling login/reconnect/logout, ORB submission, status writes, DMA mapping, and SCSI queueing.
- Important symbols/config: module params `exclusive_login` and `workarounds`; core state structs `sbp2_target`, `sbp2_logical_unit`, `sbp2_orb`, `sbp2_management_orb`, `sbp2_command_orb`; workaround flags such as `SBP2_WORKAROUND_128K_MAX_TRANS`, `FIX_CAPACITY`, `POWER_CONDITION`; `sbp2_workarounds_table` hardcodes bridge-specific quirks.
- Dependencies/integration: binds as `fw_driver` via `sbp2_driver`; consumes FireWire core (`fw_send_request`, address handlers, bus generations), SCSI midlayer (`scsi_host_alloc`, `__scsi_add_device`, `queuecommand`, error handler), and DMA/scatterlist APIs for ORB and page-table transport.
- Risks: heavy concurrency around bus resets and ORB completion ordering; generation/node_id memory barriers are correctness-critical; timeout/cancel paths can race with status writes; `__scsi_add_device()` during reset is explicitly called out as fragile; quirk selection can alter device behavior materially.
- Study notes: trace `sbp2_probe` → unit/LUN scan → delayed `sbp2_login`; then `sbp2_scsi_queuecommand` → `sbp2_map_scatterlist` → `sbp2_send_orb` → `complete_command_orb`; reset recovery flows through `sbp2_update`, `sbp2_conditionally_block`, `sbp2_reconnect`, and `sbp2_remove`.

## `sources/bpf-next/drivers/firewire/self-id-sequence-helper-test.c`
- Purpose: KUnit coverage for FireWire self-ID sequence helper routines, validating sequence enumeration and port-status extraction/mutation.
- Important symbols/config: tests `test_self_id_sequence_enumerator_valid`, `..._invalid`, and `test_self_id_sequence_get_port_status`; uses `self_id_sequence_enumerator_next`, `self_id_sequence_get_port_capacity`, `..._get_port_status`, `..._set_port_status`.
- Dependencies/integration: depends on KUnit and local FireWire PHY packet helper declarations from `phy-packet-definitions.h`; this is pure test code, not runtime driver logic.
- Risks: coverage is narrow and table-driven; it checks specific encodings and one invalid case, but not broad fuzzing, malformed partial sequences, or boundary conditions beyond the provided layouts.
- Study notes: the last test is also a round-trip invariant check, reconstructing `quadlets` into `expected`, which is useful for understanding how port bits are packed across chained self-ID quadlets.

## `sources/bpf-next/drivers/firewire/uapi-test.c`
- Purpose: KUnit ABI guardrail for FireWire userspace-visible struct layouts from `linux/firewire-cdev.h`.
- Important symbols/config: validates `sizeof` and `offsetof` for `fw_cdev_event_response`, `fw_cdev_event_request3`, `fw_cdev_event_response2`, and `fw_cdev_event_phy_packet2`; explicitly handles `CONFIG_X86_32` alignment difference for `fw_cdev_event_response`.
- Dependencies/integration: directly protects UAPI compatibility for the FireWire character-device interface; failures indicate ABI drift that could break userspace.
- Risks: only covers a subset of exported structs and assumes fixed offsets are the compatibility contract; architecture-specific expectations are explicit only for one structure.
- Study notes: useful as a quick map of which FireWire UAPI additions are considered stable enough to pin (`request3`, `response2`, `phy_packet2` all noted as added in v6.5).

## `sources/bpf-next/drivers/firmware/Kconfig`
- Purpose: top-level Kconfig menu for firmware-related drivers and protocol stacks.
- Important symbols/config: defines many selectable firmware features including `ARM_SCPI_PROTOCOL`, `ARM_SDE_INTERFACE`, `EDD`, `FIRMWARE_MEMMAP`, `DMIID`, `ISCSI_IBFT`, `RASPBERRYPI_FIRMWARE`, `FW_CFG_SYSFS`, `SYSFB_SIMPLEFB`, `TI_SCI_PROTOCOL`, `TURRIS_MOX_RWTM`; pulls in submenus via `source`.
- Dependencies/integration: acts as the feature gate for corresponding objects in `drivers/firmware/Makefile` and nested subdirectories like `arm_ffa/`, `arm_scmi/`, `efi/`, `psci/`.
- Risks: configuration coupling is significant; several options alter boot/runtime behavior, sysfs ABI, or secure-monitor usage. Some defaults are architecture-specific or conditional, so build/runtime matrix matters.
- Study notes: this file is the control-plane entry point for the later `arm_ffa` and `arm_scmi` code; track symbol names here first when analyzing reachability.

## `sources/bpf-next/drivers/firmware/Makefile`
- Purpose: build manifest for firmware drivers.
- Important symbols/config: `obj-$(CONFIG_...)` lines map Kconfig symbols to compilation units; notable entries include `arm_scpi.o`, `arm_sdei.o`, `qemu_fw_cfg.o`, `ti_sci.o`, `turris-mox-rwtm.o`; always-recursed subdirs via `obj-y += arm_ffa/ arm_scmi/ ...`.
- Dependencies/integration: encodes the translation from Kconfig enablement to linked objects and subdirectory traversal.
- Risks: the unusual filename `thead,th1520-aon.o` is intentional build naming and ABI-relevant for object/module identity; subdir `obj-y` means those directories are always visited, with internal gating handled beneath.
- Study notes: pair with the top-level `Kconfig` to understand what is merely discoverable versus actually compiled.

## `sources/bpf-next/drivers/firmware/arm_ffa/Kconfig`
- Purpose: Kconfig for the Arm FF-A transport stack.
- Important symbols/config: `ARM_FFA_TRANSPORT` is the main tristate gated on `OF` and `ARM64`; hidden `ARM_FFA_SMCCC` defaults on with `HAVE_ARM_SMCCC_DISCOVERY`.
- Dependencies/integration: determines whether the FF-A bus/core/module objects are built and whether the SMCCC transport backend is included.
- Risks: ARM64-only and OF-dependent in this snapshot, so code paths assume a narrow platform set; transport availability hinges on SMCCC discovery support.
- Study notes: `ARM_FFA_SMCCC` is not user-facing but materially changes `common.h` behavior and whether `ffa_transport_init()` resolves.

## `sources/bpf-next/drivers/firmware/arm_ffa/Makefile`
- Purpose: composes the FF-A stack into split objects.
- Important symbols/config: `ffa-core.o` aggregates `bus.o`; `ffa-module.o` aggregates `driver.o` plus optional `smccc.o`; both are built under `CONFIG_ARM_FFA_TRANSPORT`.
- Dependencies/integration: the split suggests the bus/core and driver/transport pieces are linked separately but enabled together.
- Risks: naming is easy to misread: `ffa-transport-$(CONFIG_ARM_FFA_SMCCC)` populates transport backend pieces, but `ffa-module-objs` currently references `$(ffa-transport-y)`, so correctness depends on Kbuild variable expansion conventions here.
- Study notes: useful for locating which files own bus registration versus firmware-call plumbing.

## `sources/bpf-next/drivers/firmware/arm_ffa/bus.c`
- Purpose: implements the `arm_ffa` Linux bus, FF-A device registration, matching, uevents, sysfs attributes, and driver registration helpers.
- Important symbols/config: `ffa_bus_type`; matching in `ffa_device_match`; UUID-null special handling for FF-A v1.0; exported helpers `ffa_driver_register`, `ffa_device_register`, `ffa_devices_unregister`, `ffa_device_is_valid`.
- Dependencies/integration: depends on public FF-A types from `linux/arm_ffa.h`; devices registered here are later populated by `driver.c` partition discovery and consumed by FF-A client drivers.
- Risks: `ffa_device_is_valid()` walks the bus and does raw pointer comparison, so device lifetime/refcount discipline matters; UUID-null handling intentionally broad-matches and relies on notifier fixup later.
- Study notes: follow `ffa_device_register()` for object lifetime and `ffa_bus_notifier` in `driver.c` for the FF-A v1.0 UUID workaround completion.

## `sources/bpf-next/drivers/firmware/arm_ffa/common.h`
- Purpose: small shared header for FF-A bus/driver/transport code.
- Important symbols/config: `ffa_value_t` aliases SMCCC register layout; `ffa_fn` defines transport invocation signature; declares `ffa_device_is_valid`, `ffa_device_match_uuid`, and `ffa_transport_init`.
- Dependencies/integration: bridges generic FF-A code to ARM SMCCC transport when `CONFIG_ARM_FFA_SMCCC` is set; otherwise `ffa_transport_init()` is an inline `-EOPNOTSUPP`.
- Risks: transport availability is compile-time hidden behind the inline stub, so callers must handle `-EOPNOTSUPP` cleanly.
- Study notes: this header marks the hard boundary between FF-A core logic and conduit-specific firmware-call mechanics.

## `sources/bpf-next/drivers/firmware/arm_ffa/driver.c`
- Purpose: main Arm FF-A core driver: negotiates firmware version, maps RX/TX buffers, discovers partitions, exposes FF-A ops, handles direct/indirect messaging, memory share/lend/reclaim, and notification/IRQ plumbing.
- Important symbols/config: global `drv_info`; version gates `FFA_DRIVER_VERSION`/`FFA_MIN_VERSION`; large exported ops table `ffa_drv_ops`; partition discovery via `ffa_partition_probe`; notification machinery via `ffa_notification_*`, notifier hash, per-CPU IRQ workqueue; init path `ffa_init`, exit path `ffa_exit`.
- Dependencies/integration: consumes `invoke_ffa_fn` from transport, registers `ffa_device`s on `ffa_bus_type`, fills `struct ffa_ops` used by client drivers, and uses ACPI/DT IRQ mapping plus CPU hotplug/percpu IRQ APIs.
- Risks: very stateful code with multiple protocol-version branches, native vs legacy opcodes, RX/TX buffer locking, fragmenting memory descriptors, and notification callback registration. Bugs here can break cross-world messaging or memory delegation semantics. The comment on `MEM_LEND` correctly notes access-safety is partly caller-enforced.
- Study notes: read in layers: initialization/feature probing first, then messaging APIs (`direct_req`, `send2`, `direct_req2`), then memory ops, then notifications/IRQ setup, then partition registration. `ffa_linux_errmap` and helper wrappers centralize firmware error translation.

## `sources/bpf-next/drivers/firmware/arm_ffa/smccc.c`
- Purpose: SMCCC-based FF-A transport backend selector.
- Important symbols/config: `__arm_ffa_fn_smc`, `__arm_ffa_fn_hvc`, `ffa_transport_init`; chooses SMC vs HVC based on `arm_smccc_1_1_get_conduit()`.
- Dependencies/integration: provides the `invoke_ffa_fn` callback consumed by `driver.c`; requires SMCCC v1.2 or later.
- Risks: no fallback beyond `-EOPNOTSUPP`; conduit detection is authoritative, so platform firmware misreporting blocks FF-A entirely.
- Study notes: intentionally minimal; all protocol semantics stay in `driver.c`, this file only abstracts the calling convention.

## `sources/bpf-next/drivers/firmware/arm_scmi/Kconfig`
- Purpose: Kconfig menu for ARM SCMI core, transports, quirks, raw mode, debug counters, vendor subtrees, and SCMI system power control.
- Important symbols/config: `ARM_SCMI_PROTOCOL`; debug/behavior toggles `ARM_SCMI_RAW_MODE_SUPPORT`, `..._COEX`, `ARM_SCMI_DEBUG_COUNTERS`, `ARM_SCMI_QUIRKS`; separate `ARM_SCMI_POWER_CONTROL`.
- Dependencies/integration: controls the protocol bus/core built by `arm_scmi/Makefile`, transport submenus, and whether raw mode suppresses normal device requests.
- Risks: raw mode materially changes bus behavior; `COEX` setting explicitly trades correctness of testing against coexistence with normal stack.
- Study notes: this menu explains several runtime branches visible later in `bus.c` and `common.h`, especially raw-mode rejection of requested devices and optional debug counter codepaths.

## `sources/bpf-next/drivers/firmware/arm_scmi/Makefile`
- Purpose: build manifest for SCMI bus/core, protocol modules, transports, quirks, and power-control driver.
- Important symbols/config: `scmi-core.o` from `bus.o`; `scmi-module.o` aggregates `driver.o`, `notify.o`, optional `quirks.o`, optional `raw_mode.o`, transport helpers, and protocol implementations including `base.o`, `clock.o`, `perf.o`, `power.o`, etc.
- Dependencies/integration: split mirrors SCMI architecture: bus/core separate from protocol implementations; recurses into `transports/` and `vendors/imx/`.
- Risks: protocol list here is the practical surface area compiled into `scmi-module.o`; symbol reachability depends on both top-level `CONFIG_ARM_SCMI_PROTOCOL` and per-file internal registration macros.
- Study notes: for this subset, `base.o` and `clock.o` are active protocol implementations; other listed protocol files are outside the prompt and should not be inferred.

## `sources/bpf-next/drivers/firmware/arm_scmi/base.c`
- Purpose: SCMI Base protocol implementation, covering revision/vendor discovery, protocol enumeration, agent discovery, and Base error notification support.
- Important symbols/config: supported version `0x20001`; commands `BASE_DISCOVER_*`, `BASE_NOTIFY_ERRORS`; payload structs for attributes, agent discovery, and error notification; event setup via `base_events`, `base_event_ops`, `base_protocol_events`; registration via `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER`.
- Dependencies/integration: uses generic SCMI protocol/xfer interfaces from `scmi_protocol_handle`; fills `scmi_revision_info`; hooks into notification framework with custom report decoding for `SCMI_EVENT_BASE_ERROR_EVENT`.
- Risks: `BASE_DISCOVER_LIST_PROTOCOLS` parsing has defensive checks for truncated or malformed replies; variable-size Base error payload processing trusts `payld_sz` bounds and can expose firmware misbehavior quickly.
- Study notes: `scmi_base_protocol_init()` is the key flow: fetch attributes, vendor strings, impl version, implemented protocol list, then optionally enumerate agent names for debug logging.

## `sources/bpf-next/drivers/firmware/arm_scmi/bus.c`
- Purpose: SCMI protocol bus layer plus dynamic SCMI device request/create/destroy infrastructure used by SCMI protocol drivers and core enumeration.
- Important symbols/config: `scmi_bus_type`; global requested-device registry (`scmi_requested_devices`, notifier head `scmi_requested_devices_nh`); `scmi_protocol_device_request/unrequest`; device lifecycle helpers `scmi_device_create`, `scmi_device_destroy`, `__scmi_device_create/destroy`; uniqueness guard `scmi_syspower_registered`.
- Dependencies/integration: ties SCMI drivers to discovered protocol instances, exposes sysfs attributes (`protocol_id`, `name`, `modalias`), and coordinates with raw mode config through `CONFIG_ARM_SCMI_RAW_MODE_SUPPORT`.
- Risks: duplicate request prevention and device creation race avoidance are central; system-power protocol is globally singleton by atomic guard; deferred probing happens if `scmi_dev->handle` is absent.
- Study notes: the key design is two-stage: drivers request protocol/name pairs globally, then each SCMI instance creates matching child devices later. This file is the dynamic bus-management backbone, not a transport implementation.

## `sources/bpf-next/drivers/firmware/arm_scmi/clock.c`
- Purpose: SCMI Clock protocol implementation with clock discovery, rate enumeration, rate set/get, enable/disable, parent selection, OEM config, permissions, and event notification handling.
- Important symbols/config: supported version `0x30000`; large command enum (`CLOCK_ATTRIBUTES`, `CLOCK_DESCRIBE_RATES`, `CLOCK_RATE_SET`, `CLOCK_PARENT_SET`, `CLOCK_CONFIG_GET`, etc.); state carriers `clock_info` and `scmi_clock_info`; protocol ops table `clk_proto_ops`; event tables `clk_events`/`clk_event_ops`.
- Dependencies/integration: built on generic SCMI xfer/iterator helpers, notification framework, and optional quirk framework (`SCMI_QUIRK(clock_rates_triplet_out_of_spec, ...)`); exports behavior through SCMI protocol registration macro.
- Risks: firmware response parsing is nuanced: discrete vs triplet rates, async set-rate completion, protocol-version-dependent config formats, parent permission checks, and extended-name/extended-config discovery. A malformed clock-rate descriptor can corrupt interpretation if checks are wrong.
- Study notes: initialization sequence is `scmi_clock_protocol_attributes_get` → allocate clock array → per-clock `scmi_clock_attributes_get` → `scmi_clock_describe_rates_get`; for v3+ it swaps in v2 config get/set helpers and optional parent/permission support.

## `sources/bpf-next/drivers/firmware/arm_scmi/common.h`
- Purpose: shared SCMI core header defining error translation, message header packing, transport abstractions, debug counters, notification hooks, and device/bus helper declarations.
- Important symbols/config: `scmi_error_codes` with `scmi_linux_errmap`; SCMI header bitfield helpers (`pack_scmi_header`, `unpack_scmi_header`, `MSG_XTRACT_*`); bus/device APIs; transport descriptors `scmi_transport_ops`, `scmi_desc`, `scmi_transport`; shared-memory and message-operation vtables; `DEFINE_SCMI_TRANSPORT_DRIVER` macro.
- Dependencies/integration: everything in the SCMI subtree depends on this contract; it is the glue between core protocol logic, transports, notification subsystem, and bus/device creation.
- Risks: ABI between SCMI core and transports is largely encoded here; incorrect assumptions about polling capability, max message size, or notification routing would cascade broadly. The static error map assumes contiguous negative firmware codes.
- Study notes: start here when mapping SCMI architecture. It shows the layering explicitly: protocol bus, protocol acquire/release, transport channels, raw xfers, debug accounting, shared-memory/message transport helpers, and generated transport-driver scaffolding.
