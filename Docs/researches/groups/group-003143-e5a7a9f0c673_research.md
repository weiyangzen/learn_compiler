## `sources/bpf-next/drivers/rtc/rtc-bq32k.c`
- Purpose: TI BQ32000 I2C RTC driver; implements `read_time`/`set_time`, probe-time oscillator recovery, DT-based trickle-charge setup, and a sysfs control for trickle-charge FET bypass.
- Important symbols/config: raw register helpers `bq32k_read()`/`bq32k_write()`, BCD-packed `struct bq32k_regs`, oscillator flags `BQ32K_STOP`/`BQ32K_OF`, century handling via `BQ32K_CENT`/`BQ32K_CENT_EN`, DT properties `trickle-resistor-ohms` and `trickle-diode-disable`, sysfs attr `trickle_charge_bypass`.
- Dependencies/integration/risk notes: uses Linux I2C + RTC class + OF + sysfs; `probe()` warns on oscillator failure and silently ignores `trickle_charger_of_init()` errors; `bq32k_write()` uses fixed `MAX_LEN` scratch space sized for current call sites, so future wider writes would need care.

## `sources/bpf-next/drivers/rtc/rtc-bq4802.c`
- Purpose: TI BQ4802 RTC driver for platform devices, supporting either I/O-port or MMIO register access through function pointers.
- Important symbols/config: `struct bq4802` stores backend-specific `read`/`write` callbacks; `bq4802_read_time()`/`bq4802_set_time()` freeze updates via register `0x0e`, read century from `0x0f`, and convert BCD fields.
- Dependencies/integration/risk notes: integrates with platform resource discovery and `devm_rtc_device_register`; locking is local `spinlock_t` around register access; no alarm support, no explicit range limits, and manual register offsets are magic-numbered rather than named.

## `sources/bpf-next/drivers/rtc/rtc-brcmstb-waketimer.c`
- Purpose: Broadcom STB wake timer exposed as an RTC, with absolute-second timekeeping, alarm delivery, suspend wake, and power-off wake arming.
- Important symbols/config: `struct brcmstb_waketmr`, counter/alarm/prescaler registers, dual IRQ model (`wake_irq` and optional `alarm_irq`), reboot notifier, PM callbacks, and `wktmr_read()` for consistent counter/prescaler snapshots.
- Dependencies/integration/risk notes: depends on platform MMIO, optional clock, IRQs, PM wake, reboot notifier, and RTC core; `brcmstb_waketmr_clear_alarm()`/`alarm_enable()` carefully balance IRQ disable/enable state with `alarm_expired`; alarm state is software-tracked (`rtc_alarm`, `alarm_en`) and could be subtle around late interrupts and wakeup-policy branches.

## `sources/bpf-next/drivers/rtc/rtc-cadence.c`
- Purpose: Cadence platform RTC driver with time/calendar registers, alarm support, IRQ delivery, and clock validation.
- Important symbols/config: register map split between time/calendar/alarm/status; `cdns_rtc_set_enabled()` gates RTC writes; `cdns_rtc_set_time()` and `cdns_rtc_set_alarm()` retry up to `CDNS_RTC_MAX_REGS_TRIES` until validity bits in `STSR` are set; reference clock must be exactly 1 Hz or 100 Hz.
- Dependencies/integration/risk notes: depends on platform MMIO, two clocks (`pclk`, `ref_clk`), IRQ, PM wake, and RTC class; range is explicitly `1900-2999`; read path treats disabled RTC as invalid, and retry loops surface hardware write-validation semantics that are central to understanding failures.

## `sources/bpf-next/drivers/rtc/rtc-cmos.c`
- Purpose: full-featured PC-style MC146818/CMOS RTC driver spanning plain timekeeping, alarms, ACPI/HPET glue, NVRAM export, suspend/poweroff wake handling, and proc/sysfs-style RTC interfaces.
- Important symbols/config: global singleton `cmos_rtc`, heavy use of `rtc_lock`, `mc146818_*` helpers, optional ACPI fixed-event path (`use_acpi_alarm`), optional HPET emulation, alarm validation based on hardware capability (`day_alrm`, `mon_alrm`, `century`), and NVRAM accessors offset from `NVRAM_OFFSET`.
- Dependencies/integration/risk notes: integrates with platform/OF/ACPI, legacy CMOS register API, HPET hooks, NVMEM, PM ops, and direct IRQ handling; correctness depends on strict lock discipline around every `CMOS_READ`/`CMOS_WRITE`; this file carries the largest behavioral surface and the most platform-specific corner cases, especially around suspend/resume, BIOS interference, ACPI fixed RTC events, and alarm restoration.

## `sources/bpf-next/drivers/rtc/rtc-core.h`
- Purpose: internal RTC-core header that conditionally exposes device/proc/sysfs support hooks based on Kconfig.
- Important symbols/config: `rtc_dev_init()`, `rtc_dev_prepare()`, `rtc_proc_add_device()`, `rtc_proc_del_device()`, and `rtc_get_dev_attribute_groups()` become either extern declarations or no-op/static-NULL stubs depending on `CONFIG_RTC_INTF_*`.
- Dependencies/integration/risk notes: this is compile-time plumbing for RTC core subfeatures; the main study value is understanding how optional interfaces disappear cleanly when disabled.

## `sources/bpf-next/drivers/rtc/rtc-cpcap.c`
- Purpose: Motorola CPCAP PMIC RTC driver using regmap, absolute day+time-of-day encoding, alarm IRQ, and explicit masking of an otherwise-unused 1 Hz IRQ.
- Important symbols/config: `struct cpcap_time` splits seconds into `day`, `tod1`, `tod2`; conversion helpers `cpcap2rtc_time()`/`rtc2cpcap_time()`; vendor-specific set-time sequencing distinguishes `CPCAP_VENDOR_ST` from others.
- Dependencies/integration/risk notes: depends on parent MFD regmap, platform IRQs, RTC core, and wakeup capability; `read_time()` double-reads `TOD2` to detect rollover, while `set_time()` disables both alarm and update IRQs around writes; driver returns raw regmap error codes in some paths and `-EIO` in others, so failure reporting is mixed.

## `sources/bpf-next/drivers/rtc/rtc-cros-ec.c`
- Purpose: ChromeOS EC-backed RTC driver that proxies time/alarm operations through EC host commands and consumes RTC events from the EC notifier chain.
- Important symbols/config: host-command helpers `cros_ec_rtc_get()`/`cros_ec_rtc_set()`, relative-alarm translation around `EC_CMD_RTC_GET/SET_ALARM`, `saved_alarm` for disable/reenable flows, and notifier-driven `cros_ec_rtc_event()`.
- Dependencies/integration/risk notes: tightly coupled to ChromeOS EC protocol/device objects and their event notifier chain; probe probes alarm-window capability by trying a 48-hour alarm and reducing `alarm_offset_max` if EC returns `-EINVAL`; alarm enabling/disabling is software-mediated rather than a local interrupt mask, so EC semantics dominate behavior.

## `sources/bpf-next/drivers/rtc/rtc-cv1800.c`
- Purpose: Sophgo CV1800 RTC driver on top of a parent syscon/regmap, with simple second-counter timekeeping and alarm IRQ support.
- Important symbols/config: registers for second counter, alarm, and backup-domain macro mirror; `cv1800_rtc_enabled()` keys off `SEC_PULSE_GEN` and `SEL_SEC_PULSE`; `set_time()` writes both live counter and `MACRO_RG_SET_T`.
- Dependencies/integration/risk notes: uses `device_node_to_regmap()` on parent OF node, a parent-owned `"rtc"` clock, platform IRQ, and RTC core; alarm/time storage is effectively 32-bit seconds (`range_max = U32_MAX`); no explicit pending-bit handling beyond disabling the alarm in the IRQ handler.

## `sources/bpf-next/drivers/rtc/rtc-da9052.c`
- Purpose: Dialog DA9052 PMIC RTC driver with alarm support and battery-charge setup.
- Important symbols/config: group read/write of contiguous PMIC registers, retry loops (`DA9052_GET_TIME_RETRIES`) with double-read consistency checks, 2000-2063 year range enforcement, and minute-resolution alarm normalization in `da9052_set_alarm()`.
- Dependencies/integration/risk notes: depends on DA9052 MFD accessors plus IRQ framework; `probe()` programs backup-battery charging and disables tick mode; alarm code mutates the caller’s `rtc_time` to round seconds up to the next minute, which is behaviorally important when studying user-visible alarm semantics.

## `sources/bpf-next/drivers/rtc/rtc-da9055.c`
- Purpose: Dialog DA9055 PMIC RTC driver with alarm, PM suspend handling, and platform-data-based reset-mode configuration.
- Important symbols/config: `da9055_rtc_device_init()` enables RTC/crystal and sets power-down/reset-mode behavior; alarm state is cached in `alarm_enable`; IRQ handler disables alarm before reporting `RTC_AF`.
- Dependencies/integration/risk notes: relies on DA9055 core/reg helpers and optional `da9055_pdata`; no range checks in `set_time()`, unlike DA9052; suspend/resume/freeze paths intentionally gate the alarm depending on wakeup policy, so PM behavior is a key integration concern.

## `sources/bpf-next/drivers/rtc/rtc-da9063.c`
- Purpose: shared RTC driver for DA9063/DA9062 variants, abstracting chip register-layout differences behind a compatibility config table.
- Important symbols/config: `struct da9063_compatible_rtc_regmap` describes per-variant register addresses/masks; conversion helpers map raw fields to `rtc_time`; `rtc_sync` plus cached `alarm_time` compensates for a post-alarm synchronization delay.
- Dependencies/integration/risk notes: depends on parent regmap, OF compatible matching, optional alarm IRQ/wake IRQ, and RTC core; alarm register layout differs between variants (`rtc_data_start`, `rtc_alarm_len`), including minute-only alarm capability; the config-table pattern is the main study point because it drives most control flow.

## `sources/bpf-next/drivers/rtc/rtc-digicolor.c`
- Purpose: Conexant Digicolor MMIO RTC driver with command-sequenced reads/writes and single alarm IRQ.
- Important symbols/config: `dc_rtc_cmds()` sends small command programs (`CMD_READ`, `CMD_WRITE`, `CMD_RESET`) and polls `DC_RTC_GO_BUSY`; time is reconstructed as `REFERENCE + TIME`; alarm stores an offset from `REFERENCE`.
- Dependencies/integration/risk notes: uses platform MMIO, `readb_poll_timeout`, IRQ, and RTC core; `read_alarm()` treats `pending` as “alarm time still in the future” rather than “interrupt latched,” which is worth noting when comparing alarm semantics across drivers.

## `sources/bpf-next/drivers/rtc/rtc-ds1216.c`
- Purpose: Dallas DS1216 “smartwatch” driver that bit-bangs a hidden 64-bit clock register stream behind a normal memory-mapped device.
- Important symbols/config: `magic[]` unlock sequence, `ds1216_switch_ds_to_clock()`, serial `ds1216_read()`/`ds1216_write()`, and hour decoding that supports 12/24-hour mode via `DS1216_HOUR_1224`/`DS1216_HOUR_AMPM`.
- Dependencies/integration/risk notes: platform MMIO only, no alarm/IRQ support; access protocol is unusual and stateful, so the dummy probe-time read exists to reestablish a known state; date-field handling looks minimally normalized and deserves careful rereading if extending.

## `sources/bpf-next/drivers/rtc/rtc-ds1286.c`
- Purpose: DS1286 MMIO RTC driver with time/alarm support plus optional ioctl/proc exposure for watchdog/alarm masking details.
- Important symbols/config: raw 32-bit register accessors exposing low byte, `RTC_CMD` update-inhibit flow via `RTC_TE`, alarm masking in `ds1286_alarm_irq_enable()`, and optional `ds1286_ioctl()` handling `RTC_WIE_ON/OFF`.
- Dependencies/integration/risk notes: integrates with RTC class plus optional `/proc` and RTC char-device ioctl paths; year conversion is custom and hardware-specific; no IRQ handler is present in this excerpt, so alarm enable here is just register programming, not full interrupt plumbing.

## `sources/bpf-next/drivers/rtc/rtc-ds1302.c`
- Purpose: minimal SPI driver for DS1302, supporting burst read/write of clock registers only.
- Important symbols/config: control register write-enable/write-disable protocol, burst address `RTC_CLCK_BURST`, and strict SPI sanity checks in probe (`8-bit`, `<=2MHz`, no `SPI_CPHA`).
- Dependencies/integration/risk notes: SPI-only, no alarms/NVRAM/trickle charging despite register defines for some extras; probe sanity-checks the control register to detect chip presence without richer ID capability.

## `sources/bpf-next/drivers/rtc/rtc-ds1305.c`
- Purpose: DS1305/DS1306 SPI RTC driver with time, one-day alarm, IRQ workqueue handling, trickle configuration, and NVRAM export.
- Important symbols/config: cached `ctrl[3]`, AM/PM conversion helpers `bcd2hour()`/`hour2bcd()`, ALM0-only alarm model, deferred IRQ ack in `ds1305_work()`, and NVRAM access through custom SPI messages.
- Dependencies/integration/risk notes: uses SPI, RTC ops lock, workqueue, optional platform data for trickle/1Hz behavior, and NVMEM; alarm handling intentionally restricts range to `alarm_offset_max = 24h`; IRQ clearing is not done in hardirq context, so workqueue/disable_irq sequencing is essential to correct behavior.

## `sources/bpf-next/drivers/rtc/rtc-ds1307.c`
- Purpose: large multi-chip I2C RTC family driver covering DS1307/1337/1339/1340/1341/1388/3231, several ST/Microchip/Epson compatibles, plus optional hwmon, clocks, watchdog, trickle charging, NVRAM, and family-specific alarm handlers.
- Important symbols/config: `enum ds_type`, `struct chip_desc`, generic time ops `ds1307_get_time()`/`ds1307_set_time()`, family-specific alarm ops for DS1337/RX8130/MCP794xx, trickle setup helpers, optional M41Txx offset API, DS3231 clock-provider code, and DS1388 watchdog support.
- Dependencies/integration/risk notes: this file is effectively a framework around per-chip capability tables and per-family quirks; correctness depends on chip-specific oscillator-failure bits, century handling, IRQ ownership, and whether the device is used as an alarm wake source without a wired IRQ; it is the key study target for how the RTC subsystem accommodates many register-compatible-but-not-identical devices.

## `sources/bpf-next/drivers/rtc/rtc-ds1343.c`
- Purpose: SPI RTC driver for DS1343/DS1344 with time, alarm0 IRQ, NVRAM, and sysfs controls for glitch filter and trickle charger reporting.
- Important symbols/config: regmap-backed access with write-flag mask, sysfs attrs `glitch_filter` and `trickle_charger`, NVRAM at `0x20`, alarm0-only support, and threaded IRQ handler `ds1343_thread()`.
- Dependencies/integration/risk notes: integrates SPI, regmap, RTC, NVMEM, PM wake IRQ, and sysfs; probe forces mode 3 and inverts chip-select polarity expectation; alarm support is disabled when no IRQ is available, and probe proactively clears `OSF/IRQF*` plus disables both alarms.

## `sources/bpf-next/drivers/rtc/rtc-ds1347.c`
- Purpose: SPI RTC driver for DS1347 with burst time read/write and very large supported year range.
- Important symbols/config: sparse register map accessed through regmap with `read_flag_mask = 0x80`, burst register `DS1347_CLOCK_BURST`, separate century register, and status bits `DS1347_NEOSC_BIT`/`DS1347_OSF_BIT`.
- Dependencies/integration/risk notes: SPI mode 3, regmap write-access table, RTC range `0000-9999`; `read_time()` loops until burst seconds match a fresh seconds read for consistency; file is intentionally minimal with no alarm/NVRAM/IRQ support.

## `sources/bpf-next/drivers/rtc/rtc-ds1374.c`
- Purpose: DS1374 I2C RTC driver with decrementing alarm support and optional watchdog mode selected by Kconfig.
- Important symbols/config: raw 24/32-bit SMBus block read/write helpers, status/control bit handling in `ds1374_check_rtc_status()`, mutex-protected alarm paths, IRQ-to-workqueue deferral, and watchdog ops under `CONFIG_RTC_DRV_DS1374_WDT`.
- Dependencies/integration/risk notes: behavior changes materially when watchdog support is enabled because RTC alarm ops are compiled out; alarm programming uses a relative countdown (`WDALM`) rather than absolute comparator and compensates for past/racy timestamps by coercing to “soonest possible”; remove path coordinates `exiting`, mutex, IRQ free, and work cancellation to avoid re-enabling freed IRQs.

## `sources/bpf-next/drivers/rtc/rtc-ds1390.c`
- Purpose: minimal SPI driver for DS1390/93/94 family, exposing only time read/write plus DT trickle-charge initialization.
- Important symbols/config: one-byte register reads via `ds1390_get_reg()`, 7-byte sequential time transfer, month-century packing in `DS1390_REG_MONTH_CENT`, and DT properties `trickle-resistor-ohms` / `trickle-diode-disable`.
- Dependencies/integration/risk notes: SPI mode 3, RTC core, optional OF; no alarm/IRQ support despite alarm/control register definitions; driver is intentionally thin, so chip extra features are left unused and would require substantial extension work.
