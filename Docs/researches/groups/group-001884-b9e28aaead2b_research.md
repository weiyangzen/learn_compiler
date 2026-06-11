## `sources/bpf-next/drivers/hwmon/gigabyte_waterforce.c`
Purpose: HID hwmon driver for Gigabyte AORUS Waterforce X240/X280/X360 AIO coolers, exposing coolant temperature, fan RPM, pump RPM, and duty-cycle-derived PWM readings.

Important symbols/configuration: `struct waterforce_data` holds cached sensor values, a shared report buffer, firmware version, and synchronization primitives; `get_status_cmd`/`get_firmware_ver_cmd` define the two device transactions; `STATUS_VALIDITY` caches status for 2 seconds; `waterforce_raw_event()` parses inbound HID reports and completes waiters; `waterforce_debugfs_init()` exposes `firmware_version` only if the read succeeded.

Dependencies/integration: built on HID (`hid_parse`, `hid_hw_start/open`, `raw_event`) and hwmon `hwmon_device_register_with_info()`. It deliberately enables `HID_CONNECT_HIDRAW` so existing userspace tooling can keep using hidraw while the kernel driver also consumes reports.

Risks: status freshness depends on async HID events arriving within the timeout; shared completion state is carefully guarded with both mutexes and a spinlock, so concurrency bugs here would be subtle. `waterforce_raw_event()` assumes the incoming packet is large enough for all hard-coded offsets. Debugfs is optional and only reflects the last parsed firmware response.

Study notes: good example of a hwmon driver layered over an event-driven transport rather than direct register reads. The main flow is `read -> waterforce_get_status() -> send command -> wait for completion -> parse cached values`.

## `sources/bpf-next/drivers/hwmon/gl518sm.c`
Purpose: legacy I2C hwmon driver for the Genesys Logic GL518SM chip, exporting voltages, temperature, fan speeds/dividers, alarms, and beep controls via classic sysfs attributes.

Important symbols/configuration: register constants `GL518_REG_*`; conversion helpers/macros for temp, fan, voltage, and beep masks; `struct gl518_data` caches raw register values and selected chip revision (`gl518sm_r00` vs `gl518sm_r80`); `gl518_update_device()` refreshes cache every 1.5 seconds; large macro families `show(...)`, `set(...)`, and `set_bits(...)` generate repetitive sysfs handlers.

Dependencies/integration: uses SMBus byte/word transactions, with explicit swapped-word helpers because the chip uses high-byte-first ordering opposite SMBus convention. Registers with `devm_hwmon_device_register_with_groups()`, so it bypasses the newer `hwmon_chip_info` channel model and keeps hand-written sysfs layout.

Risks: many write paths ignore return values from `gl518_write_value()`, so I/O failures may not propagate. Macro-generated handlers are compact but harder to audit. Revision `r00` lacks some voltage inputs, handled by conditionally adding `gl518_group_r80`.

Study notes: useful for understanding older hwmon style before the standardized `hwmon_ops` channel API. The driver also shows how fan thresholds interact with alarm/beep masking logic.

## `sources/bpf-next/drivers/hwmon/gl520sm.c`
Purpose: I2C hwmon driver for GL520SM, similar to `gl518sm` but with VID support and a fifth input that can be configured as either voltage (`in4`) or second temperature (`temp2`).

Important symbols/configuration: module parameter `extra_sensor_type` can force that shared channel mode; `struct gl520_data` stores `two_temps`, `vid`, `vrm`, alarms/beeps, and cached readings; `gl520_init_client()` determines VRM via `vid_which_vrm()`, configures chip mode, and normalizes alarm/beep masking; `gl520_update_device()` refreshes cache every 2 seconds.

Dependencies/integration: depends on SMBus byte/word accesses, `hwmon-vid` helpers for CPU VID conversion, and group-based sysfs registration. The fifth channel’s sysfs exposure is selected by adding either `gl520_group_temp2` or `gl520_group_in4`.

Risks: like `gl518sm`, many write helpers do not check SMBus write failures. The shared temp2/in4 register semantics make configuration-sensitive behavior easy to misunderstand. Alarm/beep bit 7 is reused for either `temp2_*` or `in4_*`, so tooling must match the active mode.

Study notes: this file pairs well with `hwmon-vid.c`; it is one of the visible users of automatic VRM detection. Also shows a mixed model: generic helpers for most attrs, hand-coded logic where register packing differs.

## `sources/bpf-next/drivers/hwmon/gpd-fan.c`
Purpose: platform hwmon driver for several GPD handheld/laptop models whose embedded controller exposes fan RPM and PWM via raw I/O ports.

Important symbols/configuration: global singleton `gpd_driver_priv` stores active board description, cached PWM mode, and last written PWM; per-model `gpd_fan_drvdata` tables define EC ports, offsets, and PWM scaling; DMI table and module parameter `gpd_fan_board` choose the board; `gpd_ecram_read/write()` implement the EC indirect addressing protocol; PWM enable state uses custom enum values `DISABLE`, `MANUAL`, `AUTOMATIC`.

Dependencies/integration: integrates as a synthetic `platform_create_bundle()` device/driver pair after DMI or module-param matching, then registers hwmon via `devm_hwmon_device_register_with_info()`. It directly uses x86 port I/O (`inb/outb`) and requests the I/O range via platform resources.

Risks: driver state is global, so it is inherently single-device and not reentrant. There is no explicit locking around read/write paths or cached `pwm_enable`/`pwm_value`. Range checks use `in_range(val, 0, 256)`, which visibly allows `256` even though comments and hwmon PWM semantics expect `0..255`.

Study notes: board-specific behavior is largely split into read/write helpers and `*_set_pwm_enable()` variants. `win4` also has a one-off EC initialization workaround in `gpd_win4_init_ec()`.

## `sources/bpf-next/drivers/hwmon/gpio-fan.c`
Purpose: generic hwmon/platform driver for fans controlled by one or more GPIO outputs, optionally with an alarm GPIO and thermal cooling-device integration.

Important symbols/configuration: `struct gpio_fan_speed` maps logical RPM values to GPIO bit patterns; `gpio-fan,speed-map` DT property provides the RPM/control pairs; `set_fan_speed()` coordinates GPIO writes with runtime PM so the regulator is enabled only for nonzero speed; `pwm1`, `pwm1_enable`, `fan1_target`, and related attrs are implemented manually; `gpio_fan_cool_ops` exposes the same speed states to the thermal subsystem.

Dependencies/integration: uses descriptor-based GPIO APIs, optional regulator `"fan"`, DT parsing, runtime PM, and `devm_thermal_of_cooling_device_register()`. Hwmon exposure uses attribute groups rather than `hwmon_chip_info`, mainly because the driver predates the modern channel API and has conditional visibility rules.

Risks: speed selection is discrete, so `pwm1` is a lossy mapping onto a finite state table. IRQ handler returns `IRQ_NONE` after scheduling alarm work, which is unusual for a handled interrupt. `gpio_fan_stop()` and shutdown paths force speed index 0, so DT authors must ensure index 0 is a safe stop state.

Study notes: this is a good reference for combined hwmon + thermal cooling-device behavior. The DT parsing path is the key integration point: without `gpios`, the driver can still expose only an alarm input.

## `sources/bpf-next/drivers/hwmon/gsc-hwmon.c`
Purpose: Gateworks System Controller hwmon frontend that dynamically builds voltage, temperature, and fan channels from platform data or DT child nodes.

Important symbols/configuration: `struct gsc_hwmon_data` holds per-type channel pointer arrays plus dynamically built `hwmon_channel_info` config arrays; `gsc_hwmon_get_devtree_pdata()` parses child nodes with `label`, `reg`, `gw,mode`, optional divider and offset properties, plus an optional sibling fan-controller base address; `gsc_hwmon_read()` performs mode-specific scaling for raw ADC voltage, temperature, fan, and direct 16/24-bit voltage modes.

Dependencies/integration: built on a custom `regmap_bus` that forwards reads/writes to `gsc_read`/`gsc_write` from the parent MFD. Registers with `devm_hwmon_device_register_with_info()`, and if `fan_base` exists it attaches an extra group exposing six fixed `pwm1_auto_point*_temp/pwm` attributes backed by regmap bulk access.

Risks: channel limits are fixed at 16 per type; excess channels are rejected. Temperature conversion treats values above `0x8000` as negative using manual wrap logic, so correctness depends on the controller’s exact encoding. The extra PWM auto-point interface is hard-coded for one fan controller layout.

Study notes: strong example of dynamic `hwmon_chip_info` construction from firmware description instead of compile-time channel tables. The per-mode scaling logic is the main part worth tracing.

## `sources/bpf-next/drivers/hwmon/gxp-fan-ctrl.c`
Purpose: simple MMIO hwmon driver for an HPE GXP fan controller, exposing per-fan enable/fault status and per-fan PWM duty registers.

Important symbols/configuration: `struct gxp_fan_ctrl_drvdata` stores three mapped regions: base PWM registers, platform register block `plreg`, and function block `fn2`; `fan_installed()`, `fan_failed()`, and `fan_enabled()` derive status from bitmaps and a platform power bit; channel tables define eight fan channels and eight PWM channels.

Dependencies/integration: platform driver with DT match `"hpe,gxp-fan-ctrl"`, using named MMIO resources and the modern `hwmon_chip_info` interface. Reads/writes are direct `readb/readl/writeb` on mapped registers.

Risks: `fan_enabled()` and PWM reads suppress values when platform power is off, so userspace sees zeros rather than stale hardware state. No locking is used, relying on simple byte-sized MMIO semantics. The driver assumes fixed eight-channel hardware from the static channel info.

Study notes: very small, good reference for a minimal modern hwmon driver. Visibility, read, and write logic cleanly map onto hwmon attr types.

## `sources/bpf-next/drivers/hwmon/hih6130.c`
Purpose: I2C hwmon driver for Honeywell HIH-6130/6131 humidity and temperature sensors.

Important symbols/configuration: `struct hih6130` caches temperature, humidity, last update time, and a `write_length` workaround; `hih6130_update_measurements()` rate-limits reads to once per second, sends a measurement request, sleeps ~40 ms, then reads 4 bytes and converts raw ticks; conversion helpers implement datasheet formulas for milli-Celsius and milli-percent RH.

Dependencies/integration: requires full `I2C_FUNC_I2C`; optionally detects lack of `I2C_FUNC_SMBUS_QUICK` and falls back to sending one dummy byte because some adapters cannot emit a zero-length write. Uses attribute-group-based hwmon registration for `temp1_input` and `humidity1_input`.

Risks: read freshness is intentionally coarse versus sensor conversion time, so rapidly changing conditions are intentionally hidden. The driver treats any nonzero status bits in the first byte as an error. No explicit CRC/integrity mechanism is visible.

Study notes: compact example of a polling sensor with cached measurements and an I2C transport quirk workaround. The core behavior is in `hih6130_update_measurements()`.

## `sources/bpf-next/drivers/hwmon/hp-wmi-sensors.c`
Purpose: complex hwmon driver that discovers HP business-class numeric sensors via WMI/ACPI, exposes them as hwmon channels, and optionally maps WMI events into hwmon alarm/intrusion state plus debugfs introspection.

Important symbols/configuration: `struct hp_wmi_numeric_sensor`, `hp_wmi_platform_events`, and `hp_wmi_event` mirror WMI object layouts; `check_numeric_sensor_wobj()` and `populate_numeric_sensor_from_wobj()` handle both old and new HP numeric-sensor schema variants; `classify_numeric_sensor()` maps WMI sensor metadata to hwmon temp/in/curr/fan types; `find_event_attributes()` and `hp_wmi_notify()` match platform events to hwmon alarm semantics; `make_chip_info()` dynamically builds the `hwmon_chip_info`.

Dependencies/integration: depends on WMI block queries, ACPI package parsing, UTF-16/raw-buffer string decoding, debugfs, and hwmon core. It registers as a WMI driver keyed by `HP_WMI_NUMERIC_SENSOR_GUID`, optionally installs a notify handler on `HP_WMI_EVENT_GUID`, and uses debugfs to expose raw-ish metadata for each WMI sensor/event instance.

Risks: the code is heavily schema- and string-pattern-dependent because HP firmware varies; many classification/matching decisions are heuristic (`CPU Temperature`, `Thermal Critical`, `Stall`, etc.). Event-to-sensor correlation is best-effort and may fail silently on unexpected naming. Polling and event handling both mutate shared state under a mutex, so logic is careful but nontrivial.

Study notes: this is the most architecture-heavy file in the set. Trace it as three layers: WMI object validation/parsing, sensor/event classification, then dynamic hwmon channel construction plus event-backed alarm state.

## `sources/bpf-next/drivers/hwmon/hs3001.c`
Purpose: basic I2C hwmon driver for Renesas HS3001-compatible humidity and temperature sensors, intentionally omitting programming-mode configuration support.

Important symbols/configuration: fixed measurement timing constants, `struct hs3001_data` with cached temperature/humidity and a static `wait_time`, `hs3001_extract_temperature()` and `hs3001_extract_humidity()` for raw conversion, and `hs3001_data_fetch_command()` which validates the top status bits before decoding the 4-byte response.

Dependencies/integration: requires `I2C_FUNC_I2C`, starts a measurement with a zero-length `i2c_master_send()`, sleeps for the precomputed worst-case conversion time, then reads data via `i2c_master_recv()`. Exposes one temp and one humidity input through the modern `hwmon_chip_info` API.

Risks: there is no cache, so every hwmon read triggers a full conversion. The humidity formula visibly has awkward precedence (`hum / (1 << 14) - 1`), making scaling/off-by-one behavior worth double-checking. Zero-length I2C writes can be adapter-sensitive.

Study notes: this is intentionally minimal compared with `htu31.c`: no CRC, no extra sysfs/debugfs, and fixed 14-bit timing because programming mode is not implemented.

## `sources/bpf-next/drivers/hwmon/htu31.c`
Purpose: hwmon driver for Measurement Specialties HTU31 temperature/humidity sensors, with CRC validation, heater control, and serial-number debugfs exposure.

Important symbols/configuration: `struct htu31_data` holds the client, mutex, conversion wait time, cached readings, 3-byte serial number, and heater state; `htu31_data_fetch_command()` issues a conversion command, waits, performs a two-message read transaction, and verifies separate CRCs for temperature and humidity; `heater_enable` is a writable sysfs attribute; `serial_number` is exposed via debugfs.

Dependencies/integration: uses `crc8` tables initialized at probe, I2C message transfers, `devm_hwmon_device_register_with_info()`, and `client->debugfs` for the extra debugfs file. The hwmon side exposes only `temp1_input` and `humidity1_input`; heater control is outside standard hwmon attrs via an extra attribute group.

Risks: `heater_enable_store()` checks only `ret < 0`, so a short positive write from `i2c_master_send()` would still be treated as success. Read path performs a fresh conversion every time and logs CRC failures as hard I/O errors. Debugfs setup assumes the I2C core/client has a usable `debugfs` parent.

Study notes: this is a modern sensor driver with better integrity checking than `hs3001`/`hih6130`. The split between standard hwmon channels and driver-specific control/debug surfaces is clear.

## `sources/bpf-next/drivers/hwmon/hwmon-vid.c`
Purpose: shared helper library for converting CPU VID register encodings to millivolt values and, on x86, auto-detecting which VRM/VRD table applies to the current CPU.

Important symbols/configuration: `vid_from_reg()` implements multiple Intel/AMD/Centaur VID tables keyed by `vrm`; `struct vrm_model` plus `vrm_models[]` map x86 vendor/family/model/stepping to a VRM type; `vid_which_vrm()` queries `cpu_data(0)` and resolves VIA model-D specially through `get_via_model_d_vrm()` using MSRs.

Dependencies/integration: exported symbols consumed by hwmon chip drivers such as `gl520sm`. X86-specific logic is compiled under `CONFIG_X86`; non-x86 builds export a stub `vid_which_vrm()` that always returns 0.

Risks: voltage tables are hand-coded and hardware-era-specific, so maintenance is largely about preserving historical correctness. Unsupported VRM types degrade to logged warnings and zero voltage. The VIA special case depends on precise MSR semantics.

Study notes: this file is infrastructure, not a device driver. The two APIs to remember are `vid_from_reg()` for scaling and `vid_which_vrm()` for platform detection.

## `sources/bpf-next/drivers/hwmon/hwmon.c`
Purpose: core hwmon subsystem implementation that creates the `hwmon` class, generates standardized sysfs attributes from `hwmon_chip_info`, mediates read/write callbacks, integrates optional thermal zones and I2C PEC control, and exports registration helpers.

Important symbols/configuration: `struct hwmon_device` is the per-class-device container; `hwmon_genattr()`/`hwmon_genattrs()` build per-channel sysfs attributes from the template tables; `hwmon_attr_show/store()` funnel sysfs access into driver `hwmon_ops`; `hwmon_notify_event()` emits sysfs notifications and thermal updates; `__hwmon_device_register()` is the central constructor behind all managed/unmanaged registration APIs.

Dependencies/integration: ties together generic device model, sysfs, devres, thermal OF registration, I2C PEC toggling, name sanitization, and tracepoints. Drivers using `devm_hwmon_device_register_with_info()` rely on this file to translate their `hwmon_chip_info` into actual `temp1_input`/`fan1_label`/etc. files.

Risks: attribute generation correctness depends on `visible`/`is_visible`, `read`, `read_string`, and `write` being coherent; misdeclared channel info in a driver turns into malformed sysfs. Thermal registration is only attempted when the first channel-info entry is `hwmon_chip` with `HWMON_C_REGISTER_TZ`, which is a subtle contract. The core still carries legacy support paths (`hwmon_device_register()`, hand-managed attrs).

Study notes: this is the central reference for understanding how modern hwmon drivers should describe channels. The template arrays and `hwmon_attr_base()` explain the naming scheme used across the subsystem.

## `sources/bpf-next/drivers/hwmon/i5500_temp.c`
Purpose: PCI hwmon driver for the Intel 5500/5520/X58 chipset thermal sensor block.

Important symbols/configuration: register offsets `REG_TSTHR*`, `REG_TSFSC`, `REG_CTSTS`, and `REG_TSTIMER`; `i5500_read()` exposes one temperature channel with input/max/hysteresis/critical and two alarm flags; temperature resolution is 0.5°C, reflected by `* 500` scaling.

Dependencies/integration: reads PCI config-space registers directly and registers with the modern hwmon core using a small `hwmon_chip_info`. It also sets `HWMON_C_REGISTER_TZ`, so the hwmon core may auto-register the temperature with the thermal subsystem.

Risks: probe rejects hardware if the sensor appears disabled by checking one status byte and one timer value; that heuristic is chipset-specific. There is no write path, so limits/alarms are read-only. The sensor math depends on signed `TSFSC` offset interpretation.

Study notes: concise example of a PCI config-space hwmon driver with no caching. The read callback directly mirrors datasheet fields.

## `sources/bpf-next/drivers/hwmon/i5k_amb.c`
Purpose: legacy hwmon/platform driver for Intel 5000/5400 FB-DIMM AMB temperature sensors accessed through chipset MMIO windows rather than individual device enumeration.

Important symbols/configuration: `struct i5k_amb_data` stores MMIO base/length, per-channel AMB presence bitmaps, and a dynamically allocated array of custom sensor attributes; helper address builders like `amb_reg_temp_min()` map an AMB index to the correct MMIO offset; `i5k_amb_hwmon_init()` walks the presence maps and manually creates six sysfs files per populated AMB (`label`, `input`, `min`, `mid`, `max`, `alarm`).

Dependencies/integration: finds companion PCI devices to discover MMIO base and DIMM presence, then creates a singleton platform device/driver pair and registers a deprecated-style hwmon device with `hwmon_device_register()`. It bypasses the modern `hwmon_chip_info` API entirely and manages sysfs files itself.

Risks: explicitly ignores the high presence bit per channel due to documented hardware behavior, which may hide a 16th DIMM. Resource management is older/manual: raw `request_mem_region`, `ioremap`, manual file creation/removal, manual kfree. Since sysfs names are generated dynamically, partial-init cleanup paths matter.

Study notes: this is an old-style hwmon driver and a good contrast with `hwmon.c`’s newer channel-based model. The interesting part is the chipset-level discovery path rather than the simple temperature byte reads.
