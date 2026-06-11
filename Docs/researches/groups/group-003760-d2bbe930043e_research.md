## `sources/bpf-next/include/linux/gpio/driver.h`
- Purpose: primary gpiolib driver-facing header defining `struct gpio_chip`, embedded IRQ support via `struct gpio_irq_chip`, pin-range helpers, registration APIs, and GPIO-device/query helpers.
- Important symbols/config: `gpio_chip` callback surface covers request/free, direction, value IO, config, `to_irq`, debug, pin ranges, timestamping, DT translation; `gpio_irq_chip` adds irqchip/domain hierarchy, parent IRQ mapping, valid-mask handling, nested-threaded/cascaded parent wiring, and saved irq callbacks. Many fields are gated by `CONFIG_GPIOLIB_IRQCHIP`, `CONFIG_IRQ_DOMAIN_HIERARCHY`, `CONFIG_OF_GPIO`, `CONFIG_PINCTRL`, `CONFIG_GPIOLIB`.
- Dependencies/integration: includes IRQ domain/chained IRQ, pinctrl, property/fwnode, cleanup helpers, lockdep, and relies on opaque `gpio_device`/`gpio_desc`. Registration flows through `gpiochip_add_data_with_key()`, `gpiochip_add_data()`, `devm_gpiochip_add_data_with_key()`, and teardown via `gpiochip_remove()`.
- Risks: heavy compile-time feature branching changes semantics substantially; lockdep keys are injected through macros; drivers must honor `can_sleep`, `valid_mask`, and deprecated static `base` behavior; DT/IRQ hierarchy callbacks are ABI-like contracts with gpiolib core.
- Study notes: iteration macros (`for_each_hwgpio*`, `for_each_requested_gpio*`) use cleanup helpers and allocate/free labels per iteration; the stubbed `WARN_ON` fallbacks document unsupported call paths when core configs are off.

## `sources/bpf-next/include/linux/gpio/forwarder.h`
- Purpose: declares an abstraction for building a forwarding GPIO chip backed by existing `gpio_desc` objects.
- Important symbols/config: opaque `struct gpiochip_fwd`; lifecycle via `devm_gpiochip_fwd_alloc()`, `gpiochip_fwd_desc_add()/free()`, `gpiochip_fwd_register()`; forwarding operations mirror normal GPIO chip ops (`*_request`, `*_get_direction`, `*_direction_input/output`, `*_get/set(_multiple)`, `*_set_config`, `*_to_irq`).
- Dependencies/integration: depends on `struct device`, `gpio_desc`, and `gpio_chip`; intended to let a synthetic chip expose selected descriptors at chosen offsets.
- Risks: header exposes only API shape, so ownership/lifetime and locking rules are not visible here; callers must manage descriptor population before register.
- Study notes: `gpiochip_fwd_get_gpiochip()` and `gpiochip_fwd_get_data()` imply the forwarder wraps a real `gpio_chip` plus driver-private data.

## `sources/bpf-next/include/linux/gpio/generic.h`
- Purpose: generic MMIO GPIO helper layer for simple register-mapped controllers.
- Important symbols/config: flag bits like `GPIO_GENERIC_BIG_ENDIAN`, `GPIO_GENERIC_UNREADABLE_REG_SET/DIR`, `GPIO_GENERIC_READ_OUTPUT_REG_SET`, `GPIO_GENERIC_NO_OUTPUT/NO_INPUT`, `GPIO_GENERIC_PINCTRL_BACKEND`; config struct `gpio_generic_chip_config`; runtime struct `gpio_generic_chip` embeds `gpio_chip`, register pointers, read/write callbacks, shadow registers `sdata/sdir`, and `raw_spinlock_t`.
- Dependencies/integration: builds directly on `gpio/driver.h`; drivers initialize with `gpio_generic_chip_init()` and may use wrappers `gpio_generic_chip_set()`, `gpio_generic_read_reg()`, `gpio_generic_write_reg()`.
- Risks: unreadable direction/set registers force shadow-state correctness; endianness and bit-order flags are easy to misconfigure; wrappers warn if ops/callbacks were never populated.
- Study notes: lock guard macros (`DEFINE_LOCK_GUARD_1`) provide scoped locking wrappers around the raw spinlock, which is notable for IRQ-safe register shadow updates.

## `sources/bpf-next/include/linux/gpio/gpio-nomadik.h`
- Purpose: SoC-specific GPIO/pinctrl ABI for Nomadik/DB8500-family hardware.
- Important symbols/config: register offsets (`NMK_GPIO_*`), pull/sleep enums, `struct nmk_gpio_chip` state including cached interrupt/pull/EMI state, alternate-function constants `NMK_GPIO_ALT_*`, PRCM GPIOCR metadata structs, pinctrl description structs (`nmk_function`, `nmk_pingroup`, `nmk_pinctrl_soc_data`).
- Dependencies/integration: ties `gpio_chip`, pinctrl descriptors/groups, platform device, firmware nodes, clocks, debugfs; exposes cross-subsystem helpers used by both gpio and pinctrl implementations (`nmk_gpio_populate_chip()`, `__nmk_gpio_make_output()`, `__nmk_gpio_set_slpm()`).
- Risks: lots of hardware ABI is encoded in constants/bitfields and packed structs; `CONFIG_PINCTRL_*`, `CONFIG_DEBUG_FS`, and `CONFIG_PINCTRL_NOMADIK` alter which entry points/externs exist.
- Study notes: `PRCM_GPIOCR_ALTCX` macro materializes dense alternate-C routing tables; global `nmk_gpio_chips[NMK_MAX_BANKS]` shows pinctrl/gpio code share bank-indexed global state.

## `sources/bpf-next/include/linux/gpio/gpio-reg.h`
- Purpose: tiny API for a register-backed GPIO helper implementation.
- Important symbols/config: `gpio_reg_init()` takes register base, line count/base/label, default direction/output masks, optional names, IRQ domain, and IRQ array; `gpio_reg_resume()` resumes/restores state.
- Dependencies/integration: integrates `device`, `irq_domain`, and returns a ready `gpio_chip *`.
- Risks: the header is minimal; exact register semantics and ownership are external, so callers need implementation knowledge not present here.
- Study notes: unlike `gpio/generic.h`, this exposes a one-shot constructor rather than a public state struct.

## `sources/bpf-next/include/linux/gpio/machine.h`
- Purpose: platform-data GPIO lookup table API for binding consumers to GPIO providers without firmware descriptions.
- Important symbols/config: `enum gpio_lookup_flags` encodes polarity, open-drain/source, persistence, pull settings; `struct gpiod_lookup` and flexible-array `struct gpiod_lookup_table`; helper macros `GPIO_LOOKUP_SINGLE`, `GPIO_LOOKUP`, `GPIO_LOOKUP_IDX`.
- Dependencies/integration: integrates with gpiolib core via `gpiod_add_lookup_table(s)` / `gpiod_remove_lookup_table()`, stubbed out when `CONFIG_GPIOLIB` is off.
- Risks: `key` may be chip label or line name, and line names are explicitly not globally unique; ambiguity resolution is “first match found”.
- Study notes: this is pure registration metadata, not GPIO I/O; useful for studying legacy board files and non-DT/ACPI systems.

## `sources/bpf-next/include/linux/gpio/property.h`
- Purpose: small helper header for expressing GPIO references in property/software-node tables.
- Important symbols/config: `PROPERTY_ENTRY_GPIO()` is an alias to `PROPERTY_ENTRY_REF()` with GPIO-oriented naming; `swnode_gpio_undefined` is an extern sentinel software node.
- Dependencies/integration: builds directly on generic property infrastructure from `<linux/property.h>`.
- Risks: semantics are entirely inherited from property core; this file is just a light alias layer.
- Study notes: valuable as a bridge between GPIO consumer properties and software-node based device modeling.

## `sources/bpf-next/include/linux/gpio/regmap.h`
- Purpose: generic GPIO controller adapter on top of `regmap`.
- Important symbols/config: `struct gpio_regmap_config` supplies parent/regmap/fwnode/label, GPIO counts/names, register base addresses and stride, `ngpio_per_reg`, optional IRQ domain or `regmap_irq_chip`, fixed-direction bitmap, translation callback `reg_mask_xlate`, valid-mask init callback, and driver-private data. Macros `GPIO_REGMAP_ADDR_ZERO` / `GPIO_REGMAP_ADDR()` encode special zero-address handling.
- Dependencies/integration: ties together `regmap`, gpiolib, optional `CONFIG_REGMAP_IRQ`, and optional IRQ domain creation. Public lifecycle is `gpio_regmap_register()`, `gpio_regmap_unregister()`, `devm_gpio_regmap_register()`, and drvdata getter.
- Risks: register-base combination rules are documented here and easy to violate; direction register exclusivity and output/input-only cases are contract-critical.
- Study notes: this is a higher-level alternative to `gpio/generic.h`, favoring abstract register access and optional regmap-irq auto-wiring.

## `sources/bpf-next/include/linux/gpio_keys.h`
- Purpose: platform-data definitions for the `gpio_keys` input driver.
- Important symbols/config: `struct gpio_keys_button` describes key code, GPIO or IRQ wiring, polarity, debounce, wake behavior, disable-ability, axis value, and optional dedicated wake IRQ; `struct gpio_keys_platform_data` groups buttons plus poll interval, autorepeat, enable/disable hooks, and input device name.
- Dependencies/integration: integrates GPIO/IRQ-backed buttons with the input subsystem.
- Risks: header still exposes legacy integer `gpio` and `irq` fields; semantics depend on driver mode (interrupt-driven vs polling).
- Study notes: good example of older Linux board-data style device description.

## `sources/bpf-next/include/linux/gpu_buddy.h`
- Purpose: public API and data layout for a GPU-oriented buddy allocator managing address-space blocks.
- Important symbols/config: allocation flags (`GPU_BUDDY_RANGE_ALLOCATION`, `TOPDOWN`, `CONTIGUOUS`, `CLEAR_ALLOCATION`, `CLEARED`, `TRIM_DISABLE`); `enum gpu_buddy_free_tree` separates clear vs dirty free trees; `struct gpu_buddy_block` packs offset/state/clear/order into `header` and embeds tree/list linkage; `struct gpu_buddy` tracks roots, free trees, chunk size, total size, available bytes, and clear-available bytes.
- Dependencies/integration: depends on rbtree/list/slab primitives; API offers `gpu_buddy_init/fini`, allocate, trim, clear reset, free single/list, and debug print helpers.
- Risks: header bit layout is part of the allocator’s internal ABI; callers own `block->link` only while allocated; locking is explicitly left to users, so misuse can corrupt trees.
- Study notes: inline helpers expose the encoded header format and size math; `GPU_BUDDY_MAX_ORDER` assumes minimum chunk size is 4K.

## `sources/bpf-next/include/linux/greybus.h`
- Purpose: top-level Greybus kernel API, bus integration, and driver registration surface.
- Important symbols/config: Greybus version macros, ID match macros (`GREYBUS_DEVICE`, `GREYBUS_DEVICE_CLASS`), CPort limits, `struct greybus_driver` with `probe`/`disconnect` and id table, helper accessors `greybus_set_drvdata()`/`greybus_get_drvdata()`, registration helpers and `module_greybus_driver()`.
- Dependencies/integration: aggregates most Greybus subsystem headers (`manifest`, `hd`, `svc`, `control`, `module`, `interface`, `bundle`, `connection`, `operation`) and exports bus/device types.
- Risks: this is central glue; many symbols only make sense in-kernel under `__KERNEL__`; version macros are protocol-facing and must stay aligned with the specification.
- Study notes: `cport_id_valid()` shows host-device `num_cports` is authoritative for runtime CPort bounds.

## `sources/bpf-next/include/linux/greybus/bundle.h`
- Purpose: Greybus bundle object definition plus creation/runtime-PM helpers.
- Important symbols/config: `struct gb_bundle` embeds `struct device`, parent `gb_interface`, bundle/class/version IDs, CPort descriptor array, connection list, state array, and interface linkage; private constructors/destructors `gb_bundle_create/add/destroy`.
- Dependencies/integration: sits between interface and connection layers; runtime PM wrappers call standard PM APIs and are no-ops without `CONFIG_PM`.
- Risks: `cport_desc` and `state` ownership/lifecycle are not visible here; PM wrapper `gb_pm_runtime_get_sync()` handles negative return specially and must be paired correctly.
- Study notes: `BUNDLE_ID_NONE` uses `U8_MAX`, indicating IDs are 8-bit manifest-level identifiers.

## `sources/bpf-next/include/linux/greybus/connection.h`
- Purpose: connection object model for Greybus CPorts and transport state.
- Important symbols/config: flag bits for CSD, no-flow-control, offloaded, control, high priority; state enum (`DISABLED`, `ENABLED_TX`, `ENABLED`, `DISCONNECTING`); `struct gb_connection` stores host/interface/bundle linkage, CPort IDs, handler, state/locks, workqueue, per-connection operations list, private data, and mode-switch marker.
- Dependencies/integration: created from host devices, interfaces, or bundles; functions manage enable/disable, mode switching, latency tagging, and inbound data dispatch via `greybus_data_rcvd()`.
- Risks: two IDs (`hd_cport_id`, `intf_cport_id`) and multiple state transitions make ordering subtle; flow control and offload behavior are flag-driven and transport-specific.
- Study notes: inline helpers clearly separate “static” connections (no interface), flow-control status, and private-data storage.

## `sources/bpf-next/include/linux/greybus/control.h`
- Purpose: Greybus control-protocol device abstraction and control operations.
- Important symbols/config: `struct gb_control` stores device/interface/connection, protocol version, feature booleans for bundle activate/version support, and vendor/product strings. APIs cover object lifecycle plus control-protocol commands for bundle versioning, manifest fetch, connect/disconnect notifications, suspend/resume/deactivate/activate, and mode switch.
- Dependencies/integration: control objects are interface-scoped and depend on the connection layer for protocol traffic.
- Risks: many operations are protocol/firmware capability dependent (`has_bundle_activate`, `has_bundle_version`); header exposes lots of sequencing-sensitive entry points but not their ordering rules.
- Study notes: this is the command surface that bridges manifest discovery and runtime bundle power-management.

## `sources/bpf-next/include/linux/greybus/greybus_id.h`
- Purpose: device-ID match table format for Greybus bundle drivers.
- Important symbols/config: `struct greybus_bundle_id` contains `match_flags`, vendor/product/class, and aligned `driver_info`; match bits are `GREYBUS_ID_MATCH_VENDOR`, `...PRODUCT`, `...CLASS`.
- Dependencies/integration: used by `greybus_driver.id_table` and companion macros in `greybus.h`.
- Risks: alignment of `driver_info` matters for mod_devicetable-style consumers.
- Study notes: this is a small ABI header analogous to other Linux bus ID tables.

## `sources/bpf-next/include/linux/greybus/greybus_manifest.h`
- Purpose: wire-format definitions for Greybus manifests and manifest descriptors.
- Important symbols/config: descriptor-type enum, protocol enum, class enum, interface feature bit `GREYBUS_INTERFACE_FEATURE_TIMESYNC`; packed descriptor structs for string/interface/bundle/cport; packed manifest header/container structs.
- Dependencies/integration: used by manifest parsing and by control-protocol manifest retrieval.
- Risks: all packed structs and enum values are wire ABI; little-endian fields (`__le16`) and non-NUL-terminated strings are explicitly defined and easy to misuse.
- Study notes: bundle descriptors define class-based driver matching, while CPort descriptors map bundle membership to protocol IDs.

## `sources/bpf-next/include/linux/greybus/greybus_protocols.h`
- Purpose: master protocol ABI header for Greybus operation types, status codes, and packed request/response payloads across many protocols.
- Important symbols/config: common `struct gb_operation_msg_hdr`; generic request types; large protocol families including control, APBridge, firmware download/management, authentication, bootrom, power supply, HID, I2C, GPIO, PWM, SPI, SVC, RAW, UART, loopback, SDIO, camera, lights, audio, and log. Most commands are represented as `GB_*_TYPE_*` constants plus packed payload structs.
- Dependencies/integration: consumed by connection/operation/control/SVC layers and by individual protocol drivers. Protocol IDs align with `greybus_manifest.h`.
- Risks: this file is effectively wire ABI; opcodes, bit definitions, field widths, endianness, and zero-length/flexible arrays must stay stable. Mixed request/response conventions and protocol-specific status codes require careful matching.
- Study notes: because the header centralizes many protocols, it is best studied as a registry of on-wire contracts rather than as algorithmic code.

## `sources/bpf-next/include/linux/greybus/hd.h`
- Purpose: Greybus host-device abstraction and host-controller driver interface.
- Important symbols/config: `struct gb_hd_driver` supplies callbacks for CPort allocation/lifecycle, message send/cancel, latency tagging, and raw output; `struct gb_host_device` stores bus identity, lists of modules/connections, `ida` CPort allocator, CPort count, buffer limits, SVC pointer, and flexible private storage.
- Dependencies/integration: central anchor for modules, interfaces, connections, and SVC; public helpers manage host-device creation/add/delete/shutdown and CPort reservation/allocation.
- Risks: host drivers must implement transport callbacks consistently with operation core expectations; `hd_priv[]` size/alignment is part of driver setup contract.
- Study notes: `gb_hd_output()` exposes a lower-level request path distinct from normal operation/message send.

## `sources/bpf-next/include/linux/greybus/interface.h`
- Purpose: Greybus interface object definition and interface lifecycle API.
- Important symbols/config: `enum gb_interface_type`; quirk bits for missing features/legacy behavior/forced disable/no PM; `struct gb_interface` tracks control object, bundle list, manifest descriptors, IDs, feature flags, vendor/product identity, module/host links, quirks, state booleans, mutex, and mode-switch work/completion.
- Dependencies/integration: created per module interface, owns bundles and manifest parsing state, and cooperates with control/SVC for activation, enablement, mailbox events, and mode switching.
- Risks: many booleans (`disconnected`, `ejected`, `removed`, `active`, `enabled`, `mode_switch`, `dme_read`) imply nuanced state machine behavior not visible here.
- Study notes: quirks are a key compatibility mechanism for non-conforming or legacy Greybus firmware.

## `sources/bpf-next/include/linux/greybus/manifest.h`
- Purpose: public entry point for parsing a Greybus manifest blob into interface state.
- Important symbols/config: single API `gb_manifest_parse(struct gb_interface *intf, void *data, size_t size)`.
- Dependencies/integration: consumes manifest wire data from control operations and populates interface-owned manifest/bundle structures.
- Risks: parser behavior and validation rules are not visible here; callers depend on correct size/data pairing.
- Study notes: intentionally thin header, with most semantics pushed into implementation and the manifest wire header.

## `sources/bpf-next/include/linux/greybus/module.h`
- Purpose: Greybus module container definition for grouping interfaces on a host device.
- Important symbols/config: `struct gb_module` embeds `device`, backpointer to host, host-device list link, module ID, interface count, disconnect flag, and flexible array `interfaces[]`; lifecycle APIs create/add/delete/put modules.
- Dependencies/integration: lives directly under `gb_host_device` and owns `gb_interface` objects.
- Risks: flexible-array sizing is allocation-sensitive; module/interface lifetime must align with host disconnection.
- Study notes: this is mainly an ownership/containment layer rather than a protocol layer.

## `sources/bpf-next/include/linux/greybus/operation.h`
- Purpose: Greybus RPC/message execution core API.
- Important symbols/config: default timeout, response-bit constant, `enum gb_operation_result`, size bounds, `struct gb_message`, operation flags (`INCOMING`, `UNIDIRECTIONAL`, `SHORT_RESPONSE`, `CORE`), and `struct gb_operation` containing connection/request/response, type/id/result, async work/completion/timer, refcount/waiters, active state, linkage, and private data.
- Dependencies/integration: sits atop `gb_connection`; host controllers handle `gb_message`, while protocol code uses create/send/cancel helpers and synchronous wrappers.
- Risks: lifecycle is non-trivial because operations can be async, incoming, timed out, cancelled, or unidirectional; message buffer ownership and short-response handling are contract-sensitive.
- Study notes: inline helpers document the intended surface area for protocol handlers: mostly payloads, sizes, type, result, and connection/private data.

## `sources/bpf-next/include/linux/greybus/svc.h`
- Purpose: Greybus SVC (switch/control service) object and command API.
- Important symbols/config: SVC CPort flag bits, state enum, watchdog-bite enum, `struct gb_svc` storing host/connection/state/device-ID allocator/workqueue/protocol version/watchdog/debugfs/power-monitor rail data. APIs cover lifecycle, route/connection management, interface power/clock/unipro control, activation/resume, DME peer get/set, power-mode programming, ping, and watchdog control.
- Dependencies/integration: SVC is host-device scoped and underpins interface/module orchestration for Greybus fabrics.
- Risks: these commands are management-plane operations with strong ordering implications; some responses write output parameters rather than returning rich structs.
- Study notes: presence of power-monitor debugfs support and watchdog controls shows SVC is more than pure transport setup.

## `sources/bpf-next/include/linux/group_cpus.h`
- Purpose: declaration for evenly partitioning CPUs into groups.
- Important symbols/config: single API `group_cpus_evenly(unsigned int numgrps, unsigned int *nummasks)` returning `struct cpumask *`.
- Dependencies/integration: depends on CPU and cpumask infrastructure.
- Risks: ownership/allocation semantics are not visible here.
- Study notes: very thin helper header; useful only together with implementation or callers.

## `sources/bpf-next/include/linux/habanalabs/cpucp_if.h`
- Purpose: large host<->CpuCP firmware ABI for HabanaLabs devices, covering event-queue payloads, synchronous control packets, device info, NIC status, HBM repair/security attest data, and related enums/bitfields.
- Important symbols/config: numerous event IDs and packed event payload structs (`hl_eq_*`), `enum cpucp_packet_id`, packet control/result bitfields, core `struct cpucp_packet`, sensor/PLL/MSI enums, device info structs (`cpucp_info`, `cpucp_nic_info`, `cpucp_nic_status`), HBM replacement structs, attestation/signed-info payloads, passthrough type enum.
- Dependencies/integration: includes Ethernet types and `hl_boot_if.h`; this is firmware-facing binary layout used by driver/firmware shared memory and queues.
- Risks: this is strict ABI territory: packed little-endian fields, enum ordering constraints, reserved slots, fixed buffer lengths, and comments warning that entries may only be appended. Many fields are multiplexed unions/bitmasks and easy to decode incorrectly.
- Study notes: comments are unusually rich and describe semantics of most packet IDs; the header doubles as protocol documentation for control-plane messaging.

## `sources/bpf-next/include/linux/habanalabs/hl_boot_if.h`
- Purpose: HabanaLabs boot-time firmware communication ABI for status/error registers, firmware descriptor/message formats, binning info, and command/status handshakes.
- Important symbols/config: boot error/status enums and bit masks, `struct cpu_dyn_regs` register map, descriptor/message magic/version macros, `struct lkd_fw_binning_info`, legacy `comms_desc_header`, current `comms_msg_header`, `struct lkd_fw_comms_desc`, `struct lkd_fw_comms_msg`, command/status enums (`comms_cmd`, `comms_sts`), packed `comms_command` and `comms_status`, and component-version structs.
- Dependencies/integration: shared with firmware and referenced by CpuCP interface code; establishes host-visible scratch/register protocol and FW-loading flow.
- Risks: comments explicitly warn to consider ABI when changing sizes/order; several structures are versioned/legacy-compatible and must coexist; many bitfields are “for FW use” and endian-sensitive.
- Study notes: the command/status protocol documents a race-free boot communication sequence (`RST_STATE` -> `PREP_DESC` -> `DATA_RDY` -> `EXEC` style flow).

## `sources/bpf-next/include/linux/hardirq.h`
- Purpose: core hardirq/NMI context entry/exit API and accounting macros.
- Important symbols/config: `synchronize_irq()`, `synchronize_hardirq()`, `irq_enter()/irq_exit()` and RCU variants; low-level macros `__irq_enter/__irq_exit`, raw variants, `nmi_enter()/nmi_exit()`, `arch_nmi_enter/exit` hooks, and `rcu_irq_enter_check_tick()`.
- Dependencies/integration: ties together preempt count, lockdep, ftrace, context tracking, vtime, and arch-specific hardirq support.
- Risks: these macros manipulate execution-context invariants directly; ordering around lockdep, tracing, and preempt counts is critical, especially for NMI paths.
- Study notes: comments explain why NMI entry points must be `notrace` and why hardirq context accounting can use non-atomic ops.

## `sources/bpf-next/include/linux/hash.h`
- Purpose: generic integer/pointer hashing helpers.
- Important symbols/config: golden-ratio constants, `hash_long`, `hash_32`, `hash_64_generic`, pointer helpers `hash_ptr` and `hash32_ptr`; optional arch overrides via `CONFIG_HAVE_ARCH_HASH`, `HAVE_ARCH__HASH_32`, `HAVE_ARCH_HASH_64`.
- Dependencies/integration: used broadly by kernel hash tables and keyed containers.
- Risks: returned hash quality depends on using high bits and correct bit-width assumptions; architecture overrides must stay semantically aligned with generic versions.
- Study notes: header documents the multiplicative-hash rationale and preserves legacy `GOLDEN_RATIO_PRIME` naming despite not using primes anymore.

## `sources/bpf-next/include/linux/hashtable.h`
- Purpose: statically sized kernel hash-table macros built on `hlist`.
- Important symbols/config: declaration/init macros (`DEFINE_HASHTABLE`, `DECLARE_HASHTABLE`, `hash_init`), size helpers (`HASH_SIZE`, `HASH_BITS`), add/delete helpers including RCU variants, emptiness/hash-state checks, and iteration macros (`hash_for_each*`, `hash_for_each_possible*`).
- Dependencies/integration: depends on `list`, `hash.h`, `rculist`; expected key hashing via `hash_min()`.
- Risks: table size is compile-time/static; many APIs are macros and depend on actual array objects, not pointers; misuse with wrong `member` or pointer-decayed tables will fail subtly.
- Study notes: RCU and non-RCU traversal APIs are paired consistently; `hash_min()` prefers `hash_32()` for small keys even on 64-bit.

## `sources/bpf-next/include/linux/hashtable_api.h`
- Purpose: compatibility wrapper that simply includes `<linux/hashtable.h>`.
- Important symbols/config: no additional API beyond the include.
- Dependencies/integration: acts as an alias/header-stability shim.
- Risks: none visible here besides include-path churn.
- Study notes: worth noting only if tracing legacy includes or refactors.

## `sources/bpf-next/include/linux/hdlc.h`
- Purpose: generic HDLC networking support interface between HDLC core, protocols, and hardware drivers.
- Important symbols/config: `struct hdlc_proto` protocol hooks, `hdlc_device` private per-netdev state, registration helpers for devices/protocols, allocation helper `alloc_hdlcdev()`, attach/detach/open/close/xmit APIs, and `hdlc_type_trans()`.
- Dependencies/integration: couples `net_device`, `sk_buff`, ioctl settings, and module ownership; hardware drivers expose attach/xmit while protocols plug into HDLC core.
- Risks: header explicitly separates protocol-private and hardware-driver-private responsibilities; `debug_frame()` prints raw data with `printk`, so it is clearly debugging-only.
- Study notes: `register_hdlc_device(dev)` is just `register_netdev(dev)`, showing HDLC is layered on ordinary netdev registration.

## `sources/bpf-next/include/linux/hdmi.h`
- Purpose: HDMI/DP infoframe and packet definition header plus pack/check/unpack APIs.
- Important symbols/config: packet/infoframe type enums, OUI constants, size macros, enums for colorspace/aspect/colorimetry/audio/HDR/3D/content metadata, structs for AVI/DRM/SPD/audio/vendor infoframes, HDR sink metadata, union `hdmi_infoframe`, and pack/check helpers for each frame type plus generic pack/unpack/log functions.
- Dependencies/integration: used by display drivers to build or parse HDMI infoframes and DP audio SDP payloads.
- Risks: on-wire packing sizes and enum meanings are protocol ABI; several APIs distinguish `pack()` vs `pack_only()` and include validation helpers, suggesting callers should validate before emitting.
- Study notes: the header spans both HDMI-specific infoframes and a DP-specific audio packing helper, reflecting shared infoframe payload logic across display transports.

## `sources/bpf-next/include/linux/hex.h`
- Purpose: hexadecimal/binary conversion helpers and MAC string parsing.
- Important symbols/config: lookup tables `hex_asc` / `hex_asc_upper`, nibble macros, inline byte packers `hex_byte_pack()` / `_upper()`, converters `hex_to_bin()`, `hex2bin()`, `bin2hex()`, and `mac_pton()`.
- Dependencies/integration: tiny utility header used widely for encoding/decoding textual hex and MAC addresses.
- Risks: `hex2bin()` is marked `__must_check`; callers must handle invalid input from `hex_to_bin()`/`mac_pton()`.
- Study notes: inline packers are optimized for sequential buffer writes and avoid formatting overhead.
