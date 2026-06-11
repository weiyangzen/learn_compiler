## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_hwmon.c`
- Purpose: builds `hwmon` sysfs exposure for Mellanox switch ASIC, fan, module, and gearbox telemetry. It also tracks hot-pluggable line card sensor sets through the linecard event callback API.
- Important symbols: `struct mlxsw_hwmon_dev` is the per-board / per-linecard state container; `struct mlxsw_hwmon_attr` binds a sysfs attribute to a logical sensor index; `mlxsw_hwmon_attr_add()` synthesizes sysfs names and handlers; `mlxsw_hwmon_*_show/store()` translate sysfs reads/writes into register transactions.
- Configuration/layout: hard caps are compiled in with `MLXSW_HWMON_*_MAX_COUNT` and a precomputed `MLXSW_HWMON_ATTR_COUNT`; line cards are stored in a flex-array in `struct mlxsw_hwmon`.
- Dependencies: heavily depends on register helpers from `core.h` / `core_env.h` such as `mlxsw_reg_query()`, `mlxsw_reg_write()`, `mlxsw_reg_mtmp_*`, `mlxsw_reg_mfcr_*`, `mlxsw_reg_mgpir_*`, and `mlxsw_env_module_temp_thresholds_get()`. Uses Linux `hwmon` and sysfs APIs.
- Integration role: initialized by `mlxsw_hwmon_init()`, which probes baseboard sensors/fans/modules/gearboxes, registers one hwmon device named `mlxsw`, and subscribes to `mlxsw_linecards_event_ops` so additional hwmon devices appear for active line cards.
- Risks: attribute count safety depends on the hard maximums matching hardware reality; linecard teardown only resets `attrs_count`, so correctness relies on unregister fully removing old sysfs state; sensor index remapping in `mlxsw_hwmon_get_attr_index()` and gearbox modulo arithmetic is subtle and easy to regress.
- Study notes: module temperatures use different register paths for value vs. fault/threshold data (`MTMP`, `MTBR`, `core_env` thresholds). “Main board sensor 0 is ASIC” numbering is intentionally mirrored onto line cards by seeding `sensor_count = 1` in the linecard activation path.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_linecard_dev.c`
- Purpose: exposes a provisioned line card as an `auxiliary_device`, then binds an auxiliary driver that creates a nested `devlink` instance for per-linecard info and firmware flashing.
- Important symbols: `struct mlxsw_linecard_bdev` ties together the auxiliary device, parent `mlxsw_linecard`, and allocated `mlxsw_linecard_dev`; `mlxsw_linecard_bdev_add()/del()` manage the lifetime; `mlxsw_linecard_bdev_probe()/remove()` allocate and free the nested `devlink`.
- Dependencies: Linux `auxiliary_bus`, `ida`, `devlink`, and `core.h`. Calls back into linecard core through `mlxsw_linecard_devlink_info_get()` and `mlxsw_linecard_flash_update()`.
- Integration role: this is the bridge between generic linecard state in `core_linecards.c` and user-facing devlink operations. `mlxsw_linecard_driver_register()` registers a global auxiliary driver, while individual linecards are instantiated dynamically by `mlxsw_linecard_bdev_add()`.
- Risks: `devlink_register(devlink)` return value is ignored in probe, so a registration failure path is not handled here. Lifetime is split across auxiliary release and devlink remove, so ordering assumptions must stay aligned.
- Study notes: only provisioned line cards get an auxiliary device; unprovisioned ones intentionally have no nested devlink surface.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_linecards.c`
- Purpose: implements linecard lifecycle management: INI bundle discovery/parsing, devlink linecard operations, state transitions from hardware events, flashable device discovery, and fan-out notification to other subsystems.
- Important symbols: `struct mlxsw_linecard_ini_file` describes one binary INI image; `struct mlxsw_linecard_types_info` owns the parsed firmware bundle; `mlxsw_linecards_event_ops_register()/unregister()` provide a subscription mechanism for modules like hwmon, thermal, and minimal driver; `mlxsw_linecard_status_process()` is the core state machine.
- Configuration/protocol: INI bundle file format is documented inline with magic `"NVLCINI+"`; filenames are firmware-revision keyed via `mellanox/lc_ini_bundle_%u_%u.bin`. Timeouts and polling for state changes are controlled by `MLXSW_LINECARD_STATUS_EVENT_TO`, `MLXSW_LINECARD_INI_WAIT_RETRIES`, and `MLXSW_LINECARD_INI_WAIT_MS`.
- Dependencies: uses mlxsw register wrappers for `MDDQ`, `MDDT`, `MBCT`, `MDDC`, `MGIR`, and `MGPIR`; firmware flashing uses `mlxfw`; control plane surfacing uses `devlink`; event delivery comes from mlxsw trap listeners and IRQ handler registration.
- Integration role: central linecard coordinator. It creates devlink linecard objects, enables slot event delivery, reacts to trap/IRQ notifications, provisions/unprovisions cards, exposes type choices from the INI bundle, and notifies subscribers on active/inactive transitions.
- Risks: several paths deliberately collapse malformed or missing INI bundle handling to “provisioning unavailable” rather than hard failure, which is operationally forgiving but can mask packaging issues. The provisioning state machine mixes async events, timeout work, and direct polling; ordering bugs here would create stuck or partially visible linecards.
- Study notes: `mlxsw_linecard_device_info_update()` only exposes the first flashable device and warns once if more exist. Event subscription immediately replays current active state on register and current inactive state on unregister, which matters for consumers assuming edge-triggered semantics only.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_thermal.c`
- Purpose: registers Linux thermal zones and cooling devices for ASIC, module, and gearbox temperatures, with dynamic expansion to active line cards.
- Important symbols: `struct mlxsw_thermal` is the root object; `struct mlxsw_thermal_module` models a module or gearbox thermal zone; `struct mlxsw_thermal_cooling_device` wraps PWM-controlled fan channels; `mlxsw_thermal_*_temp_get()` query hardware temperatures; `mlxsw_thermal_set_cur_state()` writes PWM duty.
- Configuration: hard-coded trip templates in `default_thermal_trips` and `default_thermal_module_trips`; cooling mappings are in `default_cooling_states`; poll interval switches between `MLXSW_THERMAL_POLL_INT` and `MLXSW_THERMAL_SLOW_POLL_INT` based on `bus_info->low_frequency`.
- Dependencies: Linux thermal framework, `core.h`, `core_env.h`, and the same linecard event API used by hwmon. Uses `MFCR`, `MFSC`, `MFSL`, `MTMP`, and `MGPIR` registers.
- Integration role: one global thermal zone named `mlxsw` covers ASIC temperature, separate thermal zones are created per module / gearbox, and fan PWM channels are exported as cooling devices named `mlxsw_fan`. Linecard hotplug adds/removes thermal zones dynamically.
- Risks: `mlxsw_thermal_set_cur_state()` clamps to a minimum state of 2, so callers cannot actually command “off” even though max/min state API exposes `0..10`; external cooling device binding is allowed by type string match alone for `"mlxreg_fan"` and `"emc2305"`.
- Study notes: module and gearbox zones reuse the same thermal binding model as ASIC zones but differ in trip defaults. Main-board and linecard objects share the same flex-array layout pattern as hwmon.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/emad.h`
- Purpose: defines EMAD frame/TLV protocol constants used for in-band register and control messaging.
- Important symbols: max frame/retry limits (`MLXSW_EMAD_MAX_FRAME_LEN`, `MLXSW_EMAD_MAX_RETRY`), Ethernet header constants, TLV type enums, OP TLV class/method/status enums, and `mlxsw_emad_op_tlv_status_str()` for human-readable status text.
- Dependencies: standalone header with only scalar protocol definitions; no code generation macros or external structures beyond `u8`.
- Integration role: ABI/specification header for EMAD packet construction/parsing elsewhere in the driver stack.
- Risks: literal MAC addresses and ethertype are protocol constants, so changes here would be ABI-breaking. The status-to-string helper returns mutable `char *` even though it points to static strings.
- Study notes: OP TLV uses lengths in units of `u32`, not bytes. Status `MESSAGE_RECEIPT_ACK` explicitly implies retransmit behavior.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/i2c.c`
- Purpose: implements the mlxsw bus backend over Mellanox’s I2C mailbox interface, including command transport, mailbox discovery, and optional IRQ-driven event delivery.
- Important symbols: `struct mlxsw_i2c` stores mailbox geometry, core pointer, bus info, block size, and IRQ state; `mlxsw_i2c_cmd()` is the central command path; `mlxsw_i2c_write_cmd()` / `mlxsw_i2c_write_init_cmd()` manipulate command interface registers; `mlxsw_i2c_get_mbox()` discovers local mailbox offsets after an immediate `QUERY_FW`.
- Configuration/protocol: many constants define ASIC I2C register layout and mailbox transfer constraints (`MLXSW_I2C_CIR2_BASE`, `MLXSW_I2C_MBOX_*`, `MLXSW_I2C_BLK_*`, timeout/retry values). Fast-path IRQ defaulting only applies to slave address `0x37`.
- Dependencies: Linux I2C core, IRQ/workqueue APIs, mlxsw command/core/resources layers, and optional `mlxreg` hotplug platform data.
- Integration role: registers a `struct mlxsw_bus` named `"i2c"` whose `cmd_exec` uses chunked mailbox reads/writes and whose event path schedules `mlxsw_core_irq_event_handlers_call()` from an IRQ work item.
- Risks: command serialization is coarse-grained with one mutex around the whole mailbox; transient I2C short transfers are retried in ad hoc loops. The code treats “write transaction” and “initialization query with immediate output” as two different wire paths, so mailbox assumptions must stay aligned with firmware behavior.
- Study notes: there is no data packet TX/RX implementation on I2C (`skb_transmit_busy()` always false, `skb_transmit()` returns 0), so this backend is control-plane only. Probe bootstraps the device by issuing `QUERY_FW` before the core exists, specifically to obtain mailbox offsets.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/i2c.h`
- Purpose: tiny build-time wrapper around I2C driver registration helpers.
- Important symbols: `mlxsw_i2c_driver_register()` / `mlxsw_i2c_driver_unregister()`, either declared normally or stubbed depending on `CONFIG_MLXSW_I2C`.
- Dependencies: Linux I2C headers and Kconfig symbol `CONFIG_MLXSW_I2C`.
- Integration role: lets higher-level drivers such as `minimal.c` conditionally bind to the common mlxsw I2C transport without littering call sites with preprocessor guards.
- Risks: disabled-build stub returns `-ENODEV`, so callers need to handle that as a configuration outcome rather than transport failure.
- Study notes: unlike the PCI stub, the disabled I2C registration path is a hard negative result.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/item.h`
- Purpose: generic field-accessor framework for packed mlxsw command/register layouts, generating typed get/set helpers from offset/bit metadata.
- Important symbols: `struct mlxsw_item` captures byte offset, per-index stepping, shift, width, and special handling; `__mlxsw_item_get{8,16,32,64}()` and matching setters do endian-aware extraction/insertion; macro families `MLXSW_ITEM*`, `MLXSW_ITEM*_INDEXED`, `MLXSW_ITEM_BUF*`, `MLXSW_ITEM_BIT_ARRAY` emit static descriptors plus inline helpers.
- Dependencies: Linux endian/bit helpers and string functions. This header is consumed broadly by protocol-layout headers such as `pci_hw.h`.
- Integration role: foundational binary-tooling layer. It turns register schemas into readable helper names and centralizes bounds/alignment checks for ABI field access.
- Risks: misuse is caught with `BUG()` in offset/type-size mismatch cases, so bad metadata is a kernel-crashing bug, not a recoverable error. Bit-array indexing logic is big-endian oriented and nontrivial.
- Study notes: `no_real_shift` is an escape hatch for fields whose encoded bits are already pre-shifted. `MLXSW_ITEM32_LP` is a specialized helper for split local-port fields.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/minimal.c`
- Purpose: a stripped-down mlxsw driver that exposes transceiver modules as Ethernet netdevs and ethtool EEPROM/power/reset controls, primarily over I2C.
- Important symbols: `struct mlxsw_m` holds core/bus pointers, base MAC, slot/module topology, and per-slot module-to-port mappings; `struct mlxsw_m_port` carries local port and module identity; `mlxsw_m_ports_module_map()` derives slot/module ownership from `PMLP`; `mlxsw_m_port_create()` creates netdevs and links them to mlxsw core ports.
- Configuration: firmware compatibility floor is fixed by `mlxsw_m_fw_rev` (`minor 2000`, `subminor 1886`). Slot/module topology is inferred from `MGPIR`; linecards are tracked with flexible `module_to_port[]` arrays.
- Dependencies: netdev/ethtool APIs, mlxsw core, environment helpers (`mlxsw_env_*`), and the common I2C transport registration wrapper.
- Integration role: acts as a small top-level mlxsw driver implementation (`struct mlxsw_driver`) plus an I2C module driver. It registers for linecard active/inactive callbacks so ports appear and disappear with slot state.
- Risks: module mapping logic assumes one representative local port per module cluster and skips repeated modules via `last_module`; wrong `PMLP` semantics would lead to missing or duplicated ports. Slot activity bookkeeping is separate from core linecard state and must stay synchronized through callbacks.
- Study notes: module numbering passed to user-facing ethtool helpers is slot-aware, and MAC addresses are generated from `PPAD` plus module/slot-derived offsets rather than being individually queried.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci.c`
- Purpose: full mlxsw PCI transport/backend implementing device reset, firmware/config resource negotiation, DMA mailbox commands, async TX/RX queues, MSI-X event handling, timestamp extraction, and packet I/O integration with the core.
- Important symbols: `struct mlxsw_pci` is the transport root; `struct mlxsw_pci_queue` and `struct mlxsw_pci_queue_elem_info` model SDQ/RDQ/CQ/EQ rings; `mlxsw_pci_aqs_init()` provisions all async queues; `mlxsw_pci_cmd_exec()` drives the command interface registers; `mlxsw_pci_skb_transmit()` posts packet WQEs; `mlxsw_pci_napi_poll_cq_rx()/tx()` service completions.
- Configuration/protocol: queue topology and sizes are validated against hardware-reported AQ capabilities; reset flow chooses between PCI reset and software reset based on `MCAM`; CQE version selection is resource-driven and affects parsing behavior; bus features advertise `MLXSW_BUS_F_TXRX | MLXSW_BUS_F_RESET`.
- Dependencies: PCI, DMA, NAPI, page_pool, skbuff, mlxsw command/core/resources/port/txheader layers, and binary layout helpers in `pci_hw.h`.
- Integration role: primary high-performance backend. It registers a `struct mlxsw_bus` named `"pci"`, provides packet transport and clock reads, negotiates config profile settings, maps firmware area pages, and reconnects cleanly across PCI reset callbacks.
- Risks: many moving parts depend on precise producer/consumer and owner-bit semantics; queue init/fini ordering is delicate. Error handling is extensive but still assumes firmware-reported queue shapes exactly match compiled constants. Reset/reprobe logic re-registers the core from PCI error handlers, so lifetime bugs here would be severe.
- Study notes: RX uses page_pool-backed multi-page SG assembly sized from MTU, while TX maps up to `MLXSW_PCI_WQE_SG_ENTRIES` fragments and linearizes if necessary. CQE v2 unlocks extra metadata such as timestamps, mirror reason, ACL cookie index, and sampled/mirrored TX-port information.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci.h`
- Purpose: public PCI transport header with supported device IDs and registration wrappers.
- Important symbols: Mellanox Spectrum family PCI IDs and `mlxsw_pci_driver_register()/unregister()`, real or stubbed depending on `CONFIG_MLXSW_PCI`.
- Dependencies: Linux PCI headers and `CONFIG_MLXSW_PCI`.
- Integration role: shared entry point for higher-level mlxsw chip drivers to attach to the common PCI transport.
- Risks: disabled-build stub `mlxsw_pci_driver_register()` returns `0`, unlike I2C’s `-ENODEV`; callers must understand that “success” here can mean “PCI transport compiled out”.
- Study notes: supported IDs cover Spectrum through Spectrum-4 only in this visible subset.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/pci_hw.h`
- Purpose: hardware layout/spec header for mlxsw PCI register space, queue descriptor formats, CQE/EQE parsing helpers, and constants shared by the PCI transport.
- Important symbols: BAR/register offsets (`MLXSW_PCI_CIR_*`, doorbells, reset readiness), queue geometry constants, WQE field accessors, `enum mlxsw_pci_cqe_v`, and a large set of CQE/EQE accessors generated via `item.h`.
- Dependencies: `item.h` plus Linux bit helpers.
- Integration role: ABI/binary schema for `pci.c`; all descriptor parsing and construction relies on these generated helpers.
- Risks: this file encodes wire/hardware formats directly. Any bad offset/bit definition corrupts DMA descriptors or misparses completion metadata. The CQE-version abstraction hides format differences but makes mixed-version testing important.
- Study notes: CQE v2 adds mirror metadata and timestamp types, with helpers like `mlxsw_pci_cqe2_time_stamp_sec_get()`. `mlxsw_pci_cqe_item_helpers()` is a compact pattern for version-dispatched field access.

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/port.h`
- Purpose: small shared header for generic port constants and status enums.
- Important symbols: MTU and frame overhead limits, default VID, SWID constants, CPU port ID, `enum mlxsw_port_admin_status`, and `enum mlxsw_reg_pude_oper_status`.
- Dependencies: only basic Linux types.
- Integration role: common semantic constants used across mlxsw port-management code; `pci.c` explicitly uses `MLXSW_PORT_MAX_MTU` to size RX scatter/gather capacity.
- Risks: this is policy and ABI glue rather than logic, so the main risk is silent cross-module inconsistency if duplicated elsewhere.
- Study notes: admin status and operational status are intentionally separate enums; failure state is modeled distinctly from down in operational status.
