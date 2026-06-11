## `sources/bpf-next/drivers/rtc/rtc-pcf2127.c`
- Purpose: multi-variant RTC driver for NXP `PCF2127`, `PCF2129`, and `PCF2131`, supporting RTC time/alarm, watchdog, tamper timestamps, optional NVMEM, and both I2C/SPI transports.
- Important symbols/config: `struct pcf21xx_config` drives per-chip register layout/capabilities; `struct pcf21xx_ts_config` describes timestamp inputs; `pcf21xx_cfg[]` is the central variant table; `pcf2127_rtc_ops` and watchdog ops bind into the RTC/watchdog subsystems.
- Dependencies: `regmap`, `rtc`, `watchdog`, `nvmem`, OF match data, I2C/SPI bus glue. I2C uses a custom `regmap_bus` because register reads require a STOP between address write and data read.
- Integration role: one common core `pcf2127_probe()` is reused by both transport drivers; it allocates the RTC, sets variant-specific alarm/timestamp sysfs groups, configures watchdog mode, interrupt routing, and registers optional battery-backed SRAM as NVMEM.
- Risks: the hardware quirk “reading `CTRL2` stops/resets watchdog value” shapes much of the code; callers must re-ping via `pcf2127_wdt_active_ping()`. `pcf2127_watchdog_init()` is called without checking its return value in `pcf2127_probe()`, so watchdog init/registration failures can be silently ignored.
- Study notes: `PCF2131` is materially different: different register map, four timestamps, interrupt mask registers, special STOP/CPR sequence for writes, and different SPI flag behavior. The `timestamp{0..3}` sysfs API is the userspace hook for tamper capture.

## `sources/bpf-next/drivers/rtc/rtc-pcf85063.c`
- Purpose: RTC driver family for `PCF85063*` and Micro Crystal `RV8263/RV8063`, with time/alarm, drift offset calibration, 1-byte battery-backed RAM, optional IRQ wake, and optional clock-output registration.
- Important symbols/config: `struct pcf85063_config` carries `regmap` layout plus `has_alarms`/`force_cap_7000`; the per-variant `config_*` objects select register span and capabilities; `pcf85063_rtc_ops` exposes time, alarm, offset, and `RTC_VL_READ`.
- Dependencies: `regmap`, RTC core, common clock framework, NVMEM, I2C/SPI, OF properties like `quartz-load-femtofarads` and `clock-output-names`.
- Integration role: `pcf85063_probe()` is the shared core; bus-specific probes only build the right regmap and config. Alarm IRQs are optional and enable wake IRQ handling. `devm_rtc_nvmem_register()` exposes the single RAM byte.
- Risks: software reset on oscillator-stop is automatic for the `PCF85063A` path, which is good for recovery but hides power-loss history once rewritten. Clock-output handling reads/writes `CTRL2`, so consumers of alarm bits and clkout bits share one control register.
- Study notes: offset calibration is implemented with two step sizes (`4340` and `4069`) and chooses the lower-error encoding. `rv8063` differs mainly by SPI flag masks and forced 7000 fF load.

## `sources/bpf-next/drivers/rtc/rtc-pcf8523.c`
- Purpose: I2C RTC driver for `PCF8523`/`RV8523`, supporting time, minute-resolution alarms, drift offset calibration, backup-switch mode control, quartz load selection, and wake IRQs.
- Important symbols/config: register block starts at `CONTROL1/2/3`; `PCF8523_CONTROL3_PM` encodes backup-switch behavior; `pcf8523_rtc_ops` includes `param_get/set` for `RTC_PARAM_BACKUP_SWITCH_MODE` and `read/set_offset`.
- Dependencies: `regmap`, RTC core, OF property `quartz-load-femtofarads`, PM wake IRQ helpers.
- Integration role: `pcf8523_probe()` sets capacitance, clears standby power mode if oscillator-stop is set, configures timer/clkout register `0x0f` when IRQ is present, and registers wakeup support.
- Risks: `pcf8523_rtc_set_alarm()` allocates `u8 regs[5]`, initializes only four entries, then bulk-writes `sizeof(regs)` starting at `PCF8523_REG_MINUTE_ALARM`; that appears to write one unintended byte past the 4 alarm registers and uses uninitialized data.
- Study notes: this driver explicitly treats oscillator-stop and STOP bit as invalid-time conditions. Backup-switch mapping is richer than many RTC drivers and is worth comparing with `pcf2127`’s similar `RTC_PARAM_BACKUP_SWITCH_MODE` handling.

## `sources/bpf-next/drivers/rtc/rtc-pcf85363.c`
- Purpose: I2C RTC driver for `PCF85263` and `PCF85363`, with time/alarm support, optional IRQ wake, load-capacitance tuning, and variant-dependent NVRAM exposure.
- Important symbols/config: `struct pcf85x63_config` selects regmap span plus `num_nvram`; `pcf_85263_config` exposes 1-byte `CTRL_RAMBYTE`, while `pcf_85363_config` exposes a 64-byte RAM window at `CTRL_RAM`; `rtc_ops` implements alarm support.
- Dependencies: `regmap`, RTC, NVMEM, OF match data, I2C.
- Integration role: `pcf85363_probe()` chooses config from OF data, sets quartz load, configures `INTA` pin for wake/alarm use, registers up to two NVMEM devices, and exposes alarm only when IRQ or wakeup-source is present.
- Risks: `nvmem_cfg[]` is a static mutable array whose `.priv` field is rewritten per probe, which is fragile if multiple devices probe concurrently or lifetime assumptions change. Alarm enable uses only `INTA_EN`/`FLAGS_A1F`; second alarm block is defined in registers but not surfaced.
- Study notes: the `set_time()` sequence uses `CTRL_STOP_EN` plus `RESET_CPR` before rewriting the calendar registers. This file is a good example of one driver handling two closely related RTCs by swapping NVRAM backends and register ranges.

## `sources/bpf-next/drivers/rtc/rtc-pcf8563.c`
- Purpose: I2C RTC driver for `PCF8563` and compatible variants, with time/alarm, low-voltage reporting, optional clock-output provider, and wake-capable alarm IRQs.
- Important symbols/config: `PCF8563_MO_C` is the century bit with ambiguous semantics; `struct pcf8563` stores `c_polarity` to interpret it heuristically; `pcf8563_clkout_ops` implements the common-clock output.
- Dependencies: `regmap`, RTC core, common clock framework, I2C, OF compatibles.
- Integration role: `pcf8563_probe()` sets timer to lowest frequency for power saving, clears status/interrupts, registers the RTC, and optionally exposes the square-wave output as a clock provider.
- Risks: century handling is heuristic and only reliable within the assumed `1970..2069` window; `set_time()` depends on `c_polarity`, which is learned from prior reads, so century-bit behavior is variant- and history-sensitive.
- Study notes: unlike newer chips, alarm accuracy is minute-only. The clkout registration path disables output first, then re-exposes it through CCF with selectable `32768/1024/32/1 Hz`.

## `sources/bpf-next/drivers/rtc/rtc-pcf8583.c`
- Purpose: legacy I2C RTC+RAM driver for `PCF8583`, handling a hardware calendar with only a 2-bit year field by storing the full year in RTC RAM.
- Important symbols/config: `pcf8583_get_datetime()` reads 6 calendar bytes; `CMOS_YEAR`/`CMOS_CHECKSUM` are RAM locations used to preserve the full year and checksum; control helpers manage STOP/HOLD bits.
- Dependencies: raw `i2c_transfer`/`i2c_master_send` rather than `regmap`; RTC core; device-private cached control byte.
- Integration role: `read_time()` repairs full-year state by comparing the RTC’s 2-bit year against the RAM copy; `set_time()` updates both the RTC date registers and the CMOS-style year/checksum shadow in RAM.
- Risks: correct year reconstruction depends on RTC RAM contents staying valid; if RAM is corrupted or uninitialized, full-year decoding can be wrong even when the date digits look plausible. No alarm or IRQ support is exposed.
- Study notes: this is a useful example of a driver compensating for hardware date-range limits in software, but the persistence format is driver-specific and not self-describing.

## `sources/bpf-next/drivers/rtc/rtc-pic32.c`
- Purpose: platform RTC driver for PIC32 MMIO RTC hardware with time, alarm, periodic interrupt frequency programming, and explicit clock gating around register access.
- Important symbols/config: `PIC32_RTCCON*` and `PIC32_RTCALRM*` control the block; `pic32_rtc_alarm_clk_enable()` separately keeps the RTC clock active while alarming; `pic32_rtcops` includes `proc` output.
- Dependencies: MMIO, platform clock API, platform IRQ/resource handling, RTC core, PIC32-specific `PIC32_SET/PIC32_CLR` register accessor macros from platform headers.
- Integration role: `probe()` maps MMIO, enables clock, unlocks/configures the RTC, registers the RTC, sets periodic frequency, and installs a single alarm IRQ handler that reports `RTC_AF|RTC_IRQF`.
- Risks: `pic32_rtc_setalarm()` clears alarm registers and toggles alarm enable, but never programs `alrm->time` into the alarm MMIO registers; the read path decodes stored alarm time, so set/read are not symmetric. `pic32_rtc_getalarm()` also leaves `tm_year` without the `+100` adjustment used by normal time reads.
- Study notes: this driver is more “SoC block” than “external RTC chip”; almost every access is bracketed by `clk_enable()/clk_disable()`, which is central to its behavior and power model.

## `sources/bpf-next/drivers/rtc/rtc-pl030.c`
- Purpose: minimal AMBA RTC driver for ARM PrimeCell `PL030`, exposing current time and a simple match register as alarm storage.
- Important symbols/config: `RTC_DR`, `RTC_MR`, `RTC_LR`, `RTC_CR`; `pl030_set_time()` writes `RTC_LR` with `+1 second` because the load register takes effect on the next 1 Hz edge.
- Dependencies: AMBA bus, direct MMIO, classic `request_irq/free_irq`, RTC core.
- Integration role: `probe()` requests AMBA regions, maps the block, clears control/EOI, registers an IRQ, and exposes read/set time plus read/set alarm in `pl030_ops`.
- Risks: the IRQ handler only acknowledges `RTC_EOI`; it never calls `rtc_update_irq()`, and the RTC ops do not implement `alarm_irq_enable`, so this is effectively storage for a match value rather than a full alarm/wakeup integration.
- Study notes: the `+1 second` write compensation is the main hardware nuance. Everything else is intentionally bare-bones.

## `sources/bpf-next/drivers/rtc/rtc-pl031.c`
- Purpose: AMBA RTC driver for ARM PrimeCell `PL031` plus STMicro variants, with vendor-specific time/alarm formats, optional “clockwatch,” and wake-capable alarm IRQ support.
- Important symbols/config: `struct pl031_vendor_data` selects ops, range, IRQ flags, and ST quirks; `pl031_stv2_tm_to_time()` / `pl031_stv2_time_to_tm()` convert the ST v2 packed calendar/year format.
- Dependencies: AMBA bus, MMIO, RTC core, PM wake IRQ helpers.
- Integration role: `pl031_probe()` duplicates variant ops, enables the block, applies ST weekday-reset correction, registers the RTC, and wires the single IRQ into `pl031_interrupt()`.
- Risks: behavior varies materially by AMBA ID, not just compatible name; ST v2 uses a shared IRQ and special suspend flags, so debugging alarm issues requires knowing which vendor table was selected. Alarm is the only interrupt surfaced even though ST blocks also define periodic timer registers.
- Study notes: the ST v2 path supports years `0000..9999`, unlike the original 32-bit-seconds variants. The weekday-fix logic for `2000-01-01` is a notable hardware workaround.

## `sources/bpf-next/drivers/rtc/rtc-pm8xxx.c`
- Purpose: Qualcomm PM8xxx-family PMIC RTC driver with optional “raw seconds + stored offset” mode, alarm support, and offset persistence in NVMEM or UEFI.
- Important symbols/config: `struct pm8xxx_rtc_regs` abstracts per-PMIC register locations; `allow-set-time` decides whether writes go to hardware or only update `offset`; `qcom,uefi-rtc-info` enables EFI-backed offset storage fallback.
- Dependencies: parent PMIC `regmap`, RTC core, NVMEM consumer API, optional EFI variable API, platform IRQ/wake IRQ.
- Integration role: `probe()` picks register layout from OF match, enables the RTC block, optionally loads an offset from NVMEM/UEFI, registers alarm IRQ handling, and exposes a normal RTC interface to userspace while hiding the raw/offset split.
- Risks: if `allow-set-time` is absent and neither NVMEM offset cell nor UEFI storage is available, `set_time()` can only fail. Offset is `u32`, so semantics are bounded by 32-bit second counters and wrap assumptions.
- Study notes: `pm8xxx_rtc_update_offset()` deliberately defers small drift-induced writes until shutdown to reduce flash wear. `__pm8xxx_rtc_set_time()` follows a careful multi-step write ordering mandated by the hardware.

## `sources/bpf-next/drivers/rtc/rtc-ps3.c`
- Purpose: PS3 platform RTC shim that reads a hypervisor RTC value and applies an OS-maintained offset.
- Important symbols/config: `read_rtc()` calls `lv1_get_rtc()`, while `ps3_os_area_get_rtc_diff()` / `ps3_os_area_set_rtc_diff()` provide the mutable Unix-time delta.
- Dependencies: PS3 platform support, LV1 hypervisor calls, RTC core.
- Integration role: the driver does not touch hardware registers directly; it registers a simple RTC where reads are `hypervisor_rtc + saved_diff` and writes update only the saved diff.
- Risks: `read_rtc()` uses `BUG_ON(result)`, so a failed hypervisor call is fatal rather than recoverable. No alarm or wake integration exists.
- Study notes: this is conceptually closer to a virtualization-time adapter than a traditional RTC chip driver.

## `sources/bpf-next/drivers/rtc/rtc-pxa.c`
- Purpose: platform RTC driver for PXA27x/PXA3xx blocks, layered partly on shared SA1100 RTC support and exposing time, alarm, update, and periodic IRQ features.
- Important symbols/config: register packing helpers `ryxr_calc()`, `rdxr_calc()`, and `tm_calc()` convert between RTC register format and `rtc_time`; `RTSR_*` bits control alarm/update/periodic interrupt paths.
- Dependencies: MMIO, platform IRQ/resources, RTC core, shared `rtc-sa1100.h` helper/subdevice setup.
- Integration role: `probe()` maps the block, opens both RTC IRQ lines, initializes the SA1100 sub-RTC state, clears interrupt enables, registers the RTC, and enables device wake capability.
- Risks: `pxa_rtc_open(dev)` is called in probe and its return value is ignored, so IRQ setup failures do not abort driver initialization. The driver mixes raw register access with the SA1100 helper layer, so failures there affect more than one abstraction boundary.
- Study notes: this driver is richer than many chip RTCs because it exposes periodic/update IRQ infrastructure and a `/proc` view of trim/divider/frequency state.

## `sources/bpf-next/drivers/rtc/rtc-r7301.c`
- Purpose: platform RTC driver for Epson `RTC-7301SF/DG`, using banked nibble-wide registers accessed through `regmap` over MMIO.
- Important symbols/config: `rtc7301_select_bank()` switches register banks via control bits; `rtc7301_get_time()`/`rtc7301_write_time()` translate split-digit registers; optional alarm IRQ support comes from bank 1 `RTC7301_ALARM_CONTROL`.
- Dependencies: MMIO-backed `regmap`, platform IRQ/resource handling, RTC core, device property `reg-io-width`.
- Integration role: `probe()` chooses 8-bit or 32-bit-stride regmap layout, initializes timer control in bank 2, registers the RTC, and optionally installs a shared IRQ handler for alarm status.
- Risks: low-level helpers `rtc7301_read()`, `rtc7301_write()`, and `rtc7301_update_bits()` ignore regmap return codes, so bus/MMIO failures are silently dropped. Time writes do not wait for busy to clear after restart, only reads do.
- Study notes: this is a good example of a digit-oriented RTC represented via generic `rtc_time` helpers while preserving banked/nibble hardware layout.

## `sources/bpf-next/drivers/rtc/rtc-r9701.c`
- Purpose: simple SPI RTC driver for Epson `RTC-9701JE`, exposing only current time read/write.
- Important symbols/config: register constants `RSECCNT`..`R100CNT`; `write_reg()` sends two-byte SPI writes, `read_regs()` loops one register at a time with `spi_write_then_read()`.
- Dependencies: SPI core, BCD helpers, RTC core.
- Integration role: `probe()` sanity-checks the device by reading `R100CNT` and expecting `0x20`, then registers a small RTC with 2000..2099 range.
- Risks: the probe signature is hard-coded to one register value and may be brittle if compatible parts or unusual century contents differ. Weekday and century registers are not surfaced, and there is no alarm handling.
- Study notes: the implementation is intentionally narrow; useful mainly as a reference for very small SPI RTC drivers.

## `sources/bpf-next/drivers/rtc/rtc-rc5t583.c`
- Purpose: RTC subdevice driver for the Ricoh `RC5T583` PMIC, supporting time and a year-based alarm delivered through the PMIC interrupt tree.
- Important symbols/config: `NUM_TIME_REGS`, `NUM_YAL_REGS`, `SET_YAL`, and `GET_YAL_STATUS` describe the RTC and year-alarm register blocks; `rc5t583_rtc_ops` exposes read/set time and alarm enable.
- Dependencies: parent `rc5t583` MFD device/regmap, platform IRQ base from platform data, RTC core.
- Integration role: `probe()` clears pending RTC IRQ bits, zeroes the adjust register, derives the RTC IRQ from `irq_base + RC5T583_IRQ_YALE`, requests a threaded IRQ, and registers the RTC device.
- Risks: if `irq_base <= 0`, probe warns and returns `ret` without registering the RTC device, which means the driver can appear to probe successfully while providing no RTC instance. The interrupt routing depends on legacy platform data rather than runtime discovery.
- Study notes: alarm support is “Y-alarm” only, not a generic multi-mode alarm block. This file is tightly coupled to the parent PMIC integration model.

## `sources/bpf-next/drivers/rtc/rtc-rc5t619.c`
- Purpose: RTC driver for Ricoh `RC5T619`/`RN5T618` PMICs, with time, year alarm, power-on initialization recovery, and 12h/24h conversion helpers.
- Important symbols/config: `CTRL1_ALARM_ENABLED`, `CTRL1_24HR`, `CTRL2_PON`, `MONTH_CENTFLAG`, and `MDAY_DAL_EXT` drive encoding; `rtc5t619_12hour_*()` handles 12-hour register conversion.
- Dependencies: parent `rn5t618` MFD/regmap/IRQ domain, RTC core, platform device glue.
- Integration role: `probe()` locates the PMIC IRQ, disables periodic RTC mode, clears power-on/alarm flags, requests the alarm IRQ if available, and registers the RTC with a `1900..2099` range.
- Risks: `rc5t619_rtc_set_alarm()` mutates the caller-supplied `alrm->time.tm_mon` by incrementing it in place. `read_time()` rejects reads while `CTRL2_PON` is set, so the block stays invalid until explicit setup/set-time completes.
- Study notes: unlike simpler PMIC RTCs, this one preserves century via a month high bit and can operate in either 12h or 24h mode depending on control register state.

## `sources/bpf-next/drivers/rtc/rtc-renesas-rtca3.c`
- Purpose: platform RTC driver for Renesas RTCA-3 hardware, with time/alarm, periodic-IRQ-assisted alarm programming, automatic error adjustment, runtime PM, and wake support.
- Important symbols/config: `RCR1/RCR2/RSR/RADJ` are central; `struct rtca3_priv` tracks alarm-setup completion state; `rtca3_initial_setup()` configures 24h/calendar mode and error-adjustment parameters from the 32 kHz clock.
- Dependencies: MMIO, runtime PM, reset control, clock framework, multiple named IRQs (`alarm`, `period`, `carry`), RTC core.
- Integration role: `probe()` powers up the block, deasserts reset, enables the always-on counter clock, performs hardware initialization, requests IRQs, registers the RTC, and marks the device wake-capable.
- Risks: alarm programming is timing-sensitive and multi-phase: it writes registers, enables periodic IRQs, waits for two `1/64 s` interrupts, then enables `AIE`. Suspend returns `-EBUSY` if this sequence is in flight. Resume contains recovery logic because deep sleep can lose visible `AF` state.
- Study notes: offset support is unusually sophisticated, mapping ppb requests onto hardware “cycles per 10s/60s” adjustment modes. The explicit “three empty reads after writes” and “wait 6 clock cycles” rules come straight from hardware timing requirements.

## `sources/bpf-next/drivers/rtc/rtc-rk808.c`
- Purpose: RTC driver for Rockchip PMICs (`RK808` family and `RK817`-style variants), with time/alarm and a Rockchip-specific calendar translation workaround.
- Important symbols/config: `struct rk_rtc_compat_reg` abstracts register layout differences; `rockchip_to_gregorian()` / `gregorian_to_rockchip()` implement the “November has 31 days” hardware calendar correction anchored to `2016-01-01`.
- Dependencies: parent `rk808` MFD regmap/variant, platform IRQ, RTC core.
- Integration role: `probe()` selects the correct register map based on PMIC variant, enables shadowed-time reads, clears status, requests the alarm IRQ, and registers the RTC.
- Risks: calendar conversion is driver-defined and must match all other software touching the same RTC; mismatched firmware/userspace assumptions will create silent date skew. `rk808_rtc_set_time()` and `rk808_rtc_setalarm()` mutate the supplied `rtc_time` structs during Gregorian/Rockchip conversion.
- Study notes: the most distinctive part of this file is not bus glue but the calendar translation layer. Alarm enable is a simple bit in the interrupt register; the IRQ handler just clears status and reports `RTC_AF`.

## `sources/bpf-next/drivers/rtc/rtc-rp5c01.c`
- Purpose: platform RTC + NVRAM driver for Ricoh `RP5C01`, using mode-switched nibble registers and exposing RAM through Linux NVMEM.
- Important symbols/config: mode values `MODE00/MODE01/RAM_BLOCK10/RAM_BLOCK11` determine whether registers represent time, alarm metadata, or RAM; `rp5c01_lock()` / `rp5c01_unlock()` serialize mode switching.
- Dependencies: MMIO, RTC core, NVMEM framework, platform device.
- Integration role: `probe()` maps the register file, allocates the RTC, registers NVMEM using the two 13-nibble RAM banks, and registers read/set time ops.
- Risks: the hardware only stores a two-digit year, so the driver uses a `<=69 => +100` heuristic for centuries. NVRAM access depends on careful mode switching under a spinlock; any unsynchronized external access would corrupt reads/writes.
- Study notes: the NVRAM mapping is unusual: each stored byte is split into high nibble in RAM block 10 and low nibble in RAM block 11, mirroring AmigaOS conventions.

## `sources/bpf-next/drivers/rtc/rtc-rs5c313.c`
- Purpose: RTC driver for Ricoh `RS5C313`, implemented as a platform driver with board-specific bit-banged serial access; on visible code paths it is effectively SH LANDISK-specific.
- Important symbols/config: `RS5C313_CNTREG_*` and address constants define the nibble-wide register protocol; `rs5c313_read_reg()` / `write_reg()` build the serial transactions on top of LANDISK GPIO-like raw registers.
- Dependencies: raw MMIO/bit-banging, `CONFIG_SH_LANDISK` port helpers, RTC core, platform device.
- Integration role: `probe()` initializes the serial port pins, checks the XSTP bit, resets the chip to `2000-01-01` if invalid, and registers the RTC device.
- Risks: portability is extremely limited in visible code: the transport layer is compiled only for LANDISK-style hardware. Recovery logic rewrites the clock on oscillator-stop, which is safe operationally but destroys prior time state.
- Study notes: this is a good example of a driver where transport dominates the implementation: nearly all logic is about serializing 4-bit register accesses via GPIO-style toggling.

## `sources/bpf-next/drivers/rtc/rtc-rs5c348.c`
- Purpose: SPI RTC driver for Ricoh `RS5C348`, supporting time read/write with 12h/24h interpretation based on chip configuration.
- Important symbols/config: `RS5C348_CMD_*` encodes single/burst SPI commands; `RS5C348_BIT_24H`, `RS5C348_BIT_XSTP`, and `RS5C348_BIT_VDET` drive mode and validity checks; `struct rs5c348_plat_data` stores whether hardware is in 24-hour mode.
- Dependencies: SPI core, RTC core, BCD helpers. The header comment states the board must configure SPI as mode 1 with active-high chip select.
- Integration role: `probe()` sanity-checks the part, reads `CTL1` to determine 12h/24h mode, allocates the RTC, and registers only time ops.
- Risks: transport assumptions are board-critical; if SPI mode or CS polarity is wrong, the driver has no fallback. No alarm support is implemented even though control registers are visible.
- Study notes: both read and write intentionally prepend extra SPI traffic before the seconds register to span the carry window and avoid inconsistent snapshots.
