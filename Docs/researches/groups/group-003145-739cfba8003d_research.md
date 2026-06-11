## `sources/bpf-next/drivers/rtc/rtc-jz4740.c`
- Purpose: Ingenic JZ47xx/JZ4780 platform RTC driver with time/alarm support, wake IRQ hookup, optional poweroff handling, and optional exported `clk32k`.
- Important symbols/configuration: `struct jz4740_rtc`, SoC type enum, write sequencing via `jz4740_rtc_wait_write_ready()` and `jz4780_rtc_enable_write()`, scratchpad magic `0x12345678` used to validate initialized time, DT compatibles in `jz4740_rtc_of_match`, wake/reset timing properties `ingenic,reset-pin-assert-time-ms` and `ingenic,min-wakeup-pin-assert-time-ms`.
- Dependencies/integration: platform/MMIO driver using Linux RTC core, common clock framework, DT wakeup/power-controller properties, `dev_pm_set_wake_irq()`, and global `pm_power_off`.
- Risks/study notes: read path rejects uninitialized RTC via scratchpad check; seconds register is double-read to avoid torn updates; `jz4740_rtc_ctrl_set_bits()` preserves interrupt flag bits to avoid accidental clear; `dev_for_power_off`/`pm_power_off` is global state; wakeup/reset tick masking code clamps by mask value rather than explicit max count semantics.

## `sources/bpf-next/drivers/rtc/rtc-loongson.c`
- Purpose: Loongson RTC driver for TOY-based hardware, with alarm/wakeup support and per-SoC workarounds for broken control/alarm blocks.
- Important symbols/configuration: `struct loongson_rtc_config` selects `pm_offset` and workaround flags; `fix_year` compensates for 6-bit alarm year hardware bug; `loongson_rtc_alarm_setting()` disables alarm feature when unsupported; OF and ACPI match tables map to config structs.
- Dependencies/integration: platform/MMIO via regmap, RTC core, optional ACPI fixed-event handler, PM-domain registers at `pm_base` for wake enable/status, and wakeup-capable IRQs.
- Risks/study notes: `fix_year` is derived in `read_time`, so alarm year interpretation depends on time having been read/set in current era; LS1C/LS2K0300 disable alarm feature entirely; control register accesses are skipped on workaround platforms to avoid hangs.

## `sources/bpf-next/drivers/rtc/rtc-lp8788.c`
- Purpose: RTC subdriver for TI LP8788 MFD, exposing time and one selected alarm source.
- Important symbols/configuration: `struct lp8788_rtc`, alarm selector arrays (`addr_alarm_sec`, `addr_alarm_en`, masks/shifts), weekday bit conversions `_to_tm_wday()` / `_to_lp8788_wday()`, unlock sequence via `lp8788_rtc_unlock()`.
- Dependencies/integration: depends on LP8788 MFD services (`lp8788_read_multi_bytes`, `lp8788_write_byte`, `lp8788_update_bits`), platform IRQ resources, and IRQ-domain mapping from the parent MFD.
- Risks/study notes: weekday register is treated as read-only for time writes; `lp8788_set_alarm()` forcibly sets `alarm->enabled = 1` before programming enable bit; missing alarm IRQ resource only disables IRQ handling, not basic RTC timekeeping.

## `sources/bpf-next/drivers/rtc/rtc-lpc24xx.c`
- Purpose: RTC driver for LPC178x/18xx/43xx-family hardware with MMIO time/alarm support.
- Important symbols/configuration: consolidated time register decode macros `CT0_*`, `CT1_*`, `CT2_*`; clock control bits `LPC24XX_CLKEN`/`LPC178X_CCALEN`; alarm mask register `AMR` uses `0` to enable matching and `0xff` to disable all alarm fields.
- Dependencies/integration: platform resources, two clocks (`rtc` and `reg`), RTC core, IRQ for alarm delivery.
- Risks/study notes: code writes raw `tm_mon`/`tm_year` values without visible normalization, so semantics depend on hardware expecting `struct rtc_time` style or caller validation; `read_alarm()` checks `LPC24XX_RTCCIF` for pending, although interrupt handler uses `LPC24XX_RTCALF` for alarm cause.

## `sources/bpf-next/drivers/rtc/rtc-lpc32xx.c`
- Purpose: LPC32xx RTC driver with persistent power-domain-aware initialization, basic alarm support, and PM hooks.
- Important symbols/configuration: dual counter model (`UCOUNT`/`DCOUNT`), match register `MATCH0` for alarm, persistent init key `LPC32XX_RTC_KEY_ONSW_LOADVAL`, PM ops for suspend/resume/freeze/thaw.
- Dependencies/integration: platform MMIO/IRQ, RTC core, optional wakeup on alarm, separate always-on RTC domain semantics.
- Risks/study notes: first probe conditionally reinitializes hardware only if magic key is absent; alarm IRQ handler disables alarm and writes `0xFFFFFFFF` to prevent retriggering; `alarm_enabled` is driver state, so thaw/re-enable logic depends on software state staying coherent across PM phases.

## `sources/bpf-next/drivers/rtc/rtc-m41t80.c`
- Purpose: I2C RTC driver for ST M41T80-family chips, with optional alarm IRQ, square-wave clock export, battery status reporting, and optional watchdog support.
- Important symbols/configuration: feature flags (`M41T80_FEATURE_*`) selected by ID/DT match; RTC/alarm BCD register maps; oscillator failure handling via `M41T80_FLAGS_OF`; square-wave clock ops under `CONFIG_COMMON_CLK`; watchdog path under `CONFIG_RTC_DRV_M41T80_WDT`.
- Dependencies/integration: SMBus block/byte ops, RTC core, OF clock provider, optional PM wake IRQ, optional misc watchdog device plus reboot notifier.
- Risks/study notes: `read_time()` rejects time if oscillator-failure bit is set; `set_time()` may add 4 seconds and perform a 4-second kickstart delay to clear `OF`; watchdog implementation uses global `save_client` and singleton misc device, so it is effectively single-instance.

## `sources/bpf-next/drivers/rtc/rtc-m41t93.c`
- Purpose: SPI RTC driver for ST M41T93 with read/set time only.
- Important symbols/configuration: multi-byte write burst starting at register 0, century encoding in `CENT_HOUR`, status bits `ST`, `OF`, `BL`, `HT`.
- Dependencies/integration: SPI core and RTC core only; no alarm or NVMEM support visible.
- Risks/study notes: `get_time()` clears `HT` on read and warns if `OF` or `BL` are set; `set_time()` rejects pre-2000 dates and contains oscillator-failure recovery by toggling `ST`; probe sanity-checks weekday register upper bits.

## `sources/bpf-next/drivers/rtc/rtc-m41t94.c`
- Purpose: SPI RTC driver for ST M41T94 with basic time read/write.
- Important symbols/configuration: stop/halt bits `M41T94_BIT_STOP` and `M41T94_BIT_HALT`; century enable/bit encoding in hour register (`CEB`/`CB`).
- Dependencies/integration: SPI core and RTC core.
- Risks/study notes: `read_time()` clears halt/stop bits opportunistically before reading; century interpretation treats either `CB` set or `CEB` cleared as years >= 2000; no explicit error checking on per-register reads after initial stop/halt clearing.

## `sources/bpf-next/drivers/rtc/rtc-m48t35.c`
- Purpose: Platform MMIO driver for M48T35 Timekeeper RAM RTC block.
- Important symbols/configuration: memory-mapped register layout differs for `CONFIG_SGI_IP27`; read/write gating uses control bits `M48T35_RTC_READ` and `M48T35_RTC_SET`.
- Dependencies/integration: platform memory resource, RTC core, BCD conversion helpers.
- Risks/study notes: year encoding is 1970-relative and limited to visible range checks (`1970..2139` effectively, then tightened by `yrs > 169`); weekday/yday are intentionally ignored on read because hardware weekday is only reliable after initialization.

## `sources/bpf-next/drivers/rtc/rtc-m48t59.c`
- Purpose: RTC/NVRAM driver for M48T59-family parts, supporting both memory-mapped and I/O-mapped access, optional alarms, and nvmem export.
- Important symbols/configuration: access macros dispatch through platform data callbacks; chip type in `m48t59_plat_data->type` selects register offset and alarm availability; NVRAM hooks `m48t59_nvram_read/write()` register battery-backed storage below the RTC register window.
- Dependencies/integration: platform resources plus optional platform-supplied byte ops, RTC core, nvmem subsystem, optional IRQ.
- Risks/study notes: alarm support is disabled for M48T02/M48T08; `setalarm()` accepts wildcard day by translating invalid `tm_mday` to current day; NVRAM read/write ignore the passed `offset` and iterate from zero, which is notable if caller expects offset-relative behavior.

## `sources/bpf-next/drivers/rtc/rtc-m48t86.c`
- Purpose: Platform RTC/NVRAM driver for ST M48T86 / DS12887-style indexed-register hardware.
- Important symbols/configuration: separate index/data MMIO registers; binary vs BCD mode determined by register B `M48T86_B_DM`; NVRAM window `M48T86_NVRAM_LEN`; presence check via `m48t86_verify_chip()`.
- Dependencies/integration: platform MMIO resources, RTC core, nvmem subsystem, OF compatible `"st,m48t86"`.
- Risks/study notes: despite file header saying only BCD/24h is supported, read/write paths handle binary mode and 12h correction; probe mutates last two NVRAM bytes to verify chip presence and restores them only on success path.

## `sources/bpf-next/drivers/rtc/rtc-ma35d1.c`
- Purpose: Nuvoton MA35D1 RTC MMIO driver with BCD time/alarm support and wake-capable IRQ.
- Important symbols/configuration: init handshake via `RTC_INIT_MAGIC_CODE` and `RTC_INIT_ACTIVE`; alarm interrupt enable/status bits `RTC_INTEN_ALMIEN` and `RTC_INTSTS_ALMIF`; 2000..2099 RTC range.
- Dependencies/integration: platform MMIO/IRQ, DT clock lookup, RTC core, legacy platform suspend/resume callbacks enabling IRQ wake.
- Risks/study notes: interrupt handler only reports alarm events even though status register exposes more causes; probe enables clock but does not show matching disable path on error/remove; `read_time()` uses repeated register reads to avoid torn `TIME/CAL` snapshots.

## `sources/bpf-next/drivers/rtc/rtc-macsmc.c`
- Purpose: Apple SMC-backed RTC driver that derives wall clock from a 48-bit 32.768kHz SMC counter plus an NVMEM-stored offset.
- Important symbols/configuration: `RTC_BYTES=6`, `RTC_SEC_SHIFT=15`, `rtc_offset` NVMEM cell, signed 48-bit counter math using `sign_extend64`.
- Dependencies/integration: Apple SMC MFD API (`apple_smc_read`), nvmem consumer API, RTC core, DT node presence required even though MFD may instantiate the device unconditionally.
- Risks/study notes: write path does not set hardware time directly, only updates the offset so the desired second “begins now”; read path requires `rtc_offset` cell length >= 6 bytes; range is derived from sign-extended 48-bit counter width rather than conventional 32/64-bit RTC limits.

## `sources/bpf-next/drivers/rtc/rtc-max31335.c`
- Purpose: I2C RTC driver for MAX31331/MAX31335 with time/alarm, RAM-backed nvmem, optional temperature hwmon, trickle charger setup, and clock output provider.
- Important symbols/configuration: per-chip `struct chip_desc`, regmap with custom volatile logic, alarm enable/status bits in `INT_EN1/STATUS1`, `max31335_trickle_charger_setup()` parsing device properties, `max31335_clkout_ops`, nvmem window size 32 bytes.
- Dependencies/integration: regmap/I2C, RTC core, OF/device properties, optional threaded IRQ, nvmem, hwmon, common clock framework.
- Risks/study notes: visible register definitions include `MAX31335_MONTH` and `MAX31335_YEAR` both at `0x0F`, but runtime code uses 7-byte bursts with year in byte 6; alarm year reconstruction assumes current century from current time; absence of IRQ clears alarm feature entirely.

## `sources/bpf-next/drivers/rtc/rtc-max6900.c`
- Purpose: I2C RTC class driver for MAX6900 using custom burst/century transactions and write-protect sequencing.
- Important symbols/configuration: burst read/write commands (`0xbf`/`0xbe`), separate century register access, control register write-protect bit `MAX6900_REG_CT_WP`, post-write idle delay `3ms`.
- Dependencies/integration: raw `i2c_transfer` plus SMBus byte op to clear write protect, RTC core.
- Risks/study notes: driver requires full `I2C_FUNC_I2C`, not just SMBus; weekday is read/written directly without subtracting/adding one, matching chip semantics rather than normalized Linux weekday handling; every write depends on required inter-transfer sleep.

## `sources/bpf-next/drivers/rtc/rtc-max6902.c`
- Purpose: SPI RTC driver for MAX6902 with burst read and per-register writes.
- Important symbols/configuration: odd-numbered register map, read/write determined by address MSB, separate century register, explicit write-protect control register handling.
- Dependencies/integration: SPI mode 3, RTC core.
- Risks/study notes: `set_time()` mutates caller-visible `dt->tm_year` by adding 1900 in place; write operations ignore return values from intermediate `max6902_set_reg()` calls except final control write; weekday is written/read without `+/-1` normalization.

## `sources/bpf-next/drivers/rtc/rtc-max6916.c`
- Purpose: SPI RTC driver for MAX6916 with burst time read/write and basic chip initialization.
- Important symbols/configuration: burst opcode `MAX6916_CLOCK_BURST`, status/control register setup in probe, accepted year range 2000..2099.
- Dependencies/integration: SPI mode 3, RTC core.
- Risks/study notes: probe unconditionally disables write protect and rewrites status bits; `set_time()` rejects years outside `tm_year` 100..199; no alarm, NVRAM, or PM support is exposed.

## `sources/bpf-next/drivers/rtc/rtc-max77686.c`
- Purpose: Shared RTC driver for MAX77686/MAX77802/MAX77620/MAX77714 PMIC families, handling model-specific register maps, separate RTC I2C/regmap setup, alarms, and wake-capable virtual IRQs.
- Important symbols/configuration: `struct max77686_rtc_driver_data` drives per-chip differences; logical register offsets mapped through `map[]`; update sequencing via `max77686_rtc_update()` with required delays; MAX77802 uses separate `RTC_AE1` alarm enable register while others embed enable bits in alarm fields.
- Dependencies/integration: parent MFD regmap/IRQ domain, optional ancillary I2C device for RTC block, regmap-IRQ chip, RTC core, PM sleep hooks.
- Risks/study notes: year handling differs sharply between `alarm_enable_reg` and non-`alarm_enable_reg` chips; suspend disables parent shared IRQ for some variants to avoid accesses before I2C resume; alarm pending status may be unavailable on some models (`MAX77686_INVALID_REG`).

## `sources/bpf-next/drivers/rtc/rtc-max8907.c`
- Purpose: MAX8907 PMIC RTC subdriver with time and alarm0 support.
- Important symbols/configuration: 8-byte register bursts, 12h/24h conversion helpers `regs_to_tm()` / `tm_to_regs()`, alarm control register `MAX8907_REG_ALARM0_CNTL`, alarm IRQ handler clears alarm control entirely.
- Dependencies/integration: parent MAX8907 MFD/regmap, RTC regmap IRQs, RTC core.
- Risks/study notes: only alarm0 is surfaced; enabling alarm writes magic `0x77` to control, implying match-on-full-date fields; handler disables alarm on every interrupt, so alarms are one-shot unless reprogrammed.

## `sources/bpf-next/drivers/rtc/rtc-max8925.c`
- Purpose: MAX8925 PMIC RTC subdriver with BCD-like packed time conversions and alarm0 support.
- Important symbols/configuration: custom decimal packing in `tm_calc()` / `data_calc()` rather than `bcd2bin`; alarm enable/control through `MAX8925_ALARM0_CNTL` and IRQ mask/status registers.
- Dependencies/integration: parent MAX8925 chip’s I2C helpers, platform IRQ, RTC core, PM hooks altering parent `wakeup_flag`.
- Risks/study notes: alarm enable state depends on both IRQ mask and alarm control register; IRQ handler disables alarm0 except “1SEC” mode by clearing `0x7f`; code uses raw decimal nibble math, so register format is chip-specific and worth comparing carefully against datasheet when modifying.

## `sources/bpf-next/drivers/rtc/rtc-max8997.c`
- Purpose: MAX8997 RTC driver with alarm support plus PMIC-specific WTSR/SMPL watchdog/power-loss configuration.
- Important symbols/configuration: module params `wtsr_en` and `smpl_en`; update register write with mandatory 20ms delay; weekday stored as one-hot bit; alarm start/stop manipulates per-field enable bits; WTSR/SMPL configuration through `MAX8997_RTC_WTSR_SMPL`.
- Dependencies/integration: parent MAX8997 MFD, RTC I2C client, IRQ domain mapping, RTC core.
- Risks/study notes: init forces binary and 24-hour mode; shutdown explicitly disables WTSR/SMPL; alarm enable semantics vary by field nonzero state, so blank month/year/date fields suppress matching on those fields.

## `sources/bpf-next/drivers/rtc/rtc-max8998.c`
- Purpose: MAX8998/LP3974 RTC driver with alarm0 support and optional LP3974 delay workaround.
- Important symbols/configuration: BCD conversion helpers, alarm config register `MAX8998_ALARM0_CONF`, bug flag `lp3974_bug_workaround` from platform data `rtc_delay`.
- Dependencies/integration: parent MAX8998 MFD, optional IRQ domain mapping for alarm IRQ, RTC core.
- Risks/study notes: workaround path inserts 2-second sleeps after RTC/alarm writes and changes alarm config from `0x77` to `0x57`, specifically avoiding month matching due to silicon bug; month conversion appears to use raw `tm_mon` in `max8998_tm_to_data()`, so code depends on chip/higher-layer expectations and is worth double-checking.

## `sources/bpf-next/drivers/rtc/rtc-mc13xxx.c`
- Purpose: Freescale MC13xxx PMIC RTC driver using separate day and seconds registers, with validity tracking and alarm IRQ support.
- Important symbols/configuration: `priv->valid` gates reads until time is successfully set after reset IRQ; day/seconds split across `MC13XXX_RTCDAY` and `MC13XXX_RTCTOD`; alarm stored in `RTCDAYA`/`RTCTODA`.
- Dependencies/integration: parent MC13xxx MFD lock/register/IRQ APIs, RTC core.
- Risks/study notes: `set_time()` temporarily invalidates alarm seconds to avoid false trigger during multi-register update; reset IRQ marks RTC invalid until time is reprogrammed; range is limited by 15-bit day counter.

## `sources/bpf-next/drivers/rtc/rtc-mc146818-lib.c`
- Purpose: Shared library code for MC146818-compatible CMOS RTCs, exporting safe read/write helpers that avoid update-in-progress windows.
- Important symbols/configuration: `mc146818_avoid_UIP()` retries while `RTC_UIP` is clear and seconds remain stable; exported APIs `mc146818_does_rtc_work()`, `mc146818_get_time()`, `mc146818_set_time()`; ACPI century handling and AMD register-A quirk helper.
- Dependencies/integration: global `rtc_lock`, CMOS read/write macros, optional ACPI FADT century byte, architecture-specific DECstation year handling.
- Risks/study notes: callback in `mc146818_avoid_UIP()` may run more than once; read path warns if acquisition takes about 100ms; write path toggles divider/reset behavior differently on AMD/Hygon; code explicitly supports both BCD and binary mode.

## `sources/bpf-next/drivers/rtc/rtc-mcp795.c`
- Purpose: SPI RTC driver for Microchip MCP795 with time, alarm0, and wake IRQ support.
- Important symbols/configuration: custom SPI opcodes (`MCP795_READ/WRITE`), oscillator control via `ST`, `EXTOSC`, and `OSCON` bits, alarm enable/flag bits in `CONTROL`/`ALM0_DAY`, silicon workaround writing month/date separately.
- Dependencies/integration: SPI core, RTC core, optional DT compatible `"maxim,mcp795"` despite Microchip device naming, optional falling-edge IRQ.
- Risks/study notes: `set_time()` stops oscillator, preserves/restores `EXTOSC`, and uses two writes to avoid a documented date/month corruption issue; alarm API rejects past alarms and alarms >= roughly one year out; alarm interrupt is one-shot because handler disables alarm immediately.

## `sources/bpf-next/drivers/rtc/rtc-meson-vrtc.c`
- Purpose: Virtual RTC/wakeup timer for Amlogic platforms that uses system real time for reads and a hardware relative wakeup register for suspend alarms.
- Important symbols/configuration: `alarm_time` stores absolute Unix time; suspend computes relative seconds until alarm and writes that to `io_alarm`; only `.read_time`, `.set_alarm`, and `.alarm_irq_enable` are implemented.
- Dependencies/integration: platform MMIO register, RTC core, PM suspend/resume callbacks, `ktime_get_real_ts64()`.
- Risks/study notes: no RTC hardware time persistence exists here; `enabled` flag is tracked but not consulted during suspend programming, only `alarm_time` is; past alarms log an error instead of arming hardware.

## `sources/bpf-next/drivers/rtc/rtc-meson.c`
- Purpose: Full RTC driver for Meson6/8 internal RTC, including custom serial front-end bit-banging, main counter access, and 16-byte battery-backed NVMEM.
- Important symbols/configuration: two regmaps (`peripheral` AHB frontend and `serial` RTC backend), serial bus helpers (`meson_rtc_send_bits`, `meson_rtc_get_bus`, `meson_rtc_serial_bus_reg_*`), RTC counter register `RTC_COUNTER`, persistent regmem window `RTC_REGMEM_0..3`, static analog bias programming via `MESON_STATIC_DEFAULT`.
- Dependencies/integration: platform MMIO, reset controller, `vdd` regulator, regmap custom bus, RTC core, nvmem provider, OF compatibles for Meson6/8 variants.
- Risks/study notes: bus access may reset the RTC block if `S_READY` never asserts; probe refuses to bind if counter read fails after setup; regulator is enabled in probe but only explicitly disabled on probe failure, relying on devm/lifecycle assumptions otherwise.
