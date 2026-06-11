## `sources/bpf-next/drivers/hwmon/pc87360.c`
Purpose: legacy ISA/platform `hwmon` driver for National Semiconductor PC87360/63/64/65/66 Super-I/O chips, exposing fans, PWM, voltages, VID, diode temps, and thermistor-backed temp channels via sysfs.

- Important symbols: `struct pc87360_data` caches all channel state; `pc87360_read_value()`/`pc87360_write_value()` handle banked I/O; `pc87360_update_device()` performs the 2-second cache refresh and clears RW1C status bits; `pc87360_init_device()` force-enables channels according to module param `init`; `pc87360_find()` discovers logical devices and reads Super-I/O config.
- Configuration/dependencies: uses `module_param(init)` and `force_id`; depends on platform device registration, ISA I/O regions, Super-I/O config space, `hwmon` sysfs helpers, `vid_from_reg()`, ACPI resource conflict checks.
- Integration role: bridges three logical devices (`FSCM`, `VLM`, `TMS`) into one `platform_driver`, then dynamically builds sysfs groups based on detected chip ID and enabled fan/temp/vin blocks.
- Risks: heavy reliance on global state (`devid`, `pdev`, `extra_isa`, `confreg`) makes the driver effectively single-instance; status reads clear alarm bits as a side effect; `pc87360_remove_files()` removes fan groups via global `pdev` rather than its `dev` argument; thermistor/diode pin-sharing logic is subtle and hardware-specific.
- Study notes: this is classic pre-modern hwmon style with many per-attribute callbacks and conversion macros; good example of how old Super-I/O drivers mix discovery, chip init, and sysfs publication in one file.

## `sources/bpf-next/drivers/hwmon/pc87427.c`
Purpose: hwmon driver for PC87427 Super-I/O, mainly fan/PWM support plus read-only temperatures; voltage support is intentionally absent.

- Important symbols: `struct pc87427_data` holds banked register cache and channel enable bitmaps; `pc87427_readall_fan()`/`_pwm()`/`_temp()` batch reads per bank; `pwm_enable_from_reg()` and `update_pwm_enable()` encode the device’s mode model; `pc87427_find()` determines wiring/activation in Super-I/O space.
- Configuration/dependencies: `force_id` module parameter; depends on `platform_device`, muxed Super-I/O access (`request_muxed_region`), banked I/O regions, `hwmon` sysfs groups, ACPI resource conflict checks.
- Integration role: discovery populates `pc87427_sio_data`, probe requests FMC/HMC regions, initializes which fan/PWM/temp channels are actually wired/enabled, then publishes only those channel groups.
- Risks: no explicit “valid” bit, only `last_updated`; `fan_min_store()` temporarily disables monitoring to write limits; automatic PWM mode is only re-enterable if detected at boot (`pwm_auto_ok`); fans/temps are cleared on read, so polling affects latched alarms.
- Study notes: cleaner than `pc87360.c` because channel visibility is bitmap-driven and bank helpers reduce I/O churn; useful comparison for banked hwmon design evolution.

## `sources/bpf-next/drivers/hwmon/pcf8591.c`
Purpose: simple I2C hwmon driver for NXP PCF8591 ADC/DAC, exporting up to four analog inputs and one analog output.

- Important symbols: `input_mode` module parameter drives channel topology; `PCF8591_INIT_CONTROL`/`PCF8591_CONTROL_*` define the control byte; `pcf8591_read_channel()` handles the device’s “stale first sample” quirk by flushing after channel changes.
- Configuration/dependencies: depends on SMBus byte/byte-data operations, `hwmon`, `i2c`; `input_mode` controls whether channels are single-ended or differential and whether values are signed.
- Integration role: probe initializes chip state, creates a fixed base sysfs group and conditionally exposes `in2_input`/`in3_input` based on `input_mode`, then registers as hwmon.
- Risks: output writes in `out0_output_store()` are not mutex-protected; cleanup removes `pcf8591_attr_group_opt` even though probe never creates it as a group and instead adds optional files individually; input interpretation is tightly coupled to `input_mode`.
- Study notes: good small driver for understanding sensor sysfs plumbing and device-specific read pipelines; also shows older `DEVICE_ATTR(..., S_IRUGO, ...)` style.

## `sources/bpf-next/drivers/hwmon/peci/Kconfig`
Purpose: Kconfig entrypoint for PECI hwmon clients.

- Important symbols/config: `SENSORS_PECI_CPUTEMP` and `SENSORS_PECI_DIMMTEMP` both `depend on PECI` and `select SENSORS_PECI` plus `PECI_CPU`; `SENSORS_PECI` is a hidden common tristate.
- Integration role: gates whether PECI auxiliary hwmon drivers are built and ensures the PECI CPU support layer is present.
- Risks: `select` can force dependencies on users; no per-platform granularity here, platform matching is deferred to runtime auxiliary IDs.
- Study notes: this subtree is structured as hwmon clients layered on top of a PECI CPU provider, not as standalone bus drivers.

## `sources/bpf-next/drivers/hwmon/peci/Makefile`
Purpose: build rules for PECI hwmon clients.

- Important symbols/config: `peci-cputemp-y := cputemp.o`, `peci-dimmtemp-y := dimmtemp.o`; objects are included via `CONFIG_SENSORS_PECI_CPUTEMP` and `CONFIG_SENSORS_PECI_DIMMTEMP`.
- Integration role: both modules are separate loadable hwmon clients sharing `common.h` logic but no shared compiled object.
- Risks: none visible beyond ordinary Kbuild coupling.
- Study notes: naming matches Kconfig module names directly.

## `sources/bpf-next/drivers/hwmon/peci/common.h`
Purpose: shared cache/update helpers for PECI hwmon sensors.

- Important symbols: `PECI_HWMON_UPDATE_INTERVAL` is `HZ`; `struct peci_sensor_state` stores `valid` and `last_updated`; `struct peci_sensor_data` bundles a `s32 value` with its state; `peci_sensor_need_update()` and `peci_sensor_mark_updated()` implement the cache policy.
- Dependencies: uses `jiffies`, `time_after()`, kernel scalar types.
- Integration role: both `cputemp.c` and `dimmtemp.c` use this to avoid duplicate cache-timing logic.
- Risks: header assumes inclusion in a context where `HZ`, `jiffies`, and `time_after` are already visible.
- Study notes: minimal but central; all sensor freshness semantics in the PECI subtree flow through these helpers.

## `sources/bpf-next/drivers/hwmon/peci/cputemp.c`
Purpose: auxiliary `hwmon` PECI client exposing CPU package/core thermal data, including Die, DTS margin, Tcontrol, Tthrottle, Tjmax, and per-core temperatures.

- Important symbols: `struct peci_cputemp`; `update_temp_target()` reads `PECI_PCS_TEMP_TARGET`; `get_die_temp()`, `get_dts()`, `get_core_temp()` compute cached values; `init_core_mask()` resolves core presence from platform-specific PCI config; `peci_cputemp_ids[]` binds CPU-family-specific `struct cpu_info`.
- Configuration/dependencies: depends on auxiliary bus, `peci`, `peci-cpu`, hwmon core registration with `hwmon_chip_info`, bitmaps, per-family PCI/MMIO access helpers.
- Integration role: attaches to auxiliary devices published by the PECI CPU layer using names like `peci_cpu.cputemp.icx`; exposes channels dynamically through `is_visible()` using `core_mask`.
- Risks: core discovery failure is silently downgraded to “base sensors only”; different thermal-margin formats are family-specific and encoded via function pointer; `crit_hyst_type` currently returns `tcontrol`, which is a semantic policy choice rather than a distinct register read.
- Study notes: modern hwmon style compared to old sysfs-heavy drivers: declarative channel tables, `read`/`read_string` ops, and devm-managed registration.

## `sources/bpf-next/drivers/hwmon/peci/dimmtemp.c`
Purpose: auxiliary PECI hwmon client exposing DIMM temperature and threshold sensors per populated DIMM, with delayed detection to tolerate late memory training.

- Important symbols: `struct peci_dimmtemp`; `check_populated_dimms()` probes `PECI_PCS_DDR_DIMM_TEMP` and builds `dimm_mask`; `update_thresholds()` uses family-specific `read_thresholds_*()` callbacks; `create_dimm_temp_info()` allocates labels and registers hwmon only once useful DIMMs are known.
- Configuration/dependencies: depends on auxiliary bus, PECI CPU helpers, workqueues, bitmaps, devm delayed work, per-platform PCI/MMIO threshold reads.
- Integration role: matches auxiliary IDs like `peci_cpu.dimmtemp.spr`; may defer full hwmon registration by scheduling `detect_work` every 5 seconds until DIMM presence stabilizes.
- Risks: probe can succeed without registering hwmon yet if detection is deferred; all-zero or all-`-EINVAL` cases are ambiguous between “no DIMMs” and “boot not finished”; thresholds and DIMM indexing are highly platform-specific.
- Study notes: good example of asynchronous sensor discovery layered on hwmon; unlike `cputemp`, visibility is driven by a populated-DIMM bitmap discovered at runtime.

## `sources/bpf-next/drivers/hwmon/pmbus/Kconfig`
Purpose: Kconfig menu for PMBus support and individual PMBus hwmon drivers/regulator add-ons.

- Important symbols/config: `menuconfig PMBUS` enables the PMBus core; `SENSORS_PMBUS` is the generic fallback driver; many chip-specific tristates and optional regulator bools/tristates depend on their base sensor driver.
- Integration role: governs both the shared `pmbus_core` and a large catalog of vendor-specific device drivers in this directory.
- Risks: mixed indentation exists in a few entries (`MP2891`, `MP2925`), though semantically still straightforward; some regulator configs default-enable based on their sensor config.
- Study notes: this subtree mixes pure hwmon drivers, hwmon+regulator hybrids, and PSU/fan-control modules under one PMBus umbrella.

## `sources/bpf-next/drivers/hwmon/pmbus/Makefile`
Purpose: Kbuild map from PMBus Kconfig symbols to compiled objects.

- Important symbols/config: `obj-$(CONFIG_PMBUS) += pmbus_core.o`; every chip-specific symbol maps to one object; regulator support is usually built from the same object as the hwmon driver.
- Integration role: central build manifest for the PMBus subtree; shows which drivers are single-file versus multi-source.
- Risks: none visible; ordering only matters to human readers.
- Study notes: useful quick index of supported PMBus devices.

## `sources/bpf-next/drivers/hwmon/pmbus/acbel-fsg032.c`
Purpose: PMBus driver for AcBel FSG032 PSU with a small debugfs extension for firmware version.

- Important symbols: `ACBEL_MFR_FW_REVISION`; `acbel_fsg032_probe()` validates `PMBUS_MFR_ID` and `PMBUS_MFR_MODEL`; `acbel_fsg032_info` declares supported PMBus sensor classes; `acbel_fsg032_init_debugfs()` adds `fw_version`.
- Dependencies: I2C/SMBus block reads, PMBus core, hwmon sysfs via PMBus, debugfs.
- Integration role: thin wrapper over `pmbus_do_probe()` after vendor/model gating.
- Risks: `strncmp(buf, "ACBEL", 5)` and model check assume returned block begins with raw string bytes and ignore short-length mismatches beyond the manual compare; debugfs only shows first 3 bytes of revision.
- Study notes: representative minimalist PMBus driver where quirks are limited to identity checks and extra observability.

## `sources/bpf-next/drivers/hwmon/pmbus/adm1266.c`
Purpose: PMBus driver for ADM1266 sequencer that adds GPIO exposure, debugfs state reporting, RTC setup, and read-only blackbox data via nvmem.

- Important symbols: `struct adm1266_data`; `adm1266_pmbus_block_xfer()` implements the device’s custom write-block/read-block exchange with optional PEC validation; GPIO helpers read `ADM1266_GPIO_STATUS`/`PDIO_STATUS`; `adm1266_config_nvmem()` exposes blackbox logs; `adm1266_set_rtc()` seeds the device clock.
- Dependencies: PMBus core, GPIO subsystem, nvmem, debugfs, CRC8, raw I2C transfers, timekeeping.
- Integration role: far beyond plain hwmon; probe wires multiple Linux subsystems around the PMBus identity and then uses `pmbus_do_probe()` for voltage monitoring.
- Risks: `adm1266_gpio_get_multiple()` uses a suspicious upper bound `ADM1266_GPIO_NR + ADM1266_PDIO_STATUS` instead of `ADM1266_PDIO_NR`; buffer management and PEC handling are hand-rolled; blackbox reads assume records are packed consecutively into a fixed 2048-byte cell.
- Study notes: one of the richest files here; useful for studying how PMBus drivers can act as multi-function device shims without a separate MFD layer.

## `sources/bpf-next/drivers/hwmon/pmbus/adm1275.c`
Purpose: large PMBus driver family for ADM1075/1272/1273/1275/1276/1278/1281/1293/1294/SQ24905C hot-swap and power-monitor chips.

- Important symbols: `struct adm1275_data` tracks per-chip capabilities; coefficient tables encode direct-format transforms; `adm1275_read_word_data()`/`write_word_data()` implement vendor-specific virtual registers and history reset; `adm1275_read_byte_data()` folds manufacturer fault bits into standard PMBus status.
- Configuration/dependencies: PMBus core, SMBus byte/word/block ops, device tree properties `shunt-resistor-micro-ohms`, `adi,power-sample-average`, `adi,volt-curr-sample-average`.
- Integration role: converts a heterogeneous chip family into a uniform PMBus hwmon interface by selecting coefficients/capabilities at probe based on device identity and config registers.
- Risks: probe logic is dense and branch-heavy; many capabilities depend on config-register bits and may silently disable sensors; current/power scaling depends directly on DT shunt value correctness.
- Study notes: strong example of a “family driver” where PMBus direct-format coefficients are runtime-selected from hardware config and chip variant.

## `sources/bpf-next/drivers/hwmon/pmbus/adp1050.c`
Purpose: straightforward PMBus driver for ADP1050/1051/1055 and LTP8800 variants.

- Important symbols: four static `pmbus_driver_info` instances describe feature sets; optional `PMBUS_REGULATOR_ONE("vout")` is enabled for LTP8800 when regulator support is configured; probe pulls `driver_data`/OF match data and calls `pmbus_do_probe()`.
- Dependencies: PMBus core, optional regulator integration via PMBus helper macros.
- Integration role: pure descriptor-based binding, no runtime register quirks shown.
- Risks: behavior is entirely table-driven, so any unsupported device nuance would require extending the info tables or callbacks; no manufacturer/model verification.
- Study notes: simplest style in this directory, useful baseline for what a no-quirk PMBus driver looks like.

## `sources/bpf-next/drivers/hwmon/pmbus/aps-379.c`
Purpose: PMBus driver for Sony APS-379 PSU with explicit correction for nonstandard `VOUT` encoding.

- Important symbols: `APS_379_VOUT_MODE` fakes a fixed exponent; `aps_379_read_vout()` extracts only the linear11 mantissa; `aps_379_read_word_data()` blocks many undocumented-but-nontrustworthy limit registers.
- Dependencies: PMBus core, SMBus byte/word/block ops.
- Integration role: thin quirk layer over `pmbus_do_probe()` after model-string validation against `PMBUS_MFR_MODEL`.
- Risks: many commands are hard-disabled because returned values are “invalid/undocumented”; VOUT correction is based on fixed assumptions about exponent and format; identity check relies only on model string.
- Study notes: good example of a standards-deviating device repaired at the PMBus callback layer rather than inside core code.

## `sources/bpf-next/drivers/hwmon/pmbus/bel-pfe.c`
Purpose: PMBus driver for Bel PFE1100/PFE3000 PSUs, with a platform-data quirk to skip PMBus status checks.

- Important symbols: `enum chips { pfe1100, pfe3000 }`; `pfe_plat_data.flags = PMBUS_SKIP_STATUS_CHECK`; `pfe_driver_info[]` describes one-page and seven-page devices; probe pre-sets `PMBUS_PAGE` to 0 for PFE3000 before probing.
- Dependencies: PMBus core, SMBus byte writes, platform data.
- Integration role: mostly declarative PMBus registration with one critical pre-probe page-reset workaround.
- Risks: global skip-status behavior hides some protocol issues; multi-page PFE3000 assumes fixed semantic meaning of pages 0/1/2/4/5/6 while leaving page 3 unused.
- Study notes: shows how PMBus platform data flags are used to paper over device protocol noncompliance.

## `sources/bpf-next/drivers/hwmon/pmbus/bpa-rs600.c`
Purpose: PMBus driver for BluTek BPA/BPD-RS600 PSUs, primarily correcting broken VIN and power-limit reporting.

- Important symbols: `bpa_rs600_read_byte_data()` masks out nonexistent fan2 bits; `bpa_rs600_read_vin()` repairs a device that treats the linear11 mantissa as unsigned; `bpa_rs600_read_pin_max()` substitutes 700W for a known bogus 1640W firmware value.
- Dependencies: PMBus core, SMBus byte/word/block ops.
- Integration role: model-detecting PMBus wrapper that normalizes a noncompliant PSU enough for core hwmon exposure.
- Risks: many warning/fault limit registers are disabled as undocumented; VIN fix is heuristic based on bit 10; `bpa_rs600_info` is shared for both listed models without variant-specific divergence.
- Study notes: another strong quirk-driver example where returned PMBus data cannot be trusted verbatim.

## `sources/bpf-next/drivers/hwmon/pmbus/crps.c`
Purpose: PMBus driver for Intel Common Redundant Power Supply model `03NK260`.

- Important symbols: `crps_info` exposes standard VIN/VOUT/IIN/IOUT/TEMP/FAN capabilities; probe verifies `PMBUS_MFR_MODEL == "03NK260"` before calling `pmbus_do_probe()`.
- Dependencies: PMBus core, OF matching, SMBus block reads.
- Integration role: simple identity-gated PMBus hwmon registration.
- Risks: only model string is checked; `crps_id` uses `intel_crps185` but probe accepts only one exact MFR model value.
- Study notes: very small driver; almost all behavior is delegated to the PMBus core.

## `sources/bpf-next/drivers/hwmon/pmbus/delta-ahe50dc-fan.c`
Purpose: PMBus driver for a Delta power-shelf fan control module with virtual-page temperature remapping and explicit suppression of dangerous `CLEAR_FAULTS`.

- Important symbols: `ahe50dc_fan_write_byte()` blackholes `PMBUS_CLEAR_FAULTS`; `ahe50dc_fan_read_word_data()` remaps page-1 `temp1` to vendor command `0xd0` and blocks unsupported commands; `ahe50dc_fan_info` uses direct-format coefficients and `PMBUS_PAGE_VIRTUAL`.
- Dependencies: PMBus core and platform-data quirk `PMBUS_NO_CAPABILITY`.
- Integration role: specialized PMBus wrapper for a control module rather than a full PSU.
- Risks: intentionally ignores `CLEAR_FAULTS`, which is safer for this hardware but surprising semantically; command allowlist is narrow, so future device revisions exposing more data would still be hidden.
- Study notes: notable because correctness is defined partly by *not* sending a standard PMBus command.

## `sources/bpf-next/drivers/hwmon/pmbus/dps920ab.c`
Purpose: PMBus driver for Delta DPS920AB PSU with debugfs exposure of manufacturer ID/model and a strict supported-command mask.

- Important symbols: `dps920ab_read_word_data()` and `write_word_data()` whitelist readable/writable commands; `struct dps920ab_data` stores validated strings for debugfs; `dps920ab_init_debugfs()` creates `mfr_id` and `mfr_model` files.
- Dependencies: PMBus core, debugfs, OF matching, SMBus block/word operations.
- Integration role: protects PMBus core from this PSU’s overly optimistic feature advertisement by only allowing datasheet-confirmed operations.
- Risks: writes are limited to `FAN_COMMAND_1`; probe hard-checks manufacturer/model string lengths (`DELTA`, `DPS-920AB` prefix), so firmware changes in branding may break binding.
- Study notes: good example of using PMBus callbacks as a capability firewall.

## `sources/bpf-next/drivers/hwmon/pmbus/fsp-3y.c`
Purpose: PMBus driver for FSP/3Y PSUs with custom logical-to-physical page mapping and a required delay after page switches.

- Important symbols: `struct fsp3y_data`; `page_log_to_page_real()` maps Linux page indices to hardware page IDs; `set_page()` writes `PMBUS_PAGE` then sleeps 20–30 ms because the device lags page changes; `vout_linear_11` detects a noncompliant YH-5151E mode and injects/fixes `VOUT_MODE` and `READ_VOUT`.
- Dependencies: PMBus core, SMBus byte/word ops, delays.
- Integration role: probe auto-detects supported models from `PMBUS_MFR_MODEL`, snapshots current page, and then interposes page-handling on all later reads.
- Risks: page-switch latency is significant and impacts read performance; model support is intentionally limited to tested commands; correctness depends on hard-coded page maps and a fixed sleep window.
- Study notes: useful case where transport timing, not just register format, drives driver design.

## `sources/bpf-next/drivers/hwmon/pmbus/hac300s.c`
Purpose: PMBus driver for Hitron HAC300S PSU, compensating for lack of `PMBUS_VOUT_MODE` and noncompliant linear11 `VOUT` registers.

- Important symbols: `struct hac300s_data` stores a captured exponent; `hac300s_read_byte_data()` fakes `PMBUS_VOUT_MODE`; `hac300s_read_word_data()` strips exponent bits from VOUT-related registers so PMBus core sees only mantissas.
- Dependencies: PMBus core, SMBus byte/word ops, `PMBUS_NO_CAPABILITY` platform-data flag.
- Integration role: probe reads one real `READ_VOUT` word to discover the exponent, then registers a per-device info struct carrying that exponent.
- Risks: assumes one stable exponent applies to all VOUT and VOUT-limit registers; only VOUT path is corrected, so other noncompliance would still leak through.
- Study notes: compact example of adapting a broken PMBus implementation into the core’s expected linear16-style VOUT contract.

## `sources/bpf-next/drivers/hwmon/pmbus/ibm-cffps.c`
Purpose: PMBus driver for IBM Common Form Factor PSUs, with version auto-detection, debugfs diagnostics, vendor-fault translation, and LED control.

- Important symbols: `struct ibm_cffps`; debugfs readers expose input history, CCIN, firmware, max power, on/off config; `ibm_cffps_read_byte_data()`/`read_word_data()` merge `STATUS_MFR_SPECIFIC` bits into standard PMBus fault views; LED handlers drive `CFFPS_SYS_CONFIG_CMD`.
- Dependencies: PMBus core, debugfs, LED class, OF, raw I2C transfer for large history reads, locking via `pmbus_lock_interruptible()`.
- Integration role: extends PMBus hwmon with platform-facing diagnostics and front-panel LED semantics; version detection picks between two page/capability layouts.
- Risks: driver rewrites `client->name` after autodetect; debugfs and LED setup are non-fatal, so observability may vary by memory availability; vendor status mapping is partial and policy-driven.
- Study notes: one of the most feature-rich PSU drivers here; strong example of PMBus plus auxiliary management functions living in one module.

## `sources/bpf-next/drivers/hwmon/pmbus/ina233.c`
Purpose: PMBus driver for INA233 current/power monitor with runtime coefficient calculation and calibration-register programming.

- Important symbols: `calculate_coef()` derives PMBus direct-format `m`/`R` from `Current_LSB`; `ina233_read_word_data()` exposes shunt voltage via virtual `VMON`; probe reads optional properties `shunt-resistor` and `ti,maximum-expected-current-microamp`, computes calibration, writes `MFR_CALIBRATION`, and builds a dynamic `pmbus_driver_info`.
- Dependencies: PMBus core, firmware/device property API, SMBus word writes.
- Integration role: unlike most static-info PMBus drivers, probe synthesizes scaling from board-level electrical parameters before calling `pmbus_do_probe()`.
- Risks: incorrect DT/property values directly distort measurements; calibration must fit `0x7FFF`; VMON scaling converts shunt voltage to the VIN coefficient domain using a hard-coded ratio.
- Study notes: best example in this set of a PMBus driver whose correctness depends on board configuration rather than just chip identity.
