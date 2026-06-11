## `sources/bpf-next/drivers/hwmon/it87.c`
- Purpose: large ISA/Super-I/O hwmon driver for many ITE IT87-family chips, exposing voltages, temperatures, fans, PWM control, alarms, beeps, and VID through sysfs.
- Important symbols/config: `enum chips`, `it87_devices[]` feature table, feature-bit macros (`FEAT_*` / `has_*()`), Super-I/O helpers (`superio_enter/exit`, `superio_inb/inw`), runtime state in `struct it87_sio_data` and `struct it87_data`, and module params `force_id`, `ignore_resource_conflict`, `update_vbat`, `fix_pwm_polarity`.
- Dependencies/integration: uses raw port I/O, platform devices/drivers, hwmon sysfs groups, DMI quirks, and ACPI resource conflict checks. Module init probes SIO ports `0x2e`/`0x4e`, creates platform devices, `it87_probe()` validates EC registers, then builds attribute groups dynamically from chip features and board wiring.
- Risks: lots of board-specific muxing and pin sharing; some chips must stay in config mode (`FEAT_NOCONF`); SMBus must be disabled around EC access; `fix_pwm_polarity` explicitly rewrites fan control and is marked dangerous; direct rerouting of `in7`/GPIO pins can change behavior on marginal boards.
- Study notes: read the control flow in `it87_find() -> it87_device_add() -> it87_probe() -> it87_init_device() -> it87_update_device()`. Most sysfs visibility and behavior come from the feature table plus `skip_*` masks discovered from Super-I/O GPIO configuration.

## `sources/bpf-next/drivers/hwmon/jc42.c`
- Purpose: hwmon driver for JEDEC JC42.4-compatible temperature sensors, common on memory modules.
- Important symbols/config: JC42 register defines, `jc42_chips[]` manufacturer/device-ID match table, `jc42_temp_to_reg()` / `jc42_temp_from_reg()`, `jc42_read()` / `jc42_write()`, config bits such as `JC42_CFG_*`, and `jc42_regmap_config`.
- Dependencies/integration: I2C SMBus word access via regmap, hwmon `with_info` API, optional DT/firmware property `smbus-timeout-disable`, and PM suspend/resume hooks using regcache.
- Risks: hysteresis is quantized to only four hardware levels; sysfs writability depends on config lock bits (`EVENT_LOCK`, `TCRIT_LOCK`); timeout-disable writes the vendor-specific SMBus register opportunistically and assumes opt-in users know the hardware supports it.
- Study notes: detection is strict but simple: scan `0x18..0x1f`, read capability/config/manufacturer/device IDs, then match against `jc42_chips[]`. `data->config` is cached and drives both visibility and hysteresis calculations.

## `sources/bpf-next/drivers/hwmon/k10temp.c`
- Purpose: AMD Family 10h+ CPU temperature monitor, extended for Zen-era package (`Tctl`), die (`Tdie`), and CCD (`TccdN`) readings.
- Important symbols/config: `struct k10temp_data`, function pointers `read_htcreg` / `read_tempreg`, `get_raw_temp()`, `k10temp_get_ccd_support()`, `tctl_offset_table[]`, `show_temp` bitmask, and module param `force` for erratum 319 systems.
- Dependencies/integration: PCI function-3 binding, AMD SMN access (`amd_smn_read`) for Zen, CPU family/model inspection through `boot_cpu_data`, and hwmon `with_info` registration.
- Risks: CCD register formulas are explicitly noted as derived from external experimentation rather than datasheets; family/model tables are hand-maintained and easy to drift; erratum 319 can make readings unreliable; negative temperatures are only preserved for a special 3255 CPU case.
- Study notes: `show_temp` is the central capability mask. Probe chooses one of three register-access strategies (plain PCI, indexed NB access for some F15h, SMN for Zen) and conditionally exposes `Tdie` and `Tccd*`.

## `sources/bpf-next/drivers/hwmon/k8temp.c`
- Purpose: older AMD K8 temperature monitor using northbridge PCI config registers and selector bits to read multiple core/place sensors.
- Important symbols/config: `TEMP_FROM_REG`, `REG_TEMP`, selector bits `SEL_PLACE` / `SEL_CORE`, `struct k8temp_data`, and `is_rev_g_desktop()` for extra temperature offset logic.
- Dependencies/integration: PCI config-space reads/writes, CPU model/stepping/brand extraction from `boot_cpu_data`, mutex-protected selector switching, and hwmon `with_info`.
- Risks: probe uses heuristic “nonzero temp byte” checks to decide whether alternate sensors exist; RevF/RevG invert selector semantics (`swap_core_select`); desktop RevG gets a fixed `21000` mC offset; warning mentions erratum 141, so reported channels can be suspect.
- Study notes: the four exposed temp channels are derived from two selector dimensions, not four independent sensors. The probe sequence intentionally toggles selector bits to discover which combinations are actually usable.

## `sources/bpf-next/drivers/hwmon/kbatt.c`
- Purpose: KEBA auxiliary-bus driver exposing a battery-under-load alarm from an FPGA battery monitoring block.
- Important symbols/config: `KBATT_CONTROL_REG`, `KBATT_STATUS_REG`, `KBATT_CONTROL_BAT_TEST`, `KBATT_STATUS_BAT_OK`, cached timing fields `next_update`/`alarm`, and `kbatt_alarm()` as the real workhorse.
- Dependencies/integration: auxiliary bus (`keba.batt`), MMIO via `devm_ioremap_resource()`, hwmon `with_info`, and a device-managed mutex.
- Risks: every refresh actively switches a test load on, sleeps for `100 ms`, samples status, then switches load off; result is cached for `10 * HZ`, so readers do not get instantaneous state; only one hwmon attribute exists, and the read path assumes that narrow contract.
- Study notes: the driver intentionally models the battery as `in0_min_alarm` only. `kbatt_read()` ignores most of its selector arguments because nothing else is visible.

## `sources/bpf-next/drivers/hwmon/kfan.c`
- Purpose: KEBA auxiliary-bus fan controller driver exporting fan fault/RPM plus PWM control from an FPGA IP block.
- Important symbols/config: `KFAN_STATUS_*` bits, `KFAN_TACHO_REG`, `kfan_count_to_rpm()`, `kfan_get_fault()`, `kfan_set_pwm()`, and the dynamically built `hwmon_channel_info` arrays inside `struct kfan`.
- Dependencies/integration: auxiliary bus (`keba.fan`), MMIO, hwmon `with_info`, and runtime capability detection from the status register (`REGULABLE`, `TACHO`).
- Risks: for non-regulable hardware, any nonzero PWM write is coerced to `0xff`; fault semantics differ depending on whether tachometer support exists; MMIO accesses are unlocked and assume simple hardware semantics.
- Study notes: probe-time status bits completely shape the exported ABI. If `KFAN_STATUS_TACHO` is clear, `fan_input` disappears but `fan_fault` still exists.

## `sources/bpf-next/drivers/hwmon/lan966x-hwmon.c`
- Purpose: platform hwmon driver for LAN966x, combining on-chip PVT temperature sensing with fan tach/PWM control.
- Important symbols/config: polynomial `poly_N_to_temp`, separate register blocks for PVT and fan control, `lan966x_hwmon_enable()`, and the PWM frequency quirk where hardware uses `(freq + 1)` despite datasheet wording.
- Dependencies/integration: platform resources named `"pvt"` and `"fan"`, regmap MMIO, clock framework, polynomial helper, DT match `"microchip,lan9668-hwmon"`, and hwmon `with_info`.
- Risks: temperature reads return `-ENODATA` until `SENSOR_STAT_DATA_VALID`; PVT clock divisor is derived from current clock rate with no explicit range validation beyond field packing; behavior intentionally diverges from datasheet for PWM frequency encoding.
- Study notes: probe flow is linear and clean: get clock, build two regmaps, enable continuous sampling with a managed cleanup action, then register hwmon. The integerized polynomial is the key conversion logic.

## `sources/bpf-next/drivers/hwmon/lattepanda-sigma-ec.c`
- Purpose: direct-port hwmon driver for LattePanda Sigma’s embedded controller because ACPI EC support is intentionally absent/broken on this platform.
- Important symbols/config: EC ports `0x62/0x66`, busy-poll helpers `ec_wait_ibf_clear()` / `ec_wait_obf_set()`, `ec_read_reg16()` rollover-safe pair read, DMI gating tables, and module param `force`.
- Dependencies/integration: DMI checks, raw I/O port reservation, platform driver + manually created platform device, and hwmon `with_info` exposing labeled read-only fan and temperature channels.
- Risks: register map is BIOS-version-specific and documented as verified only on BIOS `5.27`; direct EC polling assumes no competing firmware/ACPI user; timeout/polling is fully busy-wait based; no write support even though a duty register is identified.
- Study notes: the comments are part of the design contract here. The driver is intentionally narrow and guarded by DMI so its hardcoded EC map stays bounded to one board/firmware family.

## `sources/bpf-next/drivers/hwmon/lenovo-ec-sensors.c`
- Purpose: Lenovo ThinkStation EC hwmon driver reading temperatures and fan RPMs through Microchip EMI I/O registers.
- Important symbols/config: `get_ec_reg(page, index)`, DMI-selected `enum systems`, per-model `*_temp_map`, `*_fan_map`, label arrays, and model-specific `lenovo_ec_hwmon_info_*` channel tables.
- Dependencies/integration: DMI gating, raw I/O region `0x0900..0x090c`, platform bundle creation, mutex-serialized EC access, and hwmon `with_info` using per-model label/map indirection.
- Risks: signature validation appears wrong because the four byte comparisons are chained with `&&`, so a partial mismatch would not fail; `lenovo_ec_chip_info.info` is a global mutable pointer rewritten in probe; region management is manual and released in several paths, increasing cleanup fragility.
- Study notes: the exposed channel numbers are logical hwmon channels, while actual EC offsets come from the per-system maps. Read helpers are simple: page 2 for temperatures with a `0x40` bias, page 4 for 16-bit fan current/max values.

## `sources/bpf-next/drivers/hwmon/lineage-pem.c`
- Purpose: I2C hwmon driver for Lineage Compact Power Line power-entry modules using vendor-specific block commands rather than generic PMBus telemetry.
- Important symbols/config: PEM command constants, cached `struct pem_data`, `pem_read_block()`, `pem_update_device()`, and the conversion helpers `pem_get_data()`, `pem_get_input()`, `pem_get_fan()`.
- Dependencies/integration: SMBus block reads plus write-byte support, old-style hwmon sysfs attribute groups, and client attachment behind a PCA9541 master selector as noted in the file header.
- Risks: support detection treats all-zero input/fan blocks as “unsupported”; `PEM_CLEAR_INFO_FLAGS` write in the periodic update path is not checked; telemetry is read-only and vendor-specific, so ABI meaning is tightly coupled to the documented byte layouts.
- Study notes: probe conditionally adds extra attribute groups only if live reads suggest input power/voltage and fan speed features exist. The one-second cache plus info-flag clearing defines the normal refresh behavior.

## `sources/bpf-next/drivers/hwmon/lm63.c`
- Purpose: feature-rich I2C hwmon driver for LM63/LM64/LM96163 sensors, covering local/remote temperature, fan tach, PWM output, and automatic fan lookup tables.
- Important symbols/config: `struct lm63_data`, `lm63_update_device()`, `lm63_update_lut()`, `lm63_init_client()`, conversion macros for 8-bit and 11-bit temperature formats, and dynamic attribute groups for fan support, LM96163 extras, and temp2 type.
- Dependencies/integration: SMBus byte operations, hwmon sysfs groups, OF matching, mutex-protected caches, and per-chip behavior selected from `i2c_get_match_data()`.
- Risks: mixed signed/unsigned remote-temperature encodings on LM96163 complicate conversions; some register writes ignore SMBus return values; lookup-table sanity is only validated when switching to auto mode; `temp2_crit` writability depends on chip/config and is special-cased in visibility logic.
- Study notes: this file is best understood as three layers: chip detection, cached register refresh, then sysfs formatting/control. The LUT path is separate from the normal cache and has its own timeout.

## `sources/bpf-next/drivers/hwmon/lm70.c`
- Purpose: SPI hwmon driver for LM70 and several compatible TI/National temperature sensors with slightly different wire formats.
- Important symbols/config: chip enum `LM70_CHIP_*`, `struct lm70`, `temp1_input_show()`, and the per-chip raw-to-millidegree conversion switch.
- Dependencies/integration: SPI mode 0 only, `spi_write_then_read()` for a 2-byte sample, hwmon sysfs groups, and OF/SPI match tables carrying chip type as match data.
- Risks: no caching or retry path; conversion correctness depends entirely on the selected chip variant and its bit layout; TMP125 needs explicit sign extension from a nonstandard sign position.
- Study notes: almost all logic is in `temp1_input_show()`. The driver is a good example of a minimal hwmon wrapper around a protocol-specific frame decoder.

## `sources/bpf-next/drivers/hwmon/lm73.c`
- Purpose: straightforward I2C hwmon driver for LM73 temperature sensors, with programmable min/max thresholds and configurable conversion-rate/resolution.
- Important symbols/config: LM73 register definitions, `lm73_convrates[]`, `struct lm73_data { ctrl }`, `temp_show()/temp_store()`, `convrate_show()/convrate_store()`, and `maxmin_alarm_show()`.
- Dependencies/integration: SMBus byte and word access, hwmon sysfs attribute groups, OF match `"ti,lm73"`, and detect-time sanity checks on control/config/ID registers.
- Risks: `update_interval` is really a small bucketized resolution/conversion selector, not an arbitrary interval; the cached `ctrl` byte is only refreshed on some paths; no richer caching layer exists, so most reads hit hardware directly.
- Study notes: temperature math is simple but easy to misread: the device stores signed values left-shifted by 5, and the driver converts with integer division to preserve sign. Detection wisely prefers byte reads before the final word-ID read to avoid confusing unrelated devices.
