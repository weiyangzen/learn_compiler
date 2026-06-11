## `sources/bpf-next/drivers/hwmon/asus-ec-sensors.c`
- Purpose: ASUS motherboard EC hwmon driver keyed by DMI; it maps a board to `ec_board_info` (`sensors` bitmask, `mutex_path`, `family`), then chooses a family-specific `sensors_family_*[]` register map and exposes temps/voltage/current/fans through hwmon.
- Important symbols/config: `sensor_address` packs `{index, bank, size}`; `setup_sensor_data()` derives active sensors, unique banks, and register span from the bitmask; `setup_lock_data()` selects AML mutex vs `ACPI_GLOBAL_LOCK_PSEUDO_PATH`; `asus_ec_block_read()` minimizes bank switches and fills a flat byte buffer; values are decoded by `get_sensor_value()` and scaled by `scale_sensor_value()`.
- Integration/risk/study notes: depends on ACPI EC accessors (`ec_read/ec_write`), DMI matching, and hwmon dynamic channel construction in `asus_ec_probe()`. Main risks are table maintenance errors (board bitmask must match family array entries; arrays must stay sorted by `(bank << 8) + index`), firmware/driver EC races despite locking, and the hardcoded assumption that all temperature fields are signed.

## `sources/bpf-next/drivers/hwmon/asus_atk0110.c`
- Purpose: ACPI `ATK0110` hwmon driver supporting two firmware interfaces: legacy per-class methods (`RTMP/RVLT/RFAN`) and newer multiplexed `GGRP/GITM/SITM`; it enumerates ACPI sensor packages into sysfs attributes.
- Important symbols/config: `atk_data` holds interface handles, sensor counts, EC state, and attribute groups; `validate_hwmon_pack()` enforces old/new package layouts; `atk_add_sensor()` converts ACPI descriptors into `atk_sensor_data` with `input/label/limit1/limit2` files; `new_if` module param and `atk_force_new_if[]` override broken firmware heuristics.
- Integration/risk/study notes: integrates as an ACPI platform driver, optionally enabling/disabling an embedded controller via `ATK_EC_ID` and exposing extra inspection via debugfs. Risks are firmware inconsistency between old/new interfaces, dynamic sysfs layout built from untrusted ACPI packages, and partial EC management failure paths around probe/remove.

## `sources/bpf-next/drivers/hwmon/asus_rog_ryujin.c`
- Purpose: HID hwmon driver for the ASUS ROG Ryujin II 360 AIO cooler; it reads coolant temp, pump/internal/controller fan speeds, and PWM duties, and allows writing duty values.
- Important symbols/config: fixed command protocol (`get_*_cmd`, `set_*_cmd`), `rog_ryujin_data` with completions for each report type, `rog_ryujin_execute_cmd()` for synchronous request/response, and `rog_ryujin_raw_event()` for parsing asynchronous HID reports into `temp_input`, `speed_input`, and `duty_input`.
- Integration/risk/study notes: integrates through HID raw events plus hwmon channels for `temp`, `fan`, and `pwm`; `late_initcall()` avoids built-in ordering issues with HID. Main risks are report ambiguity during concurrent hidraw userspace access, special zero-duty responses doubling as write acknowledgements, and no broader locking around cached state beyond completion sequencing.

## `sources/bpf-next/drivers/hwmon/asus_wmi_sensors.c`
- Purpose: WMI-based ASUS motherboard hwmon driver for specific Ryzen-era boards; it discovers sensors over the ASUS monitoring GUID and exports them via hwmon.
- Important symbols/config: WMI method IDs (`GET_VERSION/GET_NUMBER/GET_INFO/UPDATE_BUFFER/GET_VALUE`), `asus_wmi_sensor_info` metadata, `asus_wmi_wmi_info` channel arrays grouped by `hwmon_*` type, and `asus_wmi_configure_sensor_setup()` which does a first pass for counts and a second pass to allocate/populate channels.
- Integration/risk/study notes: depends on DMI allowlisting plus WMI/ACPI method behavior; caching is per-source (`SIO` vs `EC`) and guarded by `sensor_data->lock`. Risks are unsupported firmware layouts silently skipped, static `source_last_updated[3]` assuming small source IDs, and repeated WMI round-trips for full-source refreshes.

## `sources/bpf-next/drivers/hwmon/atxp1.c`
- Purpose: I2C hwmon/control driver for the Attansic ATXP1, exposing CPU VID and two GPIO registers as writable sysfs attributes.
- Important symbols/config: register constants `ATXP1_VID/CVID/GPIO1/GPIO2`, `atxp1_update_device()` 1-second cache, `cpu0_vid_store()` stepping VID changes in 25 mV increments for stability, and VRM decoding via `hwmon-vid.h` (`vid_which_vrm`, `vid_from_reg`, `vid_to_reg`).
- Integration/risk/study notes: explicit instantiation only, integrates as a simple hwmon device with attribute groups rather than standard hwmon callbacks. Risks are lack of SMBus error checking in multi-step writes/reads, direct voltage control through sysfs, and support limited to VRM 9.0/9.1.

## `sources/bpf-next/drivers/hwmon/axi-fan-control.c`
- Purpose: Platform hwmon driver for Analog Devices’ AXI fan-control HDL core, exposing fan RPM, PWM duty, temperature, and programmable thermal thresholds backed by MMIO registers and IRQs.
- Important symbols/config: register map macros (`ADI_REG_*`), helpers for PWM/RPM/temperature conversion, threaded IRQ handler tracking `hw_pwm_req`, `update_tacho_params`, and `fan_fault`, plus extra sysfs threshold attributes built with `SENSOR_DEVICE_ATTR_RW`.
- Integration/risk/study notes: depends on MMIO resource mapping, enabled clock, DT property `pulses-per-revolution`, version matching via `adi-axi-common.h`, and hwmon notification on hardware-driven PWM changes. Risks are trusting hardware invariants like nonzero `PWM_PERIOD`, stateful IRQ sequencing for tach recalibration, and raw register writes with little validation of threshold ranges.

## `sources/bpf-next/drivers/hwmon/cgbc-hwmon.c`
- Purpose: hwmon frontend for a Congatec Board Controller MFD child; it discovers controller-reported sensors dynamically and maps them to temp/in/curr/fan channels.
- Important symbols/config: `cgbc_hwmon_cmd()` wraps board-controller command `0x77`, `cgbc_hwmon_probe_sensors()` parses type/id/active bits from returned metadata, and `cgbc_hwmon_find_sensor()` compensates for the controller not distinguishing current from voltage by offsetting current channels.
- Integration/risk/study notes: depends on parent `cgbc_device_data` and MFD command transport; actual values are fetched on every read with no cache. Risks are fixed hwmon channel tables being larger than the active-discovered set, channel-number translation complexity for current sensors, and sparse validation of returned sensor payloads beyond type/channel bounds.

## `sources/bpf-next/drivers/hwmon/chipcap2.c`
- Purpose: I2C hwmon driver for Amphenol ChipCap 2 humidity/temperature sensors, including writable humidity alarm thresholds and optional IRQ-driven ready/alarm handling.
- Important symbols/config: command-mode protocol (`CC2_START_CM`, EEPROM alarm registers), power control via exclusive regulator `vdd`, conversion helpers `cc2_rh_convert()/cc2_temp_convert()`, and measurement flow split across `cc2_enable()`, `cc2_read_measurement()`, and command-mode helpers for EEPROM access.
- Integration/risk/study notes: depends on plain I2C, regulator control, optional named IRQs `ready/low/high`, and hwmon humidity attributes. Risks are tight timing windows around command mode entry, many power-cycle/error paths, and alarm-status logic relying on a fresh measurement plus sticky software flags.

## `sources/bpf-next/drivers/hwmon/coretemp.c`
- Purpose: Intel CPU/package temperature hwmon driver using MSRs and CPU hotplug; it creates one platform device per package/die and per-core/per-package sysfs temperature groups.
- Important symbols/config: `temp_data` stores target CPU, status MSR, cached temp, and dynamically built `tempN_*` attrs; `get_tjmax()` prefers `MSR_IA32_TEMPERATURE_TARGET` but falls back to `adjust_tjmax()` heuristics/tables or module param `tjmax`; hotplug handlers `coretemp_cpu_online/offline()` create, migrate, or tear down sensor endpoints.
- Integration/risk/study notes: depends on x86 feature detection, MSR access, topology helpers, and CPUHP state management. Risks are heuristic `TjMax` fallback accuracy on older CPUs, manual per-package/core bookkeeping across hotplug and SMT sibling migration, and dynamic sysfs numbering tied to topology/core IDs.

## `sources/bpf-next/drivers/hwmon/corsair-cpro.c`
- Purpose: HID hwmon driver for Corsair Commander Pro / 1000D fan controller, exposing temperatures, fan RPM, PWM, rail voltages, writable PWM and fan target, plus firmware/bootloader debugfs files.
- Important symbols/config: command opcodes `CTL_GET_*` / `CTL_SET_*`, `send_usb_cmd()` for synchronous HID transactions using a completion and shared buffers, bitmaps for connected temp/fan ports, and cached `target[]` because device fan-target readback is unknown.
- Integration/risk/study notes: integrates with HID raw events while intentionally keeping `HID_CONNECT_HIDRAW` enabled; hwmon visibility is connection-dependent. Risks are protocol races with simultaneous hidraw userspace, reliance on exact report sizes (`IN_BUFFER_SIZE`), and software-only tracking for `fan_target` state.

## `sources/bpf-next/drivers/hwmon/corsair-psu.c`
- Purpose: HID hwmon driver for Corsair digital PSUs, exposing input/output voltages, currents, powers, temperatures, fan speed/PWM mode, plus debugfs for uptime/vendor/product/OCP mode.
- Important symbols/config: PSU command protocol with length+opcode framing, `corsairpsu_linear11_to_int()` for PMBus-style LINEAR11 decoding, rail-selection indirection in `corsairpsu_request()`, cached support bitmasks for critical thresholds, and `corsairpsu_init()` for device initialization/re-init on resume.
- Integration/risk/study notes: depends on HID raw events, debugfs, and per-command support variability across PSU families; `late_initcall()` again avoids built-in ordering issues. Risks are protocol fragility from mixed raw access, device resets/shutdowns if misconfigured as noted in comments, and partial feature support requiring many `-EOPNOTSUPP`/visibility checks.

## `sources/bpf-next/drivers/hwmon/cros_ec_hwmon.c`
- Purpose: ChromeOS EC hwmon bridge exposing EC-backed fan, PWM, target RPM, and temperature/threshold data, and optionally registering thermal cooling devices for writable fan control.
- Important symbols/config: EC memory-map readers for basic fan/temp data, EC commands for PWM duty and auto/manual mode, `usable_fans`/`temp_sensor_names[]` discovery in probe, and suspend/resume logic preserving manual fan settings because the EC resets them to auto on suspend.
- Integration/risk/study notes: depends on the parent `cros_ec_device`, EC command-version probing, hwmon, and optional `CONFIG_THERMAL`. Risks are mixed sources of truth (memmap vs command APIs), partial platform support for thresholds/fan control, and manual-mode restoration best effort only if suspend-time reads succeeded.

## `sources/bpf-next/drivers/hwmon/da9052-hwmon.c`
- Purpose: hwmon driver for the Dialog DA9052 PMIC ADC/TSI block, exposing multiple voltage/current/temperature channels and optionally repurposing touchscreen inputs as ADC channels.
- Important symbols/config: per-channel conversion helpers (`volt_reg_to_mv`, `input_reg_to_mv`, `vbbat_reg_to_mv`), TSI manual-read path using `DA9052_TSI_CONT_B_REG` plus `tsidone` completion/IRQ, and conditional attribute visibility via `da9052_channel_is_visible()` based on `dlg,tsi-as-adc`.
- Integration/risk/study notes: depends on DA9052 MFD helpers, regulator `tsiref`, PMIC IRQs, and parent property configuration; it registers a static attribute group rather than hwmon callback tables. Risks are mode conflicts when touchscreen pins are reused as ADCs, manual enable/disable sequencing around VDDOUT/TSI reads, and weak cleanup/error handling around some direct register writes.
